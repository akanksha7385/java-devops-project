



pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Java project from GitHub'
                git branch: 'main',
                    url: 'https://github.com/akanksha7385/java-devops-project.git'
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Java application'
                sh 'mvn clean package'
            }
        }

        stage('Unit Test') {
            steps {
                echo 'Running JUnit tests'
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube code analysis'

                withSonarQubeEnv('SonarQube') {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.3.0.6276:sonar \
                        -Dsonar.projectKey=java-devops-project \
                        -Dsonar.projectName=java-devops-project
                    '''
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                echo 'Archiving Maven JAR file'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t java-devops-app:latest .'
            }
        }
    }

    post {
        success {
            echo 'Java application pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
