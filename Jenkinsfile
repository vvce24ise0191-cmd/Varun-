
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "varun-app"
        DOCKER_TAG = "latest"
        DOCKER_REPO = "your-dockerhub-username"
        DOCKER_CREDENTIALS = "dockerhub-credentials"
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
                "C:\\Users\\student\\AppData\\Local\\Python\\bin\\python.exe" --version

                if exist requirements.txt (
                    "C:\\Users\\student\\AppData\\Local\\Python\\bin\\python.exe" -m pip install -r requirements.txt
                ) else (
                    echo No requirements.txt found. Skipping dependency installation.
                )

                echo Application build completed!
                '''
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '''
                where docker
                docker --version
                docker info
                docker build -t %DOCKER_REPO%/%DOCKER_IMAGE%:%DOCKER_TAG% .
                '''
                echo 'Docker image built successfully!'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                    echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                    docker push %DOCKER_REPO%/%DOCKER_IMAGE%:%DOCKER_TAG%
                    docker logout
                    '''
                }
                echo 'Docker image pushed successfully!'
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
