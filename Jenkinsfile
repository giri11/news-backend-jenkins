pipeline {
    agent any

    environment {
        // Ganti 'your-dockerhub-username' dengan username Docker Hub Anda
        DOCKER_IMAGE = 'giri11/news-backend-jenkins'
        DOCKER_HUB_CREDENTIALS = credentials('dockerhub-credentials')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning repository from GitHub...'
                git branch: 'main',
                    url: 'https://github.com/giri11/news-backend-jenkins.git'
                echo 'Repository cloned successfully!'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                script {
                    sh """
                        docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                        docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest
                    """
                }
                echo 'Docker image built successfully!'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Logging in to Docker Hub...'
                script {
                    sh """
                        echo \$DOCKER_HUB_CREDENTIALS_PSW | docker login -u \$DOCKER_HUB_CREDENTIALS_USR --password-stdin
                        echo 'Pushing image to Docker Hub...'
                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest
                        docker logout
                    """
                }
                echo 'Image pushed to Docker Hub successfully!'
            }
        }
    }

    post {
        success {
            echo '✅ Build and Push SUCCESS!'
            echo "Docker Image: ${DOCKER_IMAGE}:${BUILD_NUMBER}"
            echo "Docker Image: ${DOCKER_IMAGE}:latest"
        }
        failure {
            echo '❌ Build FAILED!'
        }
        always {
            echo 'Cleaning up local Docker images...'
            sh """
                docker rmi ${DOCKER_IMAGE}:${BUILD_NUMBER} || true
                docker system prune -f || true
            """
        }
    }
}