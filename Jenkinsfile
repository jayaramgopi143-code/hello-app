pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Cloning Repository'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t hello-app:v1 .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images'
            }
        }
       
        stage('Kubernetes Deploy Simulation') {
            steps {
                echo 'Deploying application to Kubernetes'

                sh 'kubectl apply --dry-run=client -f k8s/deployment.yaml'
                sh 'kubectl apply --dry-run=client -f k8s/service.yaml'

                echo 'Deployment simulation successful'
                  }
                }

       
    }
}
