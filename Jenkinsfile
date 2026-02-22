pipeline {
    agent {
        docker {
            image 'node:20'
            args '-u root:root'
        }
    }

    options {
        disableConcurrentBuilds(abortPrevious: true)
        buildDiscarder(logRotator(numToKeepStr: '5'))
    }

    stages {

        stage('Simulate Long Running Job') {
            steps {
                script {
                    lock('repo-lock') {
                       echo "Lock acquired by ${env.BRANCH_NAME}"
                        sleep(time: 40, unit: 'SECONDS')
                        echo "Lock releasing for ${env.BRANCH_NAME}"
                    }
                }
            }
        }       

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Print Basic Info') {
            steps {
                echo "===== BASIC BUILD INFO ====="
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Build ID: ${env.BUILD_ID}"
                echo "Build URL: ${env.BUILD_URL}"
                echo "Node Name: ${env.NODE_NAME}"
                echo "Workspace: ${env.WORKSPACE}"
            }
        }

        stage('Print Git Info') {
            steps {
                echo "===== GIT INFO ====="
                echo "Branch Name: ${env.BRANCH_NAME}"
                echo "Git Branch: ${env.GIT_BRANCH}"
                echo "Git Commit: ${env.GIT_COMMIT}"
                echo "Git URL: ${env.GIT_URL}"
                echo "Change ID (PR only): ${env.CHANGE_ID}"
                echo "Change Target (PR only): ${env.CHANGE_TARGET}"
                echo "Change Branch (PR only): ${env.CHANGE_BRANCH}"
            }
        }

        stage('Print All Environment Variables') {
            steps {
                echo "===== ALL ENV VARIABLES ====="
                sh 'printenv | sort'
            }
        }

        stage('List Files') {
            steps {
                echo "===== WORKSPACE FILES ====="
                sh 'ls -la'
            }
        }
    }
}