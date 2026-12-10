pipeline {
    agent {
        kubernetes {
            defaultContainer 'node'
            yaml '''
apiVersion: v1
kind: Pod
spec:
  serviceAccountName: jenkins
  containers:
    - name: node
      image: node:20-alpine
      command: ["cat"]
      tty: true

    - name: kaniko
      image: gcr.io/kaniko-project/executor:v1.23.2-debug
      command: ["/busybox/cat"]
      tty: true

    - name: trivy
      image: public.ecr.aws/aquasecurity/trivy:0.71.0
      command: ["sh", "-c", "cat"]
      tty: true

    - name: kubectl
      image: alpine/k8s:1.32.13
      command: ["sh", "-c", "cat"]
      tty: true

    - name: python
      image: python:3.11-alpine
      command: ["sh", "-c", "cat"]
      tty: true
'''
        }
    }

    options {
        timestamps()
        timeout(time: 45, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    environment {
        APP_NAME = 'ai-cicd-nodeapp'
        APP_NAMESPACE = 'ai-cicd'
        OLLAMA_URL = 'http://ollama.ai-cicd.svc.cluster.local:11434'
        OLLAMA_MODEL = 'tinyllama:latest'
        IMAGE_NAME = 'ai-cicd-nodeapp'
        PIPELINE_STAGE = 'Starting'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    env.PIPELINE_STAGE = 'Checkout'
                }
                checkout scm
                sh '''
                    touch pipeline.log
                    git rev-parse --short HEAD > commit.txt
                    cat commit.txt
                '''
                script {
                    env.COMMIT_SHA = readFile('commit.txt').trim()
                }
            }
        }

        stage('Install Dependencies and Test') {
            steps {
                script {
                    env.PIPELINE_STAGE = 'Install Dependencies and Test'
                }
                container('node') {
                    sh '''
                        set -o pipefail
                        cd app
                        npm ci 2>&1 | tee -a ../pipeline.log
                        npm test -- --runInBand 2>&1 | tee -a ../pipeline.log
                    '''
                }
            }
        }

        stage('Build and Push Docker Image') {
            steps {
                script {
                    env.PIPELINE_STAGE = 'Build and Push Docker Image'
                }

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    script {
                        env.IMAGE = "${DOCKERHUB_USER}/${IMAGE_NAME}:${BUILD_NUMBER}"
                        env.IMAGE_LATEST = "${DOCKERHUB_USER}/${IMAGE_NAME}:latest"
                    }

                    container('kaniko') {
                        sh '''
                            set -eo pipefail
                            mkdir -p /kaniko/.docker

                            AUTH=$(printf '%s:%s' "$DOCKERHUB_USER" "$DOCKERHUB_PASSWORD" | base64 | tr -d '\n')

                            printf '{"auths":{"https://index.docker.io/v1/":{"auth":"%s"}}}' "$AUTH" > /kaniko/.docker/config.json

                            /kaniko/executor \
                              --context="dir://${WORKSPACE}" \
                              --dockerfile="${WORKSPACE}/Dockerfile" \
                              --destination="${IMAGE}" \
                              --destination="${IMAGE_LATEST}" \
                              --cache=true \
                              2>&1 | tee -a "${WORKSPACE}/pipeline.log"
                        '''
                    }
                }
            }
        }

        stage('Trivy Security Scan') {
            steps {
                script {
                    env.PIPELINE_STAGE = 'Trivy Security Scan'
                }
                container('trivy') {
                    sh '''
                        set -o pipefail
                        trivy image \
                          --no-progress \
                          --timeout 10m \
                          --severity HIGH,CRITICAL \
                          --exit-code 1 \
                          "$IMAGE" 2>&1 | tee -a "$WORKSPACE/pipeline.log"
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    env.PIPELINE_STAGE = 'Deploy to Kubernetes'
                }

                container('kubectl') {
                    sh '''
                        set -o pipefail

                        sed "s|REPLACE_IMAGE|${IMAGE}|g" k8s/deployment.yaml \
                          | kubectl apply -f - 2>&1 | tee -a pipeline.log

                        kubectl apply -f k8s/service.yaml 2>&1 | tee -a pipeline.log

                        kubectl apply -f k8s/hpa.yaml 2>&1 | tee -a pipeline.log

                        kubectl rollout status deployment/ai-cicd-nodeapp \
                          -n ai-cicd --timeout=180s 2>&1 | tee -a pipeline.log

                        kubectl get pods -n ai-cicd -o wide
                    '''
                }
            }
        }
    }

    post {
        failure {
            script {
                def failedStage = env.PIPELINE_STAGE ?: 'Unknown'
                def commit = env.COMMIT_SHA ?: 'Unavailable'

                container('python') {
                    withCredentials([
                        string(
                            credentialsId: 'slack-webhook',
                            variable: 'SLACK_WEBHOOK'
                        )
                    ]) {
                        sh """
                            python3 ai-analyzer/analyze_failure.py \
                              --job "\$JOB_NAME" \
                              --build "\$BUILD_NUMBER" \
                              --stage "${failedStage}" \
                              --build-url "\$BUILD_URL" \
                              --commit "${commit}" \
                              --logs-dir "\$WORKSPACE" \
                              --ollama-url "\$OLLAMA_URL" \
                              --model "\$OLLAMA_MODEL" \
                              --slack-webhook "\$SLACK_WEBHOOK"
                        """
                    }
                }
            }
        }

        always {
            archiveArtifacts(
                artifacts: 'pipeline.log,ai-report/**',
                allowEmptyArchive: true
            )
        }
    }
}
