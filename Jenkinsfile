
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "suma"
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
                bat 'docker --version'
                bat 'docker info'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat """
                    docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .
                """
            }
        }

        stage('5. Start Local Registry') {
            steps {
                bat """
                    docker start registry 2>nul || docker run -d -p 5000:5000 --restart=always --name registry registry:2
                """
            }
        }

        stage('6. Push Image to Registry') {
            steps {
                bat """
                    docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%
                    docker push %REGISTRY%/%IMAGE_NAME%:latest
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Docker Image: localhost:5000/suma:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed! Check the console output."
        }
    }
}
