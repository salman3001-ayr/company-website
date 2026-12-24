
pipeline {

    agent none

    environment {
        DOCKERHUB_USERNAME = 'DOCKERHUB_USERNAME'
        DOCKERHUB_REPOSITORY = 'DOCKERHUB_REPOSITORY'
        DOCKERHUB_CREDENTIAL_ID = 'DOCKERHUB_CREDENTIAL_ID'
        GITHUB_REPOSITORY_URL = 'GITHUB_REPOSITORY_URL'

        IMAGE_TAG = 'latest'
        CONTAINER_NAME = 'company-website'
    }

    stages {

        // =====================================
        // BUILD SERVER: CHECKOUT SOURCE CODE
        // =====================================

        stage('Checkout Source Code') {

            agent {
                label 'build-server'
            }

            steps {
                echo 'Fetching source code from GitHub...'

                git branch: 'main',
                    url: "${GITHUB_REPOSITORY_URL}"
            }
        }

        // =====================================
        // BUILD SERVER: BUILD DOCKER IMAGE
        // =====================================

        stage('Build Docker Image') {

            agent {
                label 'build-server'
            }

            steps {
                echo 'Building Docker image on build-server...'

                sh '''
                    docker build \
                    -t ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG} .
                '''
            }
        }

        // =====================================
        // BUILD SERVER: LOGIN AND PUSH
        // =====================================

        stage('Push Image to Docker Hub') {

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
                            --username "$DOCKER_USER" \
                            --password-stdin

                        docker push \
                            ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}

                        docker logout
                    '''
                }
            }
        }

        // =====================================
        // DEPLOY SERVER: PULL IMAGE
        // =====================================

        stage('Pull Docker Image') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Pulling latest image on deployment server...'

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
                            --username "$DOCKER_USER" \
                            --password-stdin

                        docker pull \
                            ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}

                        docker logout
                    '''
                }
            }
        }

        // =====================================
        // DEPLOY SERVER: REMOVE OLD CONTAINER
        // =====================================

        stage('Stop Previous Container') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Stopping previous application container...'

                sh '''
                    docker stop ${CONTAINER_NAME} || true

                    docker rm ${CONTAINER_NAME} || true
                '''
            }
        }

        // =====================================
        // DEPLOY SERVER: RUN NEW CONTAINER
        // =====================================

        stage('Deploy Application') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Starting new application container...'

                sh '''
                    docker run -d \
                        --name ${CONTAINER_NAME} \
                        --restart unless-stopped \
                        -p 9090:80 \
                        ${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}
                '''
            }
        }

        // =====================================
        // DEPLOY SERVER: VERIFY DEPLOYMENT
        // =====================================

        stage('Verify Deployment') {

            agent {
                label 'deploy-server'
            }

            steps {

                echo 'Verifying application deployment...'

                sh '''
                    set -eu

                    docker ps --filter "name=^/${CONTAINER_NAME}$"

                    for attempt in $(seq 1 15); do

                        if curl -fsS http://localhost:9090/ -o /dev/null; then
                            echo "SUCCESS: Application is accessible on port 9090"
                            exit 0
                        fi

                        echo "Waiting for application to become available..."
                        sleep 2

                    done

                    echo "ERROR: Application deployment verification failed"
                    docker logs ${CONTAINER_NAME}
                    exit 1
                '''
            }
        }

    }

    post {

        success {
            echo 'Company Landing Page deployed successfully!'
            echo 'Application URL: http://DEPLOYMENT_SERVER_IP:9090'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
