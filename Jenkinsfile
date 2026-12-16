pipeline {
    agent any
    
    stages {
        stage('Pull Code') {
            steps {
                echo "✅ Pulling latest code from GitHub..."
            }
        }
        
        stage('SonarQube Scan') {
            steps {
                echo "✅ Running SonarQube analysis..."
                withSonarQubeEnv('SonarQube') {
                    sh 'sonar-scanner'
                }
            }
        }
        
        stage('Build & Deploy') {
            steps {
                echo "✅ Building Docker image..."
                sh 'cd /var/jenkins-project && docker build -t my-website-image .'
                
                echo "✅ Restarting website container..."
                sh 'docker stop my-site || true'
                sh 'docker rm my-site || true'
                sh 'docker run -d -p 8081:80 --name my-site my-website-image'
                
                echo "🎉 DEPLOYED → http://localhost:8081"
            }
        }
    }
}
