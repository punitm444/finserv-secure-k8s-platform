pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '393060838514.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_REPOSITORY = 'finserv-microservices'
        IMAGE_NAME = 'account-service'
        COSIGN_KEY = '/var/lib/jenkins/.config/cosign/cosign.key'
        COSIGN_PUBLIC_KEY = '/var/lib/jenkins/.config/cosign/cosign.pub'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      services/account-service
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh '''
                    set -eu

                    docker rm -f account-service-test || true

                    docker run -d \
                      --name account-service-test \
                      -p 127.0.0.1:18000:8000 \
                      ${IMAGE_NAME}:${BUILD_NUMBER}

                    for i in $(seq 1 20); do
                      if curl -fsS http://127.0.0.1:18000/health; then
                        echo "Health check passed"
                        exit 0
                      fi
                      sleep 2
                    done

                    docker logs account-service-test
                    exit 1
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 0 \
                      --format table \
                      --output trivy-report.txt \
                      ${IMAGE_NAME}:${BUILD_NUMBER}

                    cat trivy-report.txt
                '''
            }
        }

        stage('Push to Amazon ECR') {
            steps {
                sh '''
                    set -eu

                    IMAGE_TAG="${IMAGE_NAME}-${BUILD_NUMBER}"
                    IMAGE_URI="$ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG"

                    aws ecr get-login-password \
                      --region "$AWS_REGION" |
                    docker login \
                      --username AWS \
                      --password-stdin "$ECR_REGISTRY"

                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} "$IMAGE_URI"
                    docker push "$IMAGE_URI"

                    IMAGE_DIGEST=$(aws ecr describe-images \
                      --repository-name "$ECR_REPOSITORY" \
                      --image-ids imageTag="$IMAGE_TAG" \
                      --region "$AWS_REGION" \
                      --query 'imageDetails[0].imageDigest' \
                      --output text)

                    echo "$IMAGE_DIGEST" > image-digest.txt

                    echo "Image pushed successfully"
                    echo "Digest: $IMAGE_DIGEST"
                '''
            }
        }

        stage('Cosign Image Signing') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'cosign-key-password',
                        variable: 'COSIGN_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu

                        IMAGE_DIGEST=$(cat image-digest.txt)
                        IMAGE_REF="$ECR_REGISTRY/$ECR_REPOSITORY@$IMAGE_DIGEST"

                        cosign sign --yes \
                          --key "$COSIGN_KEY" \
                          "$IMAGE_REF"

                        echo "Image signed successfully"
                    '''
                }
            }
        }

        stage('Verify Image Signature') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'cosign-key-password',
                        variable: 'COSIGN_PASSWORD'
                    )
                ]) {
                    sh '''
                        set -eu

                        IMAGE_DIGEST=$(cat image-digest.txt)
                        IMAGE_REF="$ECR_REGISTRY/$ECR_REPOSITORY@$IMAGE_DIGEST"

                        cosign verify \
                          --key "$COSIGN_PUBLIC_KEY" \
                          "$IMAGE_REF"

                        echo "Image signature verified successfully"
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker rm -f account-service-test || true
                docker rmi ${IMAGE_NAME}:${BUILD_NUMBER} || true
            '''

            archiveArtifacts(
                artifacts: 'trivy-report.txt,image-digest.txt',
                allowEmptyArchive: true
            )
        }
    }
}