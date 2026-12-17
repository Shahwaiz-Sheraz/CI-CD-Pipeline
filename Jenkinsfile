
pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        SCANNER_HOME = tool 'SonarScanner'
    }

    stages {
        stage('Pull Code') {
            steps {
                echo "✅ Pulled latest code from GitHub"
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo "🔍 Analyzing source code..."

                withSonarQubeEnv('SonarQube') {
                    sh "${SCANNER_HOME}/bin/sonar-scanner"
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "✅ Building Docker image..."
                sh 'docker build -t my-website-image .'
            }
        }

        stage('Deploy Website') {
            steps {
                echo "✅ Stopping old website..."
                sh 'docker stop my-site || true'
                sh 'docker rm my-site || true'

                echo "✅ Starting new website..."
                sh 'docker run -d --restart unless-stopped -p 8081:80 --name my-site my-website-image'

                echo "🎉 DEPLOYED → http://localhost:8081"
            }
        }
    }
}
