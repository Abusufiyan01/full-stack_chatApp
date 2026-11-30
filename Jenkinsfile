pipeline{
    agent any
        stages{
            stage('Checkout'){
                steps{
                    checkout scm 
                }

            }
            stage('Verify tools'){
                steps{
                    sh "docker --version"
                    sh "git --version"
                }
            }
        }
    
}