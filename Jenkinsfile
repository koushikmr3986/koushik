
pipeline {

    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven-3'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                echo 'Compiling Maven project'
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running JUnit tests'
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging Maven project'
                bat 'mvn package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube Analysis'

                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211:sonar -Dsonar.projectKey=Devopscie02 -Dsonar.projectName=Devopscie02'
                }
            }
        }

        stage('Quality Gate') {
            steps {
                echo 'Waiting for SonarQube Quality Gate'

                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def qg = waitForQualityGate()

                        echo "Quality Gate Status: ${qg.status}"

                        if (qg.status != 'OK') {
                            error 'Quality Gate Failed!'
                        }

                        echo 'QUALITY GATE PASSED!'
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
            echo 'Check Console Output for errors.'
        }

        aborted {
            echo 'BUILD ABORTED!'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
