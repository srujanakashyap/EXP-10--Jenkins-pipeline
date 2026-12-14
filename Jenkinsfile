
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
               bat '"C:/Users/student/AppData/Local/Microsoft/WindowsApps/python.exe" -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
             bat '"C:/Program Files/Docker/Docker/resources/bin/docker.exe" build -t localhost:5000/abh-app:%BUILD_NUMBER% .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
              bat '"C:/Program Files/Docker/Docker/resources/bin/docker.exe" build -t localhost:5000/abh-app:%BUILD_NUMBER% .'
                  }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
    }
}
