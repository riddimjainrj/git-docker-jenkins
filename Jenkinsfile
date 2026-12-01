pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify project files') {
            steps {
                sh 'test -f app.py'
                sh 'test -f requirements.txt'
                sh 'test -f Dockerfile'
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build -t git-docker-jenkins-app:${BUILD_NUMBER} .'
            }
        }

        stage('Smoke test container') {
            steps {
                sh '''
                    set -e
                    container_name="app-test-${BUILD_NUMBER}"

                    docker run -d --name "$container_name" \
                        "git-docker-jenkins-app:${BUILD_NUMBER}"

                    trap 'docker rm -f "$container_name" >/dev/null 2>&1 || true' EXIT

                    sleep 3

                    docker exec "$container_name" python -c \
                        'import urllib.request; print(urllib.request.urlopen("http://127.0.0.1:5000/health").read().decode())'
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        set -eu

                        IMAGE="git-docker-jenkins-app:${BUILD_NUMBER}"
                        HUB_IMAGE="${DOCKERHUB_USER}/git-docker-jenkins-app:${BUILD_NUMBER}"
                        LATEST_IMAGE="${DOCKERHUB_USER}/git-docker-jenkins-app:latest"

                        printf '%s' "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin

                        docker tag "$IMAGE" "$HUB_IMAGE"
                        docker tag "$IMAGE" "$LATEST_IMAGE"

                        docker push "$HUB_IMAGE"
                        docker push "$LATEST_IMAGE"

                        docker logout
                    '''
                }
            }
        }
    }
}