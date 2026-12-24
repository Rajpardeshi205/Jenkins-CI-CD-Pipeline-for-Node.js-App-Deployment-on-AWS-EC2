# Jenkins Pipeline With AWS EC2 → Nodejs

# Implementation Steps

## 1. Create EC2 Instance

Create An EC2 Instance With The Following Configuration:

- **Name:** `Jenkins-Leader`
- **Operating System:** Amazon Linux

![image.png](Images/image.png)

![image.png](Images/image%201.png)

![image.png](Images/image%202.png)

### 1.1 Connect To `Jenkins-Leader`

Connect To The `Jenkins-Leader` EC2 Instance Using SSH.

![image.png](Images/image%203.png)

## 2. Install Jenkins

### 2.1 Update And Upgrade The System

Run The Following Command:

```jsx
sudo yum update && sudo yum upgrade -y
```

![image.png](Images/image%204.png)

**Install Git**

```jsx
 sudo yum install git -y
```

### Install Jenkins Dependencies

Download The Jenkins Repository:

```
sudo wget -O /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/rpm-stable/jenkins.repo
```

Upgrade The System:

```
sudo dnf upgrade
```

Install Java 21 And Required Dependencies:

```
sudo dnf install fontconfig java-21
```

Install Jenkins:

```
sudo dnf install jenkins
```

Reload The Systemd Daemon:

```
sudo systemctl daemon-reload
```

Check Java Version

```jsx
java --version
```

![image.png](Images/image%205.png)

Check Jenkins Status

```jsx
 sudo systemctl status jenkins
```

![image.png](Images/image%206.png)

Start Jenkins

```jsx
 sudo systemctl start jenkins
```

![image.png](Images/image%207.png)

## 3. Verify Jenkins In The Browser

Copy The `Jenkins-Leader` Instance Public IP And Open Port `8080` In Your Browser:

```jsx
http://54.226.129.25:8080/login?from=%2F
```

![image.png](Images/image%208.png)

**Get The Initial Jenkins Password**
Run:

