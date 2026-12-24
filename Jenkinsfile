
pipeline {

    agent none

    environment {
        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'
        DOCKERHUB_CREDENTIAL_ID = 'DOCKERHUB_CREDENTIAL_ID'
        GITHUB_REPOSITORY_URL = 'GITHUB_REPOSITORY_URL'

        APP_NAME = 'devops-website'
        IMAGE_TAG = 'latest'
        CONTAINER_PORT = '9090'
    }

    stages {

        // =====================================
        // STAGE 1: CHECKOUT SOURCE CODE
        // =====================================

        stage('Git Checkout') {

            agent {
                label 'build-server'
            }

            steps {

                echo 'Fetching source code from GitHub'

                git branch: 'main',
                    url: "${GITHUB_REPOSITORY_URL}"

            }
        }


        // =====================================
        // STAGE 2: BUILD DOCKER IMAGE
        // =====================================

        stage('Build Docker Image') {

            agent {
                label 'build-server'
            }

            steps {

                echo 'Building Docker image on build-server'

                sh """
                    docker build -t ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG} .
                """

            }
        }


        // =====================================
        // STAGE 3: LOGIN TO DOCKER HUB
        // =====================================

        stage('Docker Hub Login') {

            agent {
                label 'build-server'
            }

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKERHUB_CREDENTIAL_ID}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {

                    sh '''
                        set +x

                        echo "$DOCKER_PASSWORD" | docker login \
                            -u "$DOCKER_USER" \
                            --password-stdin
                    '''

                }

            }
        }


        // =====================================
        // STAGE 4: PUSH IMAGE TO DOCKER HUB
        // =====================================

        stage('Push Docker Image') {

            agent {
                label 'build-server'
            }

            steps {

                echo 'Pushing Docker image to Docker Hub'

                sh """
                    docker push ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}
                """

            }
        }


        // =====================================
        // STAGE 5: PULL IMAGE ON DEPLOY SERVER
        // =====================================

        stage('Pull Docker Image') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Pulling Docker image on deployment server'

                sh """
                    docker pull ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}
                """

            }
        }


        // =====================================
        // STAGE 6: REMOVE OLD CONTAINER
        // =====================================

        stage('Remove Previous Container') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Removing previous application container'

                sh """
                    docker rm -f ${APP_NAME} || true
                """

            }
        }


        // =====================================
        // STAGE 7: DEPLOY NEW CONTAINER
        // =====================================

        stage('Deploy Application') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Starting new application container'

                sh """
                    docker run -d \
                        --name ${APP_NAME} \
                        --restart unless-stopped \
                        -p ${CONTAINER_PORT}:80 \
                        ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}
                """

            }
        }


        // =====================================
        // STAGE 8: VERIFY DEPLOYMENT
        // =====================================

        stage('Verify Deployment') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Verifying application deployment'

                sh '''
                    for i in $(seq 1 15); do

                        if curl -fsS http://localhost:9090/ > /dev/null; then
                            echo "Application deployed successfully!"
                            exit 0
                        fi

                        echo "Waiting for application..."
                        sleep 2

                    done

                    echo "Application deployment verification failed!"
                    docker logs devops-website
                    exit 1
                '''

            }
        }

    }


    // =====================================
    // POST BUILD ACTIONS
    // =====================================

    post {

        success {
            echo 'CI/CD Pipeline completed successfully!'
            echo 'Application URL: http://DEPLOY_SERVER_IP:9090'
        }

        failure {
            echo 'CI/CD Pipeline failed. Please check Jenkins logs.'
        }

        always {
            echo 'Pipeline execution completed.'
        }

    }

}
