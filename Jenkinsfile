
pipeline {
    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven-3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar -Dsonar.projectKey=Devopscie02 -Dsonar.projectName=Devopscie02'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def qg = waitForQualityGate()

                        echo "Quality Gate: ${qg.status}"

                        if (qg.status != 'OK') {
                            error 'Quality Gate Failed!'
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
            echo 'SONARQUBE ANALYSIS SUCCESSFUL!'
            echo 'QUALITY GATE PASSED!'
        }

        failure {
            echo 'BUILD FAILED!'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
