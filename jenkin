pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Build') {
            steps {
                echo 'Simulating build process'
                bat 'type app.txt'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
                bat 'echo Test Passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application (simulated)'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
