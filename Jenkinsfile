pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        // DockerHub Configuration
        DOCKERHUB_REPO = 'muralikallem/front-backend'
        DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'

        // AWS Configuration
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '600138214497'

        // Docker Image Configuration
        DOCKER_IMAGE = 'java-spring'
        IMAGE_TAG = "v${BUILD_NUMBER}"

        // SonarQube Configuration
        SONAR_PROJECT_KEY = 'springboot-backend'
        SONAR_SERVER_NAME = 'SonarQube'
    }

    stages {

        // 1. Git Checkout
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Verify Project Structure
        stage('Verify Project Structure') {
            steps {
                sh '''
                    echo "Current Workspace:"
                    pwd

                    echo "Listing Project Files:"
                    ls -la

                    echo "Checking pom.xml:"
                    test -f pom.xml || {
                        echo "ERROR: pom.xml not found!"
                        find . -name pom.xml
                        exit 1
                    }

                    echo "Checking Dockerfile:"
                    test -f Dockerfile_multi_stage || {
                        echo "ERROR: Dockerfile_multi_stage not found!"
                        exit 1
                    }

                    echo "Project structure verified successfully!"
                '''
            }
        }

        // 3. Maven Build
        stage('Maven Build') {
            steps {
                sh '''
                    echo "Starting Maven Build..."

                    mvn clean package

                    echo "Maven Build Completed!"
                '''
            }
        }

        // 4. SonarQube Code Analysis
        stage('SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv("${SONAR_SERVER_NAME}") {
                    sh '''
                        echo "Starting SonarQube Analysis..."

                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                            -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                            -Dsonar.projectName=${SONAR_PROJECT_KEY}

                        echo "SonarQube Analysis Completed!"
                    '''
                }
            }
        }

        // 5. SonarQube Quality Gate
        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // 6. Docker Image Build
        stage('Docker Image Build') {
            steps {
                sh '''
                    echo "Building Docker Image..."

                    docker build --pull \
                        -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        -f Dockerfile_multi_stage \
                        .

                    echo "Docker Image Built Successfully!"
                '''
            }
        }

        /*
        // 7. Trivy Docker Image Scan
        stage('Trivy Docker Image Scan') {
            steps {
                sh '''
                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        ${DOCKER_IMAGE}:${IMAGE_TAG}
                '''
            }
        }
        */

        // 8. DockerHub Login
        stage('DockerHub Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                            --username "$DOCKER_USER" \
                            --password-stdin

                        echo "DockerHub Login Successful!"
                    '''
                }
            }
        }

        // 9. DockerHub Image Tagging
        stage('DockerHub Tagging') {
            steps {
                sh '''
                    echo "Tagging Docker Image..."

                    docker tag \
                        ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        ${DOCKERHUB_REPO}:spring-${IMAGE_TAG}

                    echo "Docker Image Tagged Successfully!"
                '''
            }
        }

        // 10. Push Image to DockerHub
        stage('Push Image to DockerHub') {
            steps {
                sh '''
                    echo "Pushing Image to DockerHub..."

                    docker push \
                        ${DOCKERHUB_REPO}:spring-${IMAGE_TAG}

                    echo "Docker Image Pushed Successfully!"
                '''
            }
        }

        /*
        // 11. AWS ECR Login
        stage('AWS ECR Login') {
            steps {
                sh '''
                    aws ecr get-login-password \
                        --region ${AWS_REGION} | \
                    docker login \
                        --username AWS \
                        --password-stdin \
                        ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
                '''
            }
        }

        // 12. ECR Image Tagging
        stage('ECR Image Tagging') {
            steps {
                sh '''
                    docker tag \
                        ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/devops25/backend-java:spring-${IMAGE_TAG}
                '''
            }
        }

        // 13. Push Image to AWS ECR
        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push \
                        ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/devops25/backend-java:spring-${IMAGE_TAG}
                '''
            }
        }
        */
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check Jenkins console output.'
        }

        aborted {
            echo 'CI/CD Pipeline was aborted.'
        }

        cleanup {
            cleanWs()
        }
    }
}
