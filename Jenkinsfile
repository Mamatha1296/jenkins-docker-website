pipeline {
    agent { label 'docker' }

    stages {

        stage('Clone Code') {
            steps {
                echo "Cloning GitHub repository..."
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t my-website .'
            }
        }

        stage('Remove Old Container') {
            steps {
                echo "Removing old container if exists..."
                sh 'docker rm -f live-website || true'
            }
        }

        stage('Deploy Container') {
            steps {
                echo "Deploying website container..."
                sh 'docker run -d -p 8090:80 --name live-website my-website'
            }
        }

    }

    post {
        success {
            echo 'Deployment Successful! Website is Live.'
        }
        failure {
            echo 'Build Failed!'
        }
    }
}
