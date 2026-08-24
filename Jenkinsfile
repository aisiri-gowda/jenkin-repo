pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Code has been checked out from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-python-app .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop python-container || true'
                sh 'docker rm python-container || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name python-container my-python-app'
            }
        }
    }
}
