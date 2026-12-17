pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B clean package'
            }
        }

        stage('Test') {
            steps {
                sh 'java -jar target/java-jenkins-aws.jar'
            }
        }

        stage('Deploy to AWS EC2') {
            when {
                branch 'main'
            }
            steps {
                withCredentials([
                    string(credentialsId: 'EC2_HOST', variable: 'EC2_HOST')
                ]) {
                    sshagent(credentials: ['ec2-ssh-key']) {
                        sh '''
                            set -eu
                            scp -o StrictHostKeyChecking=accept-new target/java-jenkins-aws.jar ec2-user@"$EC2_HOST":/home/ec2-user/app.jar
                            ssh -o StrictHostKeyChecking=accept-new ec2-user@"$EC2_HOST" '
                                pkill -f "[j]ava -jar /home/ec2-user/app.jar" || true
                                nohup java -jar /home/ec2-user/app.jar > /home/ec2-user/app.log 2>&1 < /dev/null &
                            '
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Java application pipeline completed successfully.'
        }
        failure {
            echo 'Jenkins pipeline failed. Check the stage logs.'
        }
    }
}
