
pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
    }

    stages {

        stage('Check Git Branch') {
            steps {
                echo 'Jenkins Pipeline Started'
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Pull Git Content') {
            steps {
                dir('git-content') {
                    checkout scm
                }
            }
        }

        stage('Verify Downloaded Files') {
            steps {
                bat 'dir git-content'
                echo 'Git content successfully pulled!'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check the console output.'
        }
    }
}
