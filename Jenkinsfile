pipeline {

    agent any

    environment {
        IMAGE_NAME = "ephraimimmanuelh/backend-app"
        EC2_IP = "35.174.1.93"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Ephraimimmanuel/backend-app.git'
            }
        }

        stage('Build Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME% .'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                    docker login -u %DOCKER_USER% -p %DOCKER_PASS%
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                bat 'docker push %IMAGE_NAME%'
            }
        }

        stage('Deploy To EC2') {
            steps {
                sshagent(['ec2-ssh']) {
                    bat """
                    ssh -o StrictHostKeyChecking=no ubuntu@%EC2_IP% "docker pull %IMAGE_NAME% && docker stop backend-app || true && docker rm backend-app || true && docker run -d --name backend-app -p 5000:5000 %IMAGE_NAME%"
                    """
                }
            }
        }
    }
}