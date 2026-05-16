pipeline {
    agent any
     tools {
        maven 'Maven'   
    }

    stages {
        stage('compile') {
            steps {
                sh 'mvn clean compile -DskipTests=true'
            }
        }

        stage('sonarqube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn sonar:sonar'
                }
            }
        }
    }
}
