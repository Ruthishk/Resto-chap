
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'ruthishk/nextchapter'
        CONTAINER_NAME = 'nextchapter'
        HOST_PORT = '8081'
    }

    stages {

        stage('1. GitHub Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('2. Website Validation') {
            steps {
                sh '''
                    test -f index.html
                    test -f menu.html
                    test -f styles.css
                    test -f Dockerfile
                    echo "Website files validated successfully"
                '''
            }
        }

        stage('3. Build Docker Image') {
            steps {
                sh '''
                    docker build -t $IMAGE_NAME:$BUILD_NUMBER .
                    docker tag $IMAGE_NAME:$BUILD_NUMBER $IMAGE_NAME:latest
                '''
            }
        }

        stage('4. Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push $IMAGE_NAME:$BUILD_NUMBER
                        docker push $IMAGE_NAME:latest

                        docker logout
                    '''
                }
            }
        }

        stage('5. Deploy Docker Container') {
            steps {
                sh '''
                    docker pull $IMAGE_NAME:$BUILD_NUMBER

                    docker rm -f $CONTAINER_NAME || true

                    docker run -d \
                        --name $CONTAINER_NAME \
                        -p $HOST_PORT:80 \
                        --restart unless-stopped \
                        $IMAGE_NAME:$BUILD_NUMBER
                '''
            }
        }

        stage('6. Verify Deployment') {
            steps {
                sh '''
                    docker ps
                    curl -f http://localhost:$HOST_PORT/
                    echo "Deployment successful"
                '''
            }
        }
    }

    post {
        success {
            echo 'THE NEXT CHAPTER deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
