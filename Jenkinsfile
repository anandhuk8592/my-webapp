pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/anandhuk8592/my-webapp.git'
            }
        }
        stage('Verify Files') {
            steps {
                sh 'ls -la index.html'
            }
        }
        stage('Deploy to Web Server') {
            steps {
                sh '''
                    mkdir -p /var/www/html/my-webapp
                    rsync -av --delete ./ /var/www/html/my-webapp/ --exclude ".git" --exclude "Jenkinsfile"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline deployment succeeded!'
        }
        failure {
            echo 'Pipeline deployment failed!'
        }
    }
}
