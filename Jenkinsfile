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

        stage('Install Dependencies') {
            steps {
                sh '''
                    rm -rf venv
                    python3.12 -m venv venv
                    . venv/bin/activate
                    pip install --upgrade pip
                    pip install -r requirements.txt
                '''
            }
        }

        stage('Application Validation') {
            steps {
                sh '''
                    . venv/bin/activate
                    python -m py_compile app.py
                '''
            }
        }
    }
}
