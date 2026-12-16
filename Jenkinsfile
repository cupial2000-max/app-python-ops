

                    pipeline {
    agent any
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }
    environment {
        DOCKER_IMAGE = "dim-python:${env.BUILD_NUMBER}"
    }
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/cupial2000-max/app-python.git', branch: 'main'
            }
        }
        stage('Budowanie obrazu') {
            steps {
                script {
                    docker.build(env.DOCKER_IMAGE)
                    echo "Zbudowany obraz: ${env.DOCKER_IMAGE}"
                }
            }
        }
    }
}
