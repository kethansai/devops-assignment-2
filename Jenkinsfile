// ---------------------------------------------------------------------------
// Jenkinsfile — ACEest Fitness & Gym Management
// Full CI/CD Declarative Pipeline:
//   Checkout → Lint → Unit Tests (+coverage) → SonarQube → Build Image
//   → Test-in-Container → Push to Docker Hub → Deploy to Kubernetes
//   → Smoke Test → (Auto-Rollback on failure)
//
// Required Jenkins configuration:
//   • Credentials:  dockerhub-creds   (username+password)
//   • Credentials:  kubeconfig-creds  (secret file, kubeconfig)
//   • Tool:         SonarScanner      (name: "SonarScanner")
//   • Server:       SonarQube         (name: "SonarQube")
//   • SCM poll:     `H/2 * * * *`     (poll GitHub every 2 min)
// ---------------------------------------------------------------------------

pipeline {

    agent any

    triggers {
        // Requirement #4 — poll Git repo and trigger builds on changes
        pollSCM('H/2 * * * *')
    }

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        APP_NAME        = 'aceest-fitness'
        DOCKERHUB_USER  = 'aceestdevops'                       // <— change to your Docker Hub user
        IMAGE           = "${DOCKERHUB_USER}/${APP_NAME}"
        IMAGE_TAG       = "${IMAGE}:${env.BUILD_NUMBER}"
        LATEST_TAG      = "${IMAGE}:latest"
        K8S_NAMESPACE   = 'aceest-fitness'
        K8S_DEPLOYMENT  = 'aceest-fitness'
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Pulling latest code from GitHub — build #${env.BUILD_NUMBER}"
                checkout scm
            }
        }

        stage('Install & Lint') {
            steps {
                sh '''
                    python3 -m pip install --upgrade pip
                    pip3 install -r requirements.txt
                    flake8 app.py --max-line-length=120 --statistics
                '''
            }
        }

        stage('Unit Tests + Coverage') {
            steps {
                // Requirement #3 — Pytest with coverage + JUnit report for Sonar
                sh '''
                    pytest tests/ -v --tb=short \
                        --junitxml=pytest-report.xml \
                        --cov=app --cov-report=xml:coverage.xml --cov-report=term
                '''
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'pytest-report.xml'
                    archiveArtifacts artifacts: 'coverage.xml,pytest-report.xml',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('SonarQube Analysis') {
            // Requirement #7 — static analysis + quality gate
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build & Test Docker Image') {
            // Requirement #5 — containerize, then re-run tests inside the image
            steps {
                sh '''
                    docker build -t $IMAGE_TAG -t $LATEST_TAG .
                    docker run --rm $IMAGE_TAG pytest tests/ -v --tb=short
                '''
            }
        }

        stage('Push to Docker Hub') {
            // Requirement #5 — version-controlled central container registry
            steps {
                withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS')]) {
                    sh '''
                        echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
                        docker push $IMAGE_TAG
                        docker push $LATEST_TAG
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes (Rolling Update)') {
            // Requirement #6 — continuous delivery, default rolling strategy
            steps {
                withCredentials([file(credentialsId: 'kubeconfig-creds',
                                      variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl apply -f k8s/namespace.yaml
                        # substitute placeholders and apply rolling-update manifest
                        sed -e "s|DOCKERHUB_USER|$DOCKERHUB_USER|g" \
                            -e "s|IMAGE_TAG|$BUILD_NUMBER|g" \
                            k8s/rolling-update/deployment.yaml | kubectl apply -f -
                        kubectl -n $K8S_NAMESPACE rollout status \
                            deploy/$K8S_DEPLOYMENT --timeout=180s
                    '''
                }
            }
        }

        stage('Smoke Test') {
            // Validate the live deployment; failure triggers automatic rollback.
            steps {
                withCredentials([file(credentialsId: 'kubeconfig-creds',
                                      variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl -n $K8S_NAMESPACE run smoke-$BUILD_NUMBER \
                            --rm -i --restart=Never --image=curlimages/curl -- \
                            curl -fsS http://$K8S_DEPLOYMENT/ | grep '"status":"running"'
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✅ BUILD #${env.BUILD_NUMBER} SUCCEEDED — image ${IMAGE_TAG} deployed."
        }
        failure {
            // Requirement #6 — automatic rollback to last stable ReplicaSet
            echo "❌ BUILD #${env.BUILD_NUMBER} FAILED — attempting rollback."
            withCredentials([file(credentialsId: 'kubeconfig-creds',
                                  variable: 'KUBECONFIG')]) {
                sh '''
                    kubectl -n $K8S_NAMESPACE rollout undo \
                        deploy/$K8S_DEPLOYMENT || true
                    kubectl -n $K8S_NAMESPACE rollout status \
                        deploy/$K8S_DEPLOYMENT --timeout=120s || true
                '''
            }
        }
        always {
            sh 'docker logout || true'
            cleanWs()
        }
    }
}
