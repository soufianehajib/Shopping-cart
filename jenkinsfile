pipeline {
    agent any

    stages {
        stage('compile') {
            steps {
                sh 'mvn clean compile -DskipTests=true'
            }
        }
	stage('sonarqube'){
	     withSonarQubeEnv('sonar-server') { 
                    sh 'mvn sonar:sonar'
                }

	}
    }
}
