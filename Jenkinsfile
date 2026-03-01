pipeline {
    agent any

    environment {
        APP_NAME        = 'spring-petclinic'
        AWS_REGION      = 'us-east-1'
        AMI_NAME        = "${APP_NAME}-ami-${BUILD_NUMBER}"
        TF_DIR          = 'terraform'
        PACKER_TEMPLATE = 'packer/app.pkr.hcl'
        JAR_NAME        = 'spring-petclinic-3.0.0.jar'
        DB_SECRET_NAME  = 'petclinic/db/credentials'
    }

    tools {
        maven 'Maven-3.9'
        jdk   'JDK-17'
    }

    stages {

        stage('Checkout') {
            steps {
                echo '📥 Cloning repository...'
                checkout scm
            }
        }

        stage('Build Application') {
            steps {
                echo '🔨 Building Java application with Maven...'
                sh 'mvn clean package -DskipTests'
                archiveArtifacts artifacts: "target/${JAR_NAME}", fingerprint: true
            }
        }

        stage('Run Tests') {
            steps {
                echo '🧪 Running unit tests...'
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Code Quality Check') {
            steps {
                echo '🔍 Running static code analysis...'
                sh 'mvn checkstyle:check'
                // Uncomment if SonarQube is configured:
                // sh 'mvn sonar:sonar -Dsonar.projectKey=${APP_NAME}'
            }
        }

        stage('Build AMI with Packer') {
            steps {
                echo '📦 Baking AMI using Packer + Ansible...'
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    sh """
                        packer init ${PACKER_TEMPLATE}
                        packer build \
                          -var 'ami_name=${AMI_NAME}' \
                          -var 'aws_region=${AWS_REGION}' \
                          -var 'jar_path=target/${JAR_NAME}' \
                          ${PACKER_TEMPLATE}
                    """
                }
            }
        }

        stage('Store DB Credentials in Secrets Manager') {
            steps {
                echo '🔐 Pushing DB credentials to AWS Secrets Manager...'
                withCredentials([
                    usernamePassword(
                        credentialsId: 'rds-credentials',
                        usernameVariable: 'DB_USER',
                        passwordVariable: 'DB_PASS'
                    ),
                    [$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-credentials']
                ]) {
                    sh """
                        aws secretsmanager put-secret-value \
                          --secret-id ${DB_SECRET_NAME} \
                          --secret-string '{"username":"'${DB_USER}'","password":"'${DB_PASS}'"}' \
                          --region ${AWS_REGION}
                    """
                }
            }
        }

        stage('Terraform Init') {
            steps {
                echo '🌍 Initialising Terraform...'
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    dir("${TF_DIR}") {
                        sh 'terraform init -reconfigure'
                    }
                }
            }
        }

        stage('Terraform Plan') {
            steps {
                echo '📋 Running Terraform plan...'
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    dir("${TF_DIR}") {
                        sh """
                            terraform plan \
                              -var 'ami_name=${AMI_NAME}' \
                              -var 'aws_region=${AWS_REGION}' \
                              -out=tfplan
                        """
                    }
                }
            }
        }

        stage('Approval Gate') {
            when {
                branch 'main'
            }
            steps {
                echo '⏸ Waiting for manual approval before applying...'
                timeout(time: 15, unit: 'MINUTES') {
                    input message: 'Deploy infrastructure to AWS?', ok: 'Approve & Deploy'
                }
            }
        }

        stage('Terraform Apply') {
            steps {
                echo '🚀 Applying Terraform changes...'
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials'
                ]]) {
                    dir("${TF_DIR}") {
                        sh 'terraform apply -auto-approve tfplan'
                    }
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                echo '✅ Verifying application is reachable via Load Balancer...'
                script {
                    def lbDns = sh(
                        script: "cd ${TF_DIR} && terraform output -raw alb_dns_name",
                        returnStdout: true
                    ).trim()
                    echo "Load Balancer DNS: ${lbDns}"
                    sh """
                        for i in 1 2 3 4 5; do
                            STATUS=\$(curl -s -o /dev/null -w '%{http_code}' http://${lbDns})
                            if [ "\$STATUS" = "200" ]; then
                                echo "✅ App is UP — HTTP \$STATUS"
                                exit 0
                            fi
                            echo "Attempt \$i — HTTP \$STATUS, retrying in 15s..."
                            sleep 15
                        done
                        echo "❌ App did not respond with 200 after 5 attempts"
                        exit 1
                    """
                }
            }
        }
    }

    post {
        success {
            echo '🎉 Pipeline completed successfully!'
            // slackSend channel: '#deployments', message: "✅ ${APP_NAME} deployed successfully (Build #${BUILD_NUMBER})"
        }
        failure {
            echo '❌ Pipeline failed. Check logs above.'
            // slackSend channel: '#deployments', message: "❌ ${APP_NAME} deployment FAILED (Build #${BUILD_NUMBER})"
        }
        always {
            cleanWs()
        }
    }
}