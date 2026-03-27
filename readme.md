# Automated CI/CD Pipeline for Node.js Application Deployment Using Jenkins
### Project Overview
This project demonstrates how to deploy a **Node.js application** using a **CI/CD pipeline** built with Jenkins.

The pipeline automatically:
- Pulls source code from GitHub
- Builds the Node.js application
- Deploys it to a target Ubuntu server
- Reflects code changes automatically using webhooks

The final application runs on port 3000 and is accessible via the public IP of the target server.
## Architecture 

![alt text](Images/diagram.jpeg)

**Components** :
1. **Jenkins Server (Ubuntu Instance)**
  - Runs Jenkins on port 8080
  - Executes CI/CD pipeline
  - Uses SSH to connect to target server
2. **Target Server (Ubuntu Instance)**
- Hosts Node.js application
- Runs app using PM2
- Exposes port 3000
3. **GitHub Repository**
- Stores project code
- Contains:
    - app.js
    - package.json
    - jenkinsfile
4. Webhook
- Triggers Jenkins build automatically when code is pushed
## Services & Tools Used
1. Ubuntu EC2 Instances : Jenkins and Target server
2. Jenkins : CI/CD automation
3. GitHub : Source code management
4. Node.js : Application runtime
5. NPM : Package manager
6. PM2 : Process manager for Node app
7. SSH : Secure remote deployment
8. Webhook : Automatic build trigger
### Project Structure
```
node-repo/
│
├── app.js
├── package.json
├── jenkinsfile
└── README.md
```
- **app.js** - 
Main Node.js application file running on port 3000.
- **package.json** - Contains dependencies and start scripts.
- **Jenkinsfile** - Defines pipeline stages:
    - Checkout
    - Install dependencies
    - Deploy via SSH
    - Restart application using PM2
## Implementation Steps 
### Step 1: Create Infrastructure
1. Created two Ubuntu instances:
    - **Jenkins**
    - **Target Server**
2. Opened Security Group Ports:
    - 8080 → Jenkins
    - 3000 → Node.js App
    - 22 → SSH

![alt text](Images/instances.png)
### Step 2: Setup Target Server
SSH into target-server:
```
sudo apt update
sudo apt install nodejs npm -y
sudo npm install pm2 -g
```
![alt text](Images/update.png)

![alt text](Images/nodejs.png)

![alt text](Images/npm.png)
### Step 3: Setup Jenkins Server
1. Installed Jenkins
```
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins
```
2. Access :
```
http://<Jenkins-Public-IP>:8080
```
3. Installed Required Plugins :
    - Git Plugin
    - Github Plugin 
    - Pipeline Plugin
    - SSH Agent Plugin

![alt text](Images/plugin.png)

![alt text](<Images/plugin (2).png>)
### Step 4: Create GitHub Repository
Created repository (node-repo) with :
- app.js
- package.json
- jenkinsfile
```
https://github.com/SayaliA2003/node-repo.git
```
Pushed code to GitHub.

![alt text](Images/push.png)
![alt text](Images/node-repo.png)
### Step 5: Configure Jenkins Credentials
1. Go to :
```
Manage Jenkins → Credentials → Global
```
2. Add new credential:
- Type: SSH Username with Private Key
- Name: node-app-key
- Add private key for target server

![alt text](Images/Cred.png)
### Step 6: Create Jenkins Pipeline
1. Created New Item
2. Select **Pipeline**
3. Named it : ```node-cicd-pipeline```
4. Enabled :
- GitHub hook trigger for GITScm polling
5. SCM Configuration :
- Type: Git
- Repository URL: GitHub Repo URL
- Script Path: ```jenkinsfile```

![alt text](Images/pipeline.png)

![alt text](Images/trigger.png)

![alt text](Images/ScM.png)

![alt text](<Images/pipeline -.png>)
Save and Build.
### Step 7: Deployment Verification
Open browser:
```
http://<Target-Server-Public-IP>:3000
```
**Output** : Node.js application is visible.

![alt text](Images/result.png)
## Automatic Deployment Using Webhook
### Step 8: Configure Webhook in GitHub
1. Go to GitHub repo
2. Settings → Webhooks
3. Add webhook:
- Payload URL:
```
http://<Jenkins-Public-IP>:8080/github-webhook/
```
- Content Type : application/json
- Save

![alt text](Images/webhook.png)
### Step 9: Test Automatic Deployment
1. Modified ```app.js```
2. Commit & Pushed to GitHub

![alt text](Images/change.jpeg)
3. Jenkins automatically triggers build
4. Pipeline redeploys application
5. Refreshed browser

**Output** : Changes are reflected automatically.

![alt text](Images/output.jpeg)
### ◆ Pipeline Workflow 
**Stages Overview**
1. **Clone Repository Stage** : Jenkins pulls the latest code from the GitHub repository.
2. **Upload Files Stage** : Using SSH credentials, Jenkins creates a directory on the target server and copies the project files using ```scp```.
3. **Install & Start App Stage** : Jenkins connects to the server, installs dependencies using ```npm install```, and starts or restarts the Node.js app using **PM2**.
### ◆ CI/CD Workflow
```
Code Change → GitHub Push → Webhook → Jenkins Trigger →
Pipeline Execution → SSH Deploy → PM2 Restart → Live Application Updated
```
## Outcomes
-  Automated deployment
-  Zero manual server deployment
-  Faster release cycle
-  Reduced human error
- Continuous Integration & Continuous Deployment
-  Real-time update reflection
### Security Considerations
- Used SSH private key authentication
- Restricted ports in Security Group
- Credentials stored securely in Jenkins
## Conclusion
This project successfully demonstrates a complete CI/CD pipeline implementation for a Node.js application using :
- Jenkins for automation
- GitHub for version control
- Ubuntu servers for hosting
- PM2 for process management

The pipeline ensures:
- Automatic build triggering
- Continuous deployment
  Instant reflection of code changes
- Reliable production workflow

This setup provides a strong foundation for DevOps practices .