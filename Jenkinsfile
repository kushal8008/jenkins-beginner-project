
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
                sh 'ls -lrth'
                sh 'df -h'
                echo 'Build completed successfully!'
            }
        }
    }
}
