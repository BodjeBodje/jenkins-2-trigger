pipeline {
    agent any
    environment {
        IMAGE_NAME = "amadou11/jenkins-demo"
        IMAGE_TAG = "$BUILD_NUMBER"
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }
        stages {
        stage('Clean') {
            steps {
                sh 'cleanWs()'
            }
        }
        stage('Login & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', passwordVariable: 'password', usernameVariable: 'username')]) {
                    sh 'echo ${password} | docker login -u ${username} --password-stdin'
            }
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
                sh 'docker logout'
        }
}
    }
}
