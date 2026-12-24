pipeline {

    agent none

    options {
        skipDefaultCheckout(true)
    }

    environment {

        DOCKERHUB_USERNAME = 'YOUR_DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'nexora-website'
        DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'

        GITHUB_REPOSITORY_URL = 'https://github.com/YOUR_GITHUB_USERNAME/company-website.git'

        IMAGE_NAME = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        CONTAINER_NAME = 'nexora-website'
    }

    stages {

        // ===== PART 1: RUNS ON THE BUILD SERVER =====

        stage('Build Server Tasks') {

            agent {
                label 'build-server'
            }

            stages {

                // STAGE 1: CHECKOUT SOURCE CODE
                stage('Checkout') {

                    steps {

                        echo 'Fetching source code from GitHub...'

                        git branch: 'main',
                            url: "${GITHUB_REPOSITORY_URL}"

                        echo 'GitHub checkout completed.'
                    }
                }


                // STAGE 2: BUILD DOCKER IMAGE
                stage('Docker Image Build') {

                    steps {

                        echo 'Building Docker image...'

                        sh '''
                            docker build \
                            -t $IMAGE_NAME:$BUILD_NUMBER \
                            -t $IMAGE_NAME:latest .
                        '''

                        echo 'Docker image build completed.'
                    }
                }


                // STAGE 3: DOCKER HUB LOGIN
                stage('Docker Hub Login') {

                    steps {

                        echo 'Logging in to Docker Hub...'

                        withCredentials([
                            usernamePassword(
                                credentialsId: env.DOCKERHUB_CREDENTIAL_ID,
                                usernameVariable: 'DH_USER',
                                passwordVariable: 'DH_PASS'
                            )
                        ]) {

                            sh '''
                                set +x

                                echo "$DH_PASS" | docker login \
                                -u "$DH_USER" --password-stdin
                            '''
                        }

                        echo 'Docker Hub login completed.'
                    }
                }


                // STAGE 4: PUSH DOCKER IMAGE
                stage('Docker Image Push') {

                    steps {

                        echo 'Pushing Docker image to Docker Hub...'

                        sh '''
                            docker push $IMAGE_NAME:$BUILD_NUMBER
                            docker push $IMAGE_NAME:latest
                        '''

                        echo 'Docker image pushed successfully.'
                    }

                    post {
                        always {
                            sh 'docker logout || true'
                        }
                    }
                }
            }
        }


        // ===== PART 2: RUNS ON THE DEPLOYMENT SERVER =====

        stage('Deployment Server Tasks') {

            agent {
                label 'deploy-server'
            }

            stages {

                // STAGE 5: CHECK DEPLOYMENT SERVER
                stage('Check Deployment Server') {

                    steps {

                        echo 'Checking deployment server...'

                        sh '''
                            hostname
                            docker --version
                            curl --version
                        '''

                        echo 'Deployment server is ready.'
                    }
                }


                // STAGE 6: PULL LATEST IMAGE
                stage('Pull Latest Image') {

                    steps {

                        echo 'Verifying website deployment...'

                        sh '''
                            sleep 3

                            docker ps --filter name=$CONTAINER_NAME

                            curl -fsS -o /dev/null \
                            http://localhost:9090

                            echo "Website is running successfully!"
                        '''
                    }
                }
            }
        }
    }


    post {

        success {
            echo 'SUCCESS: Nexora website deployed successfully!'
            echo 'Open http://DEPLOYMENT-PUBLIC-IP:9090'
        }

        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }
    }
}
```
