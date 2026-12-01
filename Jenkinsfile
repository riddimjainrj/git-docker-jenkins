pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Checked out the project from GitHub.'
            }
        }

        stage('Verify project files') {
            steps {
                sh 'ls -la'
                sh 'test -f app.py'
                sh 'test -f requirements.txt'
                sh 'test -f Dockerfile'
                echo 'All required project files are present.'
            }
        }
    }
}
