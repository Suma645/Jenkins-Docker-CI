
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "suma"
        DOCKER = "C:\\Users\\WIN10\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"C:\\Program Files\\Python314\\python.exe" app.py'
            }
        }

        stage('3. Check Docker') {
            steps {
                bat '"%DOCKER%" --version'
                bat '"%DOCKER%" info'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat '''
                    "%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .
                '''
            }
        }

        stage('5. Start Local Registry') {
            steps {
                bat '''
                    "%DOCKER%" start registry 2>nul || "%DOCKER%" run -d -p 5000:5000 --restart=always --name registry registry:2
                '''
            }
        }

        stage('6. Push Image to Registry') {
            steps {
                bat '''
                    "%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%
                    "%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Docker Image: localhost:5000/suma:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed! Check the Console Output."
        }
    }
}
