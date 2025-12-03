pipeline {
    agent any
    stages {
        stage('Build docker image') {
            steps {
            bat "docker build -t kubedemoapp:t1 "
            }
        }

    stage('Docker login') {
        steps {
        bat 'docker login -u vemularithika7 -p Rithika@22'
            }
        }

        stage("Push Docker Image into DockerHub") {
            steps {
                bat "docker tag kubedemoapp:v1 vemularithika7/sample:t1"
                bat "docker push vemularithika7/sample:t1"
            }
        }

    stage('Deploying to kubernetes') {
        steps {
            bat "kubectl apply -f deployment.yaml"
            bat "kubectl apply -f service.yaml "
            }
        }
    }

    post {
        success {
        echo " Pipleine Successful"
        }
        failure {
            echo "  Build Failed"
        }
    }
}
