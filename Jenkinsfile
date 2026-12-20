
pipeline {
    agent any

    environment {
        PATH = "C:\\Users\\R.SRIKANTHA MURTHY\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {
        stage('Check Docker') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t my-docker-app .'
            }
        }

        stage('Tag Docker Image') {
            steps {
                bat 'docker tag my-docker-app localhost:5000/my-docker-app:%BUILD_NUMBER%'
            }
        }

        stage('Push Docker Image') {
            steps {
                bat 'docker push localhost:5000/my-docker-app:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'Docker image pushed successfully!'
        }
        failure {
            echo 'Docker pipeline failed!'
        }
    }
}
