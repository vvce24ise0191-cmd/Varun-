
pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\student\\AppData\\Local\\Python\\bin\\python.exe'
        DOCKER_IMAGE = 'varun-app'
        DOCKER_TAG = 'latest'
        DOCKERHUB_CREDENTIALS = 'dockerhub-credentials'
        DOCKERHUB_USERNAME = 'YOUR_DOCKERHUB_USERNAME'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
                echo 'Code checkout successful!'
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '''
                    "%PYTHON%" --version
                    "%PYTHON%" -m pip install --upgrade pip
                    "%PYTHON%" -m pip install -r requirements.txt
                '''

                // Run tests if pytest is configured
                bat '''
                    "%PYTHON%" -m pytest
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '''
                    docker --version
                    docker build -t %DOCKERHUB_USERNAME%/%DOCKER_IMAGE%:%DOCKER_TAG% .
                '''
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                        echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                        docker push %DOCKERHUB_USERNAME%/%DOCKER_IMAGE%:%DOCKER_TAG%
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
