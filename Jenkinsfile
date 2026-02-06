
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t myapp:1.0 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat '''
                docker stop myapp_container || exit 0
                docker rm myapp_container || exit 0
                docker run -d -p 5000:5000 --name myapp_container myapp:1.0
                '''
            }
        }
    }
}
