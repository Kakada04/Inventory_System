pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/Kakada04/Inventory_System.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t inventory_app .'
            }
        }

        stage('Stop old container') {
            steps {
                sh 'docker stop inventory_app || true'
                sh 'docker rm inventory_app || true'
            }
        }

        stage('Run new container') {
            steps {
                sh 'docker run -d --name inventory_app -p 8080:8080 inventory_app'
            }
        }
    }
}
