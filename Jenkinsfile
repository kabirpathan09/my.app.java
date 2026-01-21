pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/kabirpathan09/my-java-app.git'
            }
        }

        stage('Build Java') {
            steps {
                sh '''
                  javac -d out src/main/java/com/kabir/app/App.java
                  jar cfe app.jar com.kabir.app.App -C out .
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-java-image .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                  docker rm -f my-java-container || true
                  docker run -d --name my-java-container my-java-image
                '''
            }
        }
    }
}
