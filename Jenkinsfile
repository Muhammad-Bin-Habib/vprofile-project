
pipeline {
    agent any

    environment {
        MAVEN_OPTS = '-Xms64m -Xmx256m'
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
            when { expression { false } }
            steps {
                withCredentials([string(credentialsId: 'sonarcloud-token', variable: 'SONAR_TOKEN')]) {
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
    }

    post {
        always {
            junit testResults: 'target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }
        success {
            echo 'VProfile CI pipeline completed successfully!'
        }
        failure {
            echo 'VProfile CI pipeline failed. Check the console output.'
        }
    }
}
