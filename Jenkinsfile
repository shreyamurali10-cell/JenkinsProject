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
    steps {
        bat '"C:\\Users\\admin\\AppData\\Local\\Programs\\Python\\Python312\\python.exe" app.py'
    }
}
    }
}