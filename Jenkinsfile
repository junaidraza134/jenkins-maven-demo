pipeline {
    agent any

  tools {
    jdk 'JDK-8'
    maven 'Maven-3'
}

    stages {

        stage('Build Maven Project') {
            steps {
                bat 'mvn clean package'
            }
        }

    }
}