pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'prachisatbhai/app'
    }

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/prachi-satbhai0741/dockerized-node-cicd.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t $DOCKER_IMAGE .'
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'USERNAME', passwordVariable: 'PASSWORD')]) {
                    sh """
                        echo "$PASSWORD" | docker login -u "$USERNAME" --password-stdin
                        docker push $DOCKER_IMAGE
                    """
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh "docker run -d -p 3000:3000 $DOCKER_IMAGE"
            }
        }
    }
}

