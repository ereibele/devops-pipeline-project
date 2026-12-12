pipeline {
    agent any

    environment {
        IMAGE_NAME = "trinitech-devops-app"
        APP_HOST   = "deploy01"
        APP_SERVER = "devops@deploy01"
        APP_PORT   = "8080"
        SSH_OPTS   = "-o BatchMode=yes"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Info') {
            steps {
                sh '''
                    echo "Job Name: ${JOB_NAME}"
                    echo "Build Number: ${BUILD_NUMBER}"
                    echo "Workspace: ${WORKSPACE}"
                    hostname
                    whoami
                '''
            }
        }
    }
}
