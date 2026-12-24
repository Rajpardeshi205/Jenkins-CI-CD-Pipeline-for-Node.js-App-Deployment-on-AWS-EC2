pipeline {
    agent any
 
 
    stages {
        stage('Checkout') {
            steps {
                // Pulls the latest code from your repository
                git branch: 'main', url: 'https://github.com/Rajpardeshi205/movie-review-app.git'
            }
        }
 
        stage('Install Node.js') {
            steps {
                // Download and install Node.js via script
                sh '''
                    sudo yum install -y nodejs
                '''
            }
        }
 
        stage('Install Dependencies') {
            steps {
                // Install all project dependencies
                sh 'rm -rf node_modules'
                sh 'rm -f package-lock.json'
 
                sh 'npm cache clean --force'
                sh 'npm install'
            }
        }
 
        stage('Build Project') {
            steps {
                // Create the production build using Vite
                sh 'npm run build'
            }
        }
 
        stage('Deploy to Target Server') {
            environment {
                TARGET_IP = '54.167.105.172' // Replace with your EC2 IP
                CRED_ID   = 'ec2-target-key'      // The ID you made in Jenkins Credentials
                APP_DIR   = '~/node-app'          // Where to copy the app on the target server
            }
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: "${CRED_ID}", keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
                    // 1. Create a folder for the app on the remote server
                    sh 'ssh -i $SSH_KEY -o StrictHostKeyChecking=no $SSH_USER@$TARGET_IP "mkdir -p $APP_DIR"'
 
                    // 2. Copy the built 'dist' folder from Jenkins to the remote server
                    sh 'scp -i $SSH_KEY -o StrictHostKeyChecking=no -r dist/ $SSH_USER@$TARGET_IP:$APP_DIR/'
                    // 3. Connect to the remote server, restart PM2, and serve the new files
                    sh '''
                    ssh -i $SSH_KEY -o StrictHostKeyChecking=no $SSH_USER@$TARGET_IP "
                        sudo yum install -y nodejs
                        sudo npm install -g pm2
                        npx pm2 delete node-static-app || true
                        cd $APP_DIR
                        npx pm2 serve dist 3000 --name 'node-static-app' --spa
                    "
                    '''
                }
            }
        }
    }
}
