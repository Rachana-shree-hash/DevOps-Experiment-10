
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'my-docker-app'
        REGISTRY = 'localhost:5000'
    }

    stages {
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
