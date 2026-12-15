
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '393060838514.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_REPOSITORY = 'finserv-microservices'
        IMAGE_NAME = 'account-service'
        COSIGN_KEY = '/var/lib/jenkins/.config/cosign/cosign.key'
        COSIGN_PUBLIC_KEY = '/var/lib/jenkins/.config/cosign/cosign.pub'

        K8S_CA_CERT = '/var/lib/jenkins/.config/k8s/ca.crt'
        K8S_NAMESPACE = 'finserv-accounts'
        K8S_DEPLOYMENT = 'account-service'
        K8S_CONTAINER = 'account-service'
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

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'k8s-deployer-token',
                        variable: 'K8S_TOKEN'
                    ),
                    string(
                        credentialsId: 'k8s-api-server',
                        variable: 'K8S_API_SERVER'
                    )
                ]) {
                    sh '''
                        set -eu

                        export KUBECONFIG=/dev/null

                        IMAGE_DIGEST=$(cat image-digest.txt)

                        if ! printf '%s' "$IMAGE_DIGEST" |
                             grep -Eq '^sha256:[a-f0-9]{64}$'; then
                            echo "Invalid image digest"
                            exit 1
                        fi

                        IMAGE_REF="$ECR_REGISTRY/$ECR_REPOSITORY@$IMAGE_DIGEST"

                        echo "Deploying verified image:"
                        echo "$IMAGE_REF"

                        kubectl \
                          --server="$K8S_API_SERVER" \
                          --certificate-authority="$K8S_CA_CERT" \
                          --token="$K8S_TOKEN" \
                          set image \
                          deployment/$K8S_DEPLOYMENT \
                          $K8S_CONTAINER="$IMAGE_REF" \
                          -n "$K8S_NAMESPACE"

                        echo "Waiting for Kubernetes rollout..."

                        kubectl \
                          --server="$K8S_API_SERVER" \
                          --certificate-authority="$K8S_CA_CERT" \
                          --token="$K8S_TOKEN" \
                          rollout status \
                          deployment/$K8S_DEPLOYMENT \
                          -n "$K8S_NAMESPACE" \
                          --timeout=180s

                        DEPLOYED_IMAGE=$(kubectl \
                          --server="$K8S_API_SERVER" \
                          --certificate-authority="$K8S_CA_CERT" \
                          --token="$K8S_TOKEN" \
                          get deployment "$K8S_DEPLOYMENT" \
                          -n "$K8S_NAMESPACE" \
                          -o jsonpath='{.spec.template.spec.containers[?(@.name=="account-service")].image}')

                        if [ "$DEPLOYED_IMAGE" != "$IMAGE_REF" ]; then
                            echo "Deployed image digest does not match!"
                            exit 1
                        fi

                        echo "Kubernetes deployment successful"
                        echo "Verified deployed image: $DEPLOYED_IMAGE"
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
