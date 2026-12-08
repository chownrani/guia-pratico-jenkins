pipeline {
    agent any

    stages {
        stage('Build Docker image') {
            steps {
                script {
                    dockerapp = docker.build("devopsrani/guia-jenkins:${env.BUILD_ID}", '-f ./src/Dockerfile ./src')
                }
            }
        }

        stage('Push Docker image') {
            steps {
                script {
                    dockerapp = docker.withRegistry('https://registry.hub.docker.com', 'dockerhub') {
                        dockerapp.push('latest')
                        dockerapp.push("${env.BUILD_ID}")
                    }
                }
            }
        }

        stage('Deploy no Kubernetes') {
            steps {
                sh 'echo "Executando o comando kubeclt apply"'    
            }
        }
    }
}