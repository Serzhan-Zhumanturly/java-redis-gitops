FROM eclipse-temurin:21-jre-noble

USER root

RUN apt-get update \
	&& apt-get upgrade -y \
	&& rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY target/java-redis-app-1.0.0.jar app.jar

RUN groupadd --system appgroup \
	&& useradd --system --gid appgroup appuser --no-create-home appuser \
	&& chown -R appuser:appgroup /app

USER appuser

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
