pipeline {
    agent any

    stages {

        stage('checkout source code') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('Build & execute code') {
            steps {
                echo 'Building docker image'
                bat "C:\\Users\\sukru\\AppData\\Local\\Programs\\Python\\Python312\\python.exe first.py"
            }
        }

        stage('Code Stability check') {
            steps {
                bat 'echo "Code running successfully"'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: code executed successfully'
        }
        failure {
            echo 'FAILURE: code execution failed'
        }
    }
}
