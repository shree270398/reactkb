pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "shree270398/reactkube"
        IMAGE_TAG = "v1"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build React') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:$IMAGE_TAG .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {

                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push $DOCKER_IMAGE:$IMAGE_TAG
                    docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                kubectl set image deployment/react-app react-app=$DOCKER_IMAGE:$IMAGE_TAG || \
                kubectl create deployment react-app --image=$DOCKER_IMAGE:$IMAGE_TAG
                '''
            }
        }

        stage('Expose Service') {
            steps {
                sh '''
                kubectl get service react-app || \
                kubectl expose deployment react-app --type=NodePort --port=80 --target-port=80
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'kubectl get all'
            }
        }
    }

    post {
        success {
            echo 'React CI/CD Pipeline Executed Successfully!'
        }

        failure {
            echo 'React CI/CD Pipeline Failed!'
        }
    }
}
