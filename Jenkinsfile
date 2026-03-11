pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/Trinadh345/devops-cicd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 80:80 devops-app'
            }
        }

    }
}
