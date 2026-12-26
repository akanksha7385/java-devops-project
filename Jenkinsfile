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

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                    fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Java application pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
