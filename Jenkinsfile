pipeline {
    agent any

    environment {
        IMAGE_REPO = 'DOCKERHUB_USERNAME/java-app'
        IMAGE = "${IMAGE_REPO}:${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir('java-app') {
                    sh 'mvn clean package -DskipTests'
                    sh 'docker build -t "$IMAGE" .'
                }
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                    trivy image \
                      --timeout 30m \
                      --scanners vuln \
                      --exit-code 1 \
                      --severity HIGH,CRITICAL \
                      --ignore-unfixed \
                      "$IMAGE"
                '''
            }
        }

        stage('Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_TOKEN" | docker login \
                          --username "$DOCKER_USER" \
                          --password-stdin

                        docker push "$IMAGE"
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline аяқталды.'
        }

        success {
            echo "Docker image published: ${IMAGE}"
        }

        failure {
            echo 'Pipeline failed. Check Build or Security Scan.'
        }
    }
}
