pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = 'assignment27'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }

        stage('Stop Old Containers') {
            steps {
                echo 'Stopping any existing containers...'
                sh 'docker compose down --remove-orphans || true'
            }
        }

        stage('Build & Start Containers') {
            steps {
                echo 'Building and starting Docker containers...'
                sh 'docker compose up --build -d'
            }
        }

        stage('Verify') {
            steps {
                echo 'Verifying containers are running...'
                sh 'docker compose ps'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'

            sh 'docker compose ps'
        }

        failure {
            echo 'Pipeline failed. Check logs above.'

            sh 'docker compose logs || true'
        }
    }
}