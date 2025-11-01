# 1. Image de base avec Java
FROM openjdk:17-jdk-slim

# 2. Dossier de travail dans le conteneur
WORKDIR /app

# 3. Copier le jar du service
COPY target/User-Management-Service-0.0.1-SNAPSHOT.jar app.jar

# 4. Commande pour lancer le service
ENTRYPOINT ["java", "-jar", "app.jar"]
