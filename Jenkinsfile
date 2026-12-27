

pipeline {
    agent any

    environment {
        DOCKER_IMAGE = '7385646304/java-devops-app'
        MINIKUBE_HOST = '172.31.9.202'
    }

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
                archiveArtifacts artifacts: 'target/*.jar',
                    fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t $DOCKER_IMAGE:$BUILD_NUMBER .
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_IMAGE:$BUILD_NUMBER
                        docker tag $DOCKER_IMAGE:$BUILD_NUMBER \
                            $DOCKER_IMAGE:latest
                        docker push $DOCKER_IMAGE:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                sshagent(credentials: ['minikube-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=yes \
                            ubuntu@$MINIKUBE_HOST \
                            "kubectl set image deployment/java-devops-app \
                            java-devops-container=$DOCKER_IMAGE:$BUILD_NUMBER && \
                            kubectl rollout status deployment/java-devops-app --timeout=180s"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Application successfully built, pushed and deployed!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}


