pipeline {
    agent any

    environment {
        AWS_REGION = "ap-south-1"
        AWS_ACCOUNT_ID = "475790160792"
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

        // DEV repos
        ECR_WEB_DEV = "web-dev"
        ECR_API_DEV = "api-dev"

        // PROD repos
        ECR_WEB_PROD = "web-prod"
        ECR_API_PROD = "api-prod"
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh '''
                        sonar-scanner \
                        -Dsonar.projectKey=devsecops \
                        -Dsonar.sources=. \
                        -Dsonar.host.url=http://3.110.102.16:9000 \
                        -Dsonar.login=YOUR_SONAR_TOKEN
                    '''
                }
            }
        }

        stage('OWASP Dependency Check') {
            steps {
                sh '''
                    echo "Running OWASP scan..."
                    # Install dependency-check if needed in agent
                    # dependency-check --project devsecops --scan . --format XML --out report.xml
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    env.TAG = "${GIT_COMMIT.substring(0,7)}-${BUILD_NUMBER}"
                }

                sh '''
                    docker build -t web:${TAG} ./web
                    docker build -t api:${TAG} ./api
                '''
            }
        }

        stage('Login to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_REGISTRY
                '''
            }
        }

        stage('Push to ECR - DEV') {
            when {
                branch "my-feature-branch"
            }
            steps {
                sh '''
                    docker tag web:${TAG} $ECR_REGISTRY/$ECR_WEB_DEV:${TAG}
                    docker tag api:${TAG} $ECR_REGISTRY/$ECR_API_DEV:${TAG}

                    docker push $ECR_REGISTRY/$ECR_WEB_DEV:${TAG}
                    docker push $ECR_REGISTRY/$ECR_API_DEV:${TAG}
                '''
            }
        }

        stage('Push to ECR - PROD') {
            when {
                branch "master"
            }
            steps {
                sh '''
                    docker tag web:${TAG} $ECR_REGISTRY/$ECR_WEB_PROD:${TAG}
                    docker tag api:${TAG} $ECR_REGISTRY/$ECR_API_PROD:${TAG}

                    docker push $ECR_REGISTRY/$ECR_WEB_PROD:${TAG}
                    docker push $ECR_REGISTRY/$ECR_API_PROD:${TAG}
                '''
            }
        }

        stage('Deploy to DEV (Helm)') {
            when {
                branch "my-feature-branch"
            }
            steps {
                sh '''
                    helm upgrade --install web ./application-helm-charts/web
                    helm upgrade --install api ./application-helm-charts/api
                '''
            }
        }

        stage('Deploy to PROD (Helm)') {
            when {
                branch "master"
            }
            steps {
                sh '''
                    helm upgrade --install web ./application-helm-charts/web
                    helm upgrade --install api ./application-helm-charts/api
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline SUCCESS"
        }
        failure {
            echo "Pipeline FAILED"
        }
    }
}