pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        // DockerHub
        DOCKERHUB_REPO = 'muralikallem/front-backend'
        DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'

        // AWS ECR
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '600138214497'

        // ECR_REPO = 'devops25/backend-java'
        // ECR_REGISTRY = '600138214497.dkr.ecr.ap-south-1.amazonaws.com'

        // Docker Image
        DOCKER_IMAGE = 'java-spring'
        IMAGE_TAG = "v${BUILD_NUMBER}"

        // SonarQube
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

                    echo "Workspace Files:"
                    ls -la

                    echo "Finding pom.xml:"
                    find . -type f -name pom.xml

                    echo "Finding Dockerfiles:"
                    find . -type f -name 'Dockerfile*'
                '''
            }
        }

        // 3. Maven Build
        stage('Maven Build') {
            steps {
                dir('springboot-backend') {
                    sh '''
                        echo "Starting Maven Build..."

                        if [ ! -f pom.xml ]; then
                            echo "ERROR: pom.xml not found!"
                            echo "Current directory:"
                            pwd
                            exit 1
                        fi

                        mvn clean package
                    '''
                }
            }
        }

        // 4. SonarQube Code Analysis
        stage('SonarQube Code Analysis') {
            steps {
                dir('springboot-backend') {
                    withSonarQubeEnv("${SONAR_SERVER_NAME}") {
                        sh '''
                            mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                                -Dsonar.projectName=${SONAR_PROJECT_KEY}
                        '''
                    }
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
                dir('springboot-backend') {
                    sh '''
                        docker build --pull \
                            -t ${DOCKER_IMAGE}:${IMAGE_TAG} \
                            -f Dockerfile_multi_stage \
                            .
                    '''
                }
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
                    '''
                }
            }
        }

        // 9. DockerHub Tagging
        stage('DockerHub Tagging') {
            steps {
                sh '''
                    docker tag \
                        ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        ${DOCKERHUB_REPO}:spring-${IMAGE_TAG}
                '''
            }
        }

        // 10. Push Image to DockerHub
        stage('Push Image to DockerHub') {
            steps {
                sh '''
                    docker push \
                        ${DOCKERHUB_REPO}:spring-${IMAGE_TAG}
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
                        --password-stdin ${ECR_REGISTRY}
                '''
            }
        }

        // 12. ECR Image Tagging
        stage('ECR Image Tagging') {
            steps {
                sh '''
                    docker tag \
                        ${DOCKER_IMAGE}:${IMAGE_TAG} \
                        ${ECR_REGISTRY}/${ECR_REPO}:spring-${IMAGE_TAG}
                '''
            }
        }

        // 13. Push Image to AWS ECR
        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push \
                        ${ECR_REGISTRY}/${ECR_REPO}:spring-${IMAGE_TAG}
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
