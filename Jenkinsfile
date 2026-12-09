pipeline {
    agent any

    stages {

        stage('Clonar Repositorio') {
            steps {
                echo 'Obteniendo codigo desde GitHub'
            }
        }

        stage('Construir Contenedores') {
            steps {
                echo 'Ejecutando docker compose build'
            }
        }

        stage('Levantar Servicios') {
            steps {
                echo 'Ejecutando docker compose up'
            }
        }

        stage('Verificar Aplicacion') {
            steps {
                echo 'Validando aplicacion Flask'
            }
        }
    }
}