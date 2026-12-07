pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        IMAGE_NAME = 'deeptibaghel04/jenkins-nginx-demo'
        CONTAINER_NAME = 'jenkins-nginx-demo'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:latest .'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh 'docker push $IMAGE_NAME:latest'
            }
        }

        stage('Deploy Nginx on Port 8082') {
            steps {
                sh 'docker rm -f $CONTAINER_NAME || true'
                sh 'docker run -d --restart unless-stopped --name $CONTAINER_NAME -p 8082:80 $IMAGE_NAME:latest'
                sh 'curl --fail --retry 5 --retry-delay 2 http://localhost:8082/'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Nginx website deployed on port 8082.'
        }
        failure {
            echo 'FAILURE: Check the Jenkins Console Output.'
        }
        always {
            sh 'docker logout || true'
            echo 'Pipeline execution finished.'
        }
    }
}
