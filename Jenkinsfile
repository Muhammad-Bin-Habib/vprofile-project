
pipeline {
    agent any

    environment {
        MAVEN_OPTS = '-Xms64m -Xmx256m'
        AWS_DEFAULT_REGION = 'us-east-1'
        ECR_URI = '930699228579.dkr.ecr.us-east-1.amazonaws.com/vprofile'
    }

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn -B -ntp -T 1 clean package'
            }
        }

        stage('Code Analysis - Checkstyle') {
            steps {
                sh 'mvn -B -ntp checkstyle:checkstyle'
            }
        }

        stage('SonarCloud Analysis') {
            when {
                expression { false }
            }
            steps {
                withCredentials([string(
                    credentialsId: 'sonarcloud-token',
                    variable: 'SONAR_TOKEN'
                )]) {
                    sh '''
                        export SONAR_SCANNER_JAVA_OPTS="-Xms128m -Xmx512m"
                        mvn -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \
                        -Dsonar.host.url=https://sonarcloud.io \
                        -Dsonar.organization=muhammad-bin-habib \
                        -Dsonar.projectKey=Muhammad-Bin-Habib_vprofile-project \
                        -Dsonar.token=$SONAR_TOKEN
                    '''
                }
            }
        }

        stage('Archive WAR') {
            steps {
                archiveArtifacts artifacts: 'target/*.war',
                                 fingerprint: true
                archiveArtifacts artifacts: 'target/reports/checkstyle.html',
                                 fingerprint: true
            }
        }

        stage('Checkout Docker Branch') {
            steps {
                dir('docker-src') {
                    git branch: 'docker',
                        url: 'https://github.com/devopshydclub/vprofile-project'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                dir('docker-src') {
                    sh '''
                        mvn -B -ntp -T 1 clean package
                        docker build -t vprofile-app:${BUILD_ID} \
                            -f Docker-files/app/Dockerfile .
                    '''
                }
            }
        }

        stage('Push to AWS ECR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-ecr-credentials',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh '''
                        set -e

                        aws ecr get-login-password --region us-east-1 |
                            docker login --username AWS --password-stdin \
                            930699228579.dkr.ecr.us-east-1.amazonaws.com

                        docker tag vprofile-app:${BUILD_ID} $ECR_URI:${BUILD_ID}
                        docker push $ECR_URI:${BUILD_ID}

                        docker rmi vprofile-app:${BUILD_ID} $ECR_URI:${BUILD_ID}
                    '''
                }
            }
        }
    }

    post {
        always {
            junit testResults: 'target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }
        success {
            echo 'VProfile CI/CD pipeline completed successfully!'
        }
        failure {
            echo 'VProfile CI/CD pipeline failed. Check the console output.'
        }
    }
}
