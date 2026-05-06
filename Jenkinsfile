pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
        COMPOSE_PROJECT_NAME = 'assignment27'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }

        stage('Check Docker') {
            steps {
                echo 'Checking Docker installation...'

                sh 'which docker'
                sh 'docker --version'
                sh 'docker compose version'
            }
        }

        stage('Stop Old Containers') {
            steps {
                echo 'Stopping old containers if running...'

                sh 'docker compose down --remove-orphans || true'
            }
        }

        stage('Remove Old Mongo Container') {
            steps {
                echo 'Removing old MongoDB container if exists...'

                sh 'docker rm -f mongodb_container || true'
            }
        }

        stage('Build & Start Containers') {
            steps {
                echo 'Building and starting containers...'

                sh 'docker compose up --build -d'
            }
        }

        stage('Verify Running Containers') {
            steps {
                echo 'Checking running containers...'

                sh 'docker compose ps'
            }
        }

        stage('Show Logs') {
            steps {
                echo 'Showing container logs...'

                sh 'docker compose logs --tail=50'
            }
        }
    }

    post {

        success {
            echo 'Pipeline completed successfully!'
            echo 'Application should now be running.'
        }

        failure {
            echo 'Pipeline failed. Printing logs...'

            sh 'docker compose logs || true'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}