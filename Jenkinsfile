pipeline {
    agent any
    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t test-image .'
            }
        }
        stage('Run Docker Container') {
            steps {
                sh 'docker run --rm test-image'
            }
        }
    }
}
