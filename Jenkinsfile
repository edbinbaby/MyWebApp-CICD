pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                url: 'https://github.com/edbinbaby/MyWebApp-CICD.git'
            }
        }


        stage('Docker Build') {
            steps {
                sh '''
                docker build -t mywebapp:latest .
                '''
            }
        }


        stage('Remove Old Container') {
            steps {
                sh '''
                docker rm -f mywebapp || true
                '''
            }
        }


        stage('Deploy New Container') {
            steps {
                sh '''
                docker run -d \
                --name mywebapp \
                -p 5000:8080 \
                mywebapp:latest
                '''
            }
        }

    }
}
