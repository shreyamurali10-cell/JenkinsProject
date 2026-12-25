pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { echo 'Getting source code' }
        }
        stage('Build') {
            steps { echo 'Building application' }
        }
        stage('Test') {
            steps { bat 'python app.py' }
        }
    }
}