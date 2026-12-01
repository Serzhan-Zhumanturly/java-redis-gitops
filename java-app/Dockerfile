FROM eclipse-temurin:21-jre-noble

RUN apt-get update \
	&& apt-get upgrade -y \
	&& rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY target/java-redis-app-1.0.0.jar app.jar

USER appuser

RUN groupadd --system appgroup \
	&& useradd --system --gid appgroup appuser \
	&& chown -R appuser:appgroup / app

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
