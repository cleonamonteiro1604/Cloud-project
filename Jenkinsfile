pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/username/cloud-webapp.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t cloud-webapp .'
            }
        }

        stage('Deploy to Web Server') {
            steps {
                sh '''
                ssh ec2-user@WEB_SERVER_IP "docker stop webapp || true"
                ssh ec2-user@WEB_SERVER_IP "docker rm webapp || true"
                ssh ec2-user@WEB_SERVER_IP "docker run -d -p 80:80 --name webapp cloud-webapp"
                '''
            }
        }

    }
}