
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
                    %DOCKER_CMD% start registry 2>nul || %DOCKER_CMD% run -d -p 5000:5000 --restart=always --name registry registry:2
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
            echo "Pipeline succeeded!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed! Check Console Output."
        }
    }
}
