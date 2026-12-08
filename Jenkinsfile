pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code is available'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'ls -l'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                sh 'test -f index.html'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging application'
                sh 'tar -czf application.tar.gz index.html'
            }
        }
    }
}
