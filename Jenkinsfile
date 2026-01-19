pipeline {
    agent any

    environment {
        // Docker Configuration
        DOCKER_IMAGE = 'giri11/news-backend-jenkins'
        DOCKER_HUB_CREDENTIALS = credentials('dockerhub-credentials')

        // Koyeb Configuration
        KOYEB_API_TOKEN = credentials('koyeb-api-token')
        KOYEB_SERVICE_NAME = 'ku-ad'
        KOYEB_SERVICE_ID = credentials('koyeb-service-id')
    }

    stages {
        stage('Checkout') {
            steps {
                echo '📥 Cloning repository from GitHub...'
                git branch: 'main',
                    url: 'https://github.com/giri11/news-backend-jenkins.git'
                echo '✅ Repository cloned successfully!'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '🔨 Building Docker image...'
                script {
                    sh """
                        docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                        docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest
                    """
                }
                echo '✅ Docker image built successfully!'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo '📤 Pushing image to Docker Hub...'
                script {
                    sh """
                        echo \$DOCKER_HUB_CREDENTIALS_PSW | docker login -u \$DOCKER_HUB_CREDENTIALS_USR --password-stdin
                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest
                        docker logout
                    """
                }
                echo '✅ Image pushed to Docker Hub!'
            }
        }

        stage('Deploy to Koyeb') {
            steps {
                echo '🚀 Deploying to Koyeb...'
                script {
                    sh """
                        # Update Koyeb service dengan image baru
                        curl -X PATCH "https://app.koyeb.com/v1/services/${KOYEB_SERVICE_ID}" \\
                          -H "Authorization: Bearer \${KOYEB_API_TOKEN}" \\
                          -H "Content-Type: application/json" \\
                          -d '{
                            "definition": {
                              "docker": {
                                "image": "${DOCKER_IMAGE}:${BUILD_NUMBER}"
                              }
                            }
                          }'

                        echo "Waiting for deployment to complete..."
                        sleep 30
                    """
                }
                echo '✅ Deployment to Koyeb initiated!'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo '🔍 Verifying deployment...'
                script {
                    sh """
                        # Cek status deployment
                        curl -X GET "https://app.koyeb.com/v1/services/${KOYEB_SERVICE_NAME}" \\
                          -H "Authorization: Bearer \${KOYEB_API_TOKEN}" \\
                          | grep -q "healthy" && echo "✅ Service is healthy!" || echo "⚠️  Service not yet healthy"
                    """
                }
            }
        }
    }

    post {
        success {
            echo '━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'
            echo '✅ BUILD & DEPLOYMENT SUCCESS!'
            echo '━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'
            echo "📦 Docker Image: ${DOCKER_IMAGE}:${BUILD_NUMBER}"
            echo "📦 Docker Image: ${DOCKER_IMAGE}:latest"
            echo "🌐 Koyeb Service: ${KOYEB_SERVICE_NAME}"
            echo "🔗 Check your app at Koyeb dashboard"
            echo '━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'
        }
        failure {
            echo '━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'
            echo '❌ BUILD OR DEPLOYMENT FAILED!'
            echo '━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'
            echo '📝 Check console output for errors'
            echo '━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━'
        }
        always {
            echo '🧹 Cleaning up local Docker images...'
            sh """
                docker rmi ${DOCKER_IMAGE}:${BUILD_NUMBER} || true
                docker system prune -f || true
            """
        }
    }
}