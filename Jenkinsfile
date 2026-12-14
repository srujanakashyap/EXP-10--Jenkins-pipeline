
pipeline {
    agent any

    environment {
        DOCKER_CONFIG = 'C:\\JenkinsDockerConfig'
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        DOCKER = '"C:/Users/student/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"'
        PYTHON = '"C:/Users/student/AppData/Local/Python/bin/python.exe"'
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat "${PYTHON} -m py_compile app.py"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "${DOCKER} build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat "${DOCKER} push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available in the registry."
        }

        failure {
            echo "Pipeline failed! Check the Jenkins console output."
        }
    }
}
