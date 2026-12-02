pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "sush-app"
        PYTHON_EXE = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe'
        DOCKER_EXE = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                // Ensure app.py exits after testing; if it starts a server, this step will hang forever
                bat "\"${PYTHON_EXE}\" app.py"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "\"${DOCKER_EXE}\" build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "\"${DOCKER_EXE}\" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                bat "\"${DOCKER_EXE}\" push ${REGISTRY}/${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
    }
}
