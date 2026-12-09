pipeline {
    agent any

    stages {

        stage('Build Docker') {
            steps {
                bat 'docker compose build'
            }
        }

        stage('Start Containers') {
            steps {
                bat 'docker compose up -d'
            }
        }

        stage('Test Application') {
            steps {
                bat 'curl http://localhost:5000'
            }
        }

    }
}
