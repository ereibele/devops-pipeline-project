pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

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

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker images ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Save Image') {
            steps {
                sh '''
                    docker save ${IMAGE_NAME}:${BUILD_NUMBER} -o ${IMAGE_NAME}.tar
                    ls -lh ${IMAGE_NAME}.tar
                '''
            }
        }

        stage('Transfer Image') {
            steps {
                sh '''
                    scp ${SSH_OPTS} ${IMAGE_NAME}.tar ${APP_SERVER}:/home/devops/deployments/
                '''
            }
        }

        stage('Capture Previous Image') {
            steps {
                script {
                    env.PREVIOUS_IMAGE = sh(
                        returnStdout: true,
                        script: "ssh ${SSH_OPTS} ${APP_SERVER} \"docker inspect --format='{{.Config.Image}}' ${IMAGE_NAME} 2>/dev/null || true\""
                    ).trim()
                }
                echo "Image currently running on ${APP_HOST}: ${env.PREVIOUS_IMAGE ?: 'none'}"
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    ssh ${SSH_OPTS} ${APP_SERVER} "
                        set -e
                        docker load -i /home/devops/deployments/${IMAGE_NAME}.tar
                        docker rm -f ${IMAGE_NAME} || true
                        docker run -d --name ${IMAGE_NAME} --restart unless-stopped -p ${APP_PORT}:8080 ${IMAGE_NAME}:${BUILD_NUMBER}
                    "
                '''
            }
        }

        stage('Health Check') {
            steps {
                sh '''
                    for i in 1 2 3 4 5 6; do
                        if curl -fs http://${APP_HOST}:${APP_PORT}/health; then
                            echo "Health check passed"
                            exit 0
                        fi
                        echo "Attempt ${i} failed; waiting 5 seconds"
                        sleep 5
                    done
                    echo "Health check failed"
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'rm -f ${IMAGE_NAME}.tar'
        }
        success {
            echo 'DEPLOYMENT SUCCESSFUL'
        }
        failure {
            echo 'PIPELINE FAILED'
            script {
                if (env.PREVIOUS_IMAGE?.trim()) {
                    echo "Release failed. Rolling back ${APP_HOST} to ${env.PREVIOUS_IMAGE}"
                    def restoreRc = sh(returnStatus: true, script: """
                        ssh ${SSH_OPTS} ${APP_SERVER} '
                            docker rm -f ${IMAGE_NAME} || true
                            docker run -d --name ${IMAGE_NAME} --restart unless-stopped -p ${APP_PORT}:8080 ${env.PREVIOUS_IMAGE}
                        '
                    """)
                    def healthRc = 1
                    if (restoreRc == 0) {
                        healthRc = sh(returnStatus: true, script: """
                            for i in 1 2 3 4 5 6
                            do
                                if curl -fs http://${APP_HOST}:${APP_PORT}/health
                                then
                                    exit 0
                                fi
                                echo "Rollback health check attempt \$i failed; waiting 5 seconds"
                                sleep 5
                            done
                            exit 1
                        """)
                    }
                    if (healthRc == 0) {
                        echo "ROLLBACK SUCCESSFUL: ${env.PREVIOUS_IMAGE} is serving on ${APP_HOST}"
                    } else {
                        echo 'ROLLBACK FAILED: manual intervention required'
                    }
                } else {
                    echo 'No previous image was recorded before deployment, so there is nothing to roll back to'
                }
            }
        }
    }
}
