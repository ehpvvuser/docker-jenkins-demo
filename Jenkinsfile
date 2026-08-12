pipeline {

    agent any

    stages {

        stage('Clone Repository') {
            steps {
                echo 'Repository downloaded by Jenkins'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t docker-jenkins-demo:latest .'
            }
        }

        stage('Check Docker Image') {
            steps {
                sh 'docker images docker-jenkins-demo'
            }
        }
    }
}
