
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"

        DOCKER_CMD = '"C:\\Users\\WIN10\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"'
        PYTHON_CMD = '"C:\\Program Files\\Python314\\python.exe"'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '%PYTHON_CMD% app.py'
            }
        }

        stage('3. Check Docker') {
            steps {
                bat '%DOCKER_CMD% --version'
                bat '%DOCKER_CMD% info'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat '''
                    %DOCKER_CMD% build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .
                '''
            }
        }

        stage('5. Start Local Registry') {
            steps {
                bat '''
                    %DOCKER_CMD% start registry
                '''
            }
        }

        stage('6. Push Image to Registry') {
            steps {
                bat '''
                    %DOCKER_CMD% push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%
                    %DOCKER_CMD% push %REGISTRY%/%IMAGE_NAME%:latest
                '''
            }
        }
    }

    post {
        success {
            echo "======================================"
            echo "PIPELINE EXECUTED SUCCESSFULLY!"
            echo "Docker Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            echo "Docker Image: ${REGISTRY}/${IMAGE_NAME}:latest"
            echo "======================================"
        }

        failure {
            echo "Pipeline failed! Check Console Output."
        }
    }
}
