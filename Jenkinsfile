pipeline {
    agent any

    stages {

        stage('Build Docker') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('Start Containers') {
            steps {
                sh 'docker compose up -d'
            }
        }

        stage('Test Application') {
            steps {
                sh 'curl http://localhost:5000'
            }
        }
    }
}

