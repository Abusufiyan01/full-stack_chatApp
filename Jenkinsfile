pipeline{

    agent any

        options{
            skipDefaultCheckout(true)   // Skip the default checkout step
            buildDiscarder(logRotator(numToKeepStr: '10'))   // Keep only the last 10 builds
        }

        environment{

            BACKEND_IMAGE = 'abusufiyan70/chatapp-backend'   // Define the backend image name
            FRONTEND_IMAGE = 'abusufiyan70/chatapp-frontend'   // Define the frontend image name
        }

        stages{
            stage('Checkout'){
                steps{

                    script{
                        def scmVars =checkout scm // Checkout the source code from the configured SCM (Source Code Management) system and store the result in scmVars
                        env.GIT_COMMIT = scmVars.GIT_COMMIT  // Store the Git commit hash in an environment variable
                    }
                }

            }
            stage('Verify tools'){
                steps{
                    sh "docker --version" 
                    sh "git --version"
                }
            }
            stage('Build images'){
                steps{
                    script{
                        def shortCommit = env.GIT_COMMIT.take(7)
                        sh "docker build -t ${BACKEND_IMAGE}:${env.BUILD_NUMBER} -t ${BACKEND_IMAGE}:${shortCommit} ./backend"
                        sh "docker build -t ${FRONTEND_IMAGE}:${env.BUILD_NUMBER} -t ${FRONTEND_IMAGE}:${shortCommit} ./frontend"

                    }
                }
            }
        }
   
    
}