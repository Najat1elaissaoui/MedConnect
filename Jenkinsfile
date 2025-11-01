pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Najat1elaissaoui/MedConnect.git'
            }
        }

        stage('Build Java Projects') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Images') {
            steps {
                sh 'docker build -t medconnect-auth ./Authentication-Service'
                sh 'docker build -t medconnect-user ./User-Management-Service'
                sh 'docker build -t medconnect-eureka ./Eureka-Server'
                sh 'docker build -t medconnect-gateway ./API-Gateway'
            }
        }

        stage('Run with Docker Compose') {
            steps {
                sh 'docker compose down'
                sh 'docker compose up -d'
            }
        }
    }
}
