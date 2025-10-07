pipeline {
    agent any

    environment {
        IMAGE_NAME = "myapp"
    }

    stages {
        stage('Build Dev Image') {
            steps {
                echo 'Building Docker image for DEV...'
                sh 'docker build -t ${IMAGE_NAME}:dev .'
            }
        }

        stage('Run Dev Container') {
            steps {
                echo 'Running DEV container...'
                sh 'docker run -d --name dev_container ${IMAGE_NAME}:dev'
            }
        }

        stage('Build Test Image') {
            steps {
                echo 'Building Docker image for TEST...'
                sh 'docker build -t ${IMAGE_NAME}:test .'
            }
        }

        stage('Run Test Container') {
            steps {
                echo 'Running TEST container...'
                sh 'docker run -d --name test_container ${IMAGE_NAME}:test'
            }
        }
    }

    post {
        always {
            echo 'Cleaning up containers...'
            sh 'docker stop dev_container || true'
            sh 'docker stop test_container || true'
            sh 'docker rm dev_container || true'
            sh 'docker rm test_container || true'
        }
    }
}