```jsx
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

![image.png](Images/image%209.png)

Copy The Password Displayed In The Terminal And Paste It Into The Jenkins Setup Page.

> **Security Note:** Never Publish Your Jenkins Initial Admin Password In A Public README, GitHub Repository, Or Screenshot.
> 

```jsx
3de716fefe8d4a589b6825a3417bf7f0
```

Paste & Continue

![image.png](Images/image%2010.png)

Install Suggested Plugins

Select:

**Install Suggested Plugins**

![image.png](Images/image%2011.png)

Jenkins Will Automatically Install The Required Plugins.

![image.png](Images/image%2012.png)

### Create Jenkins User

Fill In The Required Details To Create Your Jenkins Administrator Account.

![image.png](Images/image%2013.png)

### Jenkins URL

Jenkins Will Display The Jenkins URL.

![image.png](Images/image%2014.png)

Click **Start Using Jenkins**.

![image.png](Images/image%2015.png)

Jenkins Is Now Successfully Installed And Running.

![image.png](Images/image%2016.png)

## 4. Configure Jenkins Node Settings

Open Jenkins And Click On:

**Manage Jenkins → Nodes**

![image.png](Images/image%2017.png)

Click On Nodes

![image.png](Images/image%2018.png)

Open **Configure Monitors**.

![image.png](Images/image%2019.png)

Configure The Disk Space Monitoring Settings:

- **Select:** Don't Mark Agents Temporarily Offline
- **Free Space Threshold:** `0 GiB`
- **Free Space Warning Threshold:** `0 GiB`

Click **Apply And Save**.

![image.png](Images/image%2020.png)

If The Node Is Offline, Click:

**Bring This Node Back Online**

![image.png](Images/image%2021.png)

After Bringing The Node Online, Verify That The Jenkins Node Is Available.

![image.png](Images/image%2022.png)

## 5. Give Jenkins Sudo Permissions

Open The Sudoers Configuration:

```jsx
sudo visudo
```

![image.png](Images/image%2023.png)

Add The Following Line Below The `root` Entry:

```jsx
jenkins ALL=(ALL)       NOPASSWD: ALL
```

![image.png](Images/image%2024.png)

### Save The File

In Nano:

```jsx
Ctrl + O
Enter
Ctrl + X
```

This Allows The Jenkins User To Execute `sudo` Commands Without Being Prompted For A Password.

> **Security Note:** `NOPASSWD: ALL` Gives Jenkins Full Sudo Access. This Is Convenient For A Lab/Practice Environment, But For Production, It Is Better To Grant Only The Specific Sudo Permissions Required By Your Pipeline.
> 

## 6. Create Target Server Instance

Create Another EC2 Instance.

### Configuration

- **Name:** `Target-Server`
- **Operating System:** Amazon Linux

![image.png](Images/image%2025.png)

![image.png](Images/image%2026.png)

![image.png](Images/image%2027.png)

![image.png](Images/image%2028.png)

This Instance Will Be Used As The **Deployment Server** Where The Application Will Run.

## 7. Add `Target-Server` To `Jenkins-Leader`

Open Jenkins And Go To:

**Manage Jenkins → Credentials**

![image.png](Images/image%2017.png)

Select Credentials

![image.png](Images/image%2029.png)

Click **Add Credentials**.

![image.png](Images/image%2030.png)

Select:

**SSH Username With Private Key**

![image.png](Images/image%2031.png)

### Configure SSH Credentials

Enter The Required Details.

For Example:

- **Username:** `ec2-user`
- **ID:** `ec2-target-key`
- **Private Key:** Your EC2 `.pem` Private Key

Open Your Private Key File In Notepad And Copy Its Contents.

![image.png](Images/image%2032.png)

Open Your Key In Notepad And Copy

![image.png](Images/image%2033.png)

Paste The Private Key Into Jenkins And Click **Add**.

![image.png](Images/image%2034.png)

![image.png](Images/image%2035.png)

## 8. Create A Jenkins Pipeline Job

Click:

**New Item**

![image.png](Images/image%2036.png)

Enter The Job Name:

```
Movie-Review
```

Select:

**Pipeline**

![image.png](Images/image%2037.png)

## Configure Build History

Select:

**Discard Old Builds**

Configure:

- **Days To Keep Builds:** `1`
- **Max # Of Builds To Keep:** `1`

![image.png](Images/image%2038.png)

### 8.1 Configure Pipeline

Go To The **Pipeline** Section And Paste The Following Jenkinsfile:

```jsx
pipeline {
    agent any
 
 
    stages {
        stage('Checkout') {
            steps {
                // Pulls the latest code from your repository
                git branch: 'main', url: 'https://github.com/Rajpardeshi205/Jenkins-CI-CD-Pipeline-for-Node.js-App-Deployment-on-AWS-EC2.git'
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
```

### Important

Before Running The Pipeline, Change:

```
TARGET_IP = '54.167.105.172'
```

To The **Public IP Address Of Your Target-Server**.

Also Make Sure:

```
CRED_ID = 'ec2-target-key'
```

Matches The **Credential ID** You Created In Jenkins.

![image.png](Images/image%2039.png)

Click:

**Apply → Save**

### 8.2 Build The Pipeline

Open The `Movie-Review` Jenkins Job.

Click:

**Build Now**

![image.png](Images/image%2040.png)

Jenkins Will Execute The Pipeline Stages:

```
Checkout
   ↓
Install Node.js
   ↓
Install Dependencies
   ↓
Build Project
   ↓
Deploy To Target Server
```

After All Stages Complete Successfully, The Build Should Show:

**Success**

![image.png](Images/image%2041.png)

## 9. Verify The Application

Copy The Public IP Address Of The `Target-Server`.

Open Port `3000` In Your Browser:

```
http://54.167.105.172:3000/
```

![image.png](Images/image%2042.png)

If Everything Is Configured Correctly, Your Application Should Now Be Running On The Target Server.

## Pipeline Flow

**GitHub → Jenkins → Checkout → Install Dependencies → Build → SSH/SCP → Target Server → PM2 → Application**