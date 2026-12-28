pipeline {
    agent any

        options {
            skipDefaultCheckout(true)   // Skip the default checkout step
            buildDiscarder(logRotator(numToKeepStr: '10'))   // Keep only the last 10 builds
        }

        environment {
            BACKEND_IMAGE = 'abusufiyan70/chatapp-backend'   // Define the backend image name
            FRONTEND_IMAGE = 'abusufiyan70/chatapp-frontend'   // Define the frontend image name
        }

        stages {
            stage('Checkout') {
                steps {
                    script {
                        def scmVars = checkout scm // Checkout the source code from the configured SCM (Source Code Management) system and store the result in scmVars
                        env.GIT_COMMIT = scmVars.GIT_COMMIT  // Store the Git commit hash in an environment variable
                        env.SHORT_COMMIT = env.GIT_COMMIT.take(7)  // Store the first 7 characters of the Git commit hash in an environment variable
                    }
                }
            }

            stage('Verify tools') {
                steps {
                    sh 'docker --version'
                    sh 'git --version'
                }
            }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'  // Define the SonarScanner tool to be used for code analysis

                    withSonarQubeEnv('SonarQube') {  // Use the SonarQube environment configured in Jenkins
                        sh "${scannerHome}/bin/sonar-scanner"  // Run the SonarQube scanner to analyze the code quality and send the results to the SonarQube server
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {  // Wait for the SonarQube quality gate result for a maximum of 5 minutes
                    waitForQualityGate abortPipeline: true  // Abort the pipeline if the quality gate fails
                }
            }
        }

            stage('Build images') {
                steps {
                    script {
                        sh "docker build --pull -t ${BACKEND_IMAGE}:${env.BUILD_NUMBER} -t ${BACKEND_IMAGE}:${env.SHORT_COMMIT} ./backend"
                        sh "docker build --pull -t ${FRONTEND_IMAGE}:${env.BUILD_NUMBER} -t ${FRONTEND_IMAGE}:${env.SHORT_COMMIT} ./frontend"
                    }
                }
            }

            stage('Trivy Scan') {
                steps {
                    sh 'mkdir -p reports'

                    sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock:ro -v trivy-cache:/root/.cache/ aquasec/trivy:0.77.0 image --exit-code 1 --pkg-types os --severity CRITICAL "$FRONTEND_IMAGE:$BUILD_NUMBER" '  // Run a Trivy scan on the frontend image and exit with code 1 if any critical vulnerabilities are found
                    sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock:ro -v trivy-cache:/root/.cache/ aquasec/trivy:0.77.0 image --exit-code 1 --pkg-types os --severity CRITICAL "$BACKEND_IMAGE:$BUILD_NUMBER" '
                    sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock:ro -v trivy-cache:/root/.cache/ -v jenkins_jenkins-data:/jenkins-home aquasec/trivy:0.77.0 image --exit-code 0 --pkg-types library --format json --output /jenkins-home/workspace/ChatApp-Pipeline/reports/backend-library-report.json "$BACKEND_IMAGE:$BUILD_NUMBER" '
                }
            }

            stage('Push to Docker Hub') {
                steps {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                        sh 'echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin'
                        sh 'docker push "$BACKEND_IMAGE:$BUILD_NUMBER"'
                        sh 'docker push "$BACKEND_IMAGE:$SHORT_COMMIT"'
                        sh 'docker push "$FRONTEND_IMAGE:$BUILD_NUMBER"'
                        sh 'docker push "$FRONTEND_IMAGE:$SHORT_COMMIT"'
                    }
                }
            }

            stage('Update GitOps Repository') {
                steps {
                    script {
                        dir('gitops') {
                            checkout([
                                $class: 'GitSCM',
                                branches: [[name: '*/main']],
                                userRemoteConfigs: [[
                                    url: 'https://github.com/Abusufiyan01/chatapp-gitops.git',
                                    credentialsId: 'github-chatapp-gitops'
                                ]]
                            ])

                            sh '''
                                sed -i -E "s|(image: abusufiyan70/chatapp-backend:).*|\\1${SHORT_COMMIT}|" backend/deployment.yaml
                                sed -i -E "s|(image: abusufiyan70/chatapp-frontend:).*|\\1${SHORT_COMMIT}|" frontend/deployment.yaml

                                echo "Updated GitOps image tags:"
                                grep "image:" backend/deployment.yaml
                                grep "image:" frontend/deployment.yaml
                            '''

                            sh '''
                                echo "Checking Git changes..."
                                git diff --check
                                git status --short
                                git diff -- backend/deployment.yaml frontend/deployment.yaml
                            '''

                            sh '''
                                git config user.name "Jenkins"
                                git config user.email "jenkins@chatapp.local"
                            '''

                            sh '''
                                git add backend/deployment.yaml frontend/deployment.yaml

                                if ! git diff --cached --quiet; then
                                    git commit -m "Update ChatApp images to $SHORT_COMMIT"
                                else
                                    echo "No image changes to commit."
                                fi
                            '''

                            withCredentials([usernamePassword(
                                credentialsId: 'github-chatapp-gitops',
                                usernameVariable: 'GIT_USERNAME',
                                passwordVariable: 'GIT_PASSWORD'
                            )]) {
                                sh '''
                                    set +x

                                    ASKPASS=$(mktemp)
                                    trap 'rm -f "$ASKPASS"' EXIT

                                    cat > "$ASKPASS" <<'EOF'
#!/bin/sh
case "$1" in
    *Username*) printf '%s\n' "$GIT_USERNAME" ;;
    *Password*) printf '%s\n' "$GIT_PASSWORD" ;;
    *) exit 1 ;;
esac
EOF

                                    chmod 700 "$ASKPASS"

                                    GIT_ASKPASS="$ASKPASS" GIT_TERMINAL_PROMPT=0 git push origin HEAD:main
                                '''
                            }
                        }
                    }
                }
            }
        }

        post {
        always {
            sh 'docker logout'
            archiveArtifacts allowEmptyArchive:true,  artifacts:'reports/*.json', fingerprint:true  // Archive the Trivy scan reports as build artifacts and allow empty archives and fingerprint them for tracking
        }
        }
}
