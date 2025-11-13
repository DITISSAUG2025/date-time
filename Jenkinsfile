pipeline {
    agent any
    stages {
        stage('Checkout') { 
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }
        stage('Run Script') {
            steps {
                echo 'Running date and time script...'
                sh './date-time.sh'
            }
        }
    }
}

