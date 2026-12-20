def sendStageEmail(String result) {
    emailext(
        from: 'swaroopreddym24@gmail.com',
        to: 'swaroopreddym24@gmail.com',
        subject: "${env.STAGE_NAME} - ${result} - Build #${env.BUILD_NUMBER}",
        body: """Job: ${env.JOB_NAME}
Build: #${env.BUILD_NUMBER}
Stage: ${env.STAGE_NAME}
Stage result: ${result}

The Jenkins console log up to the end of this stage is attached.
""",
        attachLog: true
    )
}

pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Maven would compile the Java source and package the application as a JAR.'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'JUnit with Maven Surefire would test individual components.'
                echo 'JUnit with Maven Failsafe would test how the components work together.'
            }
            post {
                success {
                    sendStageEmail('SUCCESS')
                }
                failure {
                    sendStageEmail('FAILURE')
                }
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Checkstyle would check the Java source against the project coding standards.'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'OWASP Dependency-Check would check project dependencies for known vulnerabilities.'
            }
            post {
                success {
                    sendStageEmail('SUCCESS')
                }
                failure {
                    sendStageEmail('FAILURE')
                }
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'AWS CodeDeploy would deploy the application to the staging EC2 instance.'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Newman would run a Postman collection against the staging API to verify that deployed endpoints work together.'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'AWS CodeDeploy would deploy the tested application to the production EC2 instance.'
            }
        }
    }
}
