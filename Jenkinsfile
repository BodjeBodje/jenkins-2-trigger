pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t amadou11/jenkins-demo .'
            }
        }
        stage('Login & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub', passwordVariable: 'password', usernameVariable: 'username')]) {
                    echo '${password} | docker login -u ${username} --password-stdin'
    // some block
                sh 'docker push amadou11/jenkins-demo'
            }
        }
}
    }
}
