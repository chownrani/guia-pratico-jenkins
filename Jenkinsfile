pipeline {
    agent any

    stages {
        stage('Build Docker image') {
            steps {
                sh 'echo "Executando o comando docker build"'
            }
        }

        stage('Push Docker image') {
            steps {
                sh 'echo "Executando o comando docker push"'
            }
        }

        stage('Deploy no Kubernetes') {
            steps {
                sh 'echo "Executando o comando kubeclt apply"'
            }
        }
    }
}