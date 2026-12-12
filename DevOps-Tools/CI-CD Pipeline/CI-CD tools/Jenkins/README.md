# Jenkins – Complete Learning Guide

## 1. Jenkins Kya Hai?

Jenkins aik open-source automation server hai jo software development ke process ko automate karne ke liye use hota hai.

Jenkins ka main purpose Continuous Integration (CI) aur Continuous Delivery/Deployment (CD) ko automate karna hai.

Jab developer apna code GitHub ya GitLab par push karta hai, Jenkins automatically:

1. Repository se latest code download karta hai.
2. Dependencies install karta hai.
3. Application build karta hai.
4. Automated tests run karta hai.
5. Code quality check karta hai.
6. Docker image build karta hai.
7. Application ko server par deploy karta hai.

Is poore process ko Jenkins Pipeline kehte hain.

### Jenkins Ki Example

Suppose humne React aur Node.js ki application banayi hai.

Normally deployment ke liye developer ko manually:

- Code pull karna hota hai.
- Dependencies install karni hoti hain.
- Application build karni hoti hai.
- Tests run karne hote hain.
- Server par application deploy karni hoti hai.

Jenkins in tamam steps ko automatically perform kar sakta hai.

---

## 2. Jenkins Kyun Use Karte Hain?

Jenkins software development aur deployment process ko fast, reliable aur automated banata hai.

### Main Benefits

**1. Automation**

Manual tasks automatically perform kar sakte hain.

**2. Continuous Integration**

Multiple developers ka code automatically integrate aur test kar sakte hain.

**3. Continuous Deployment**

Successful build ke baad application automatically production server par deploy ho sakti hai.

**4. Time Saving**

Repeated manual tasks automate ho jate hain.

**5. Error Reduction**

Automated testing aur deployment se human errors kam hote hain.

**6. Plugin Support**

Jenkins mein thousands of plugins available hain jo different tools ke sath integration provide karte hain.

**7. Open Source**

Jenkins free aur open-source automation server hai.

---

## 3. Jenkins Architecture

Jenkins master-agent architecture use karta hai.

Is architecture mein aik central Jenkins Controller hota hai jo different Agents ko manage karta hai.

### Architecture Components

#### 1. Jenkins Controller

Controller Jenkins ka central component hota hai.

Iski responsibilities:

- Jenkins dashboard provide karna.
- Jobs aur pipelines manage karna.
- Build schedules manage karna.
- Agents ko tasks assign karna.
- Build results store karna.
- Credentials manage karna.

#### 2. Jenkins Agent

Agent aik separate machine ya environment hota hai jo Jenkins ke assigned tasks execute karta hai.

Example:

- Controller: Ubuntu Server
- Agent 1: Linux
- Agent 2: Windows
- Agent 3: Docker Environment

Is tarah different environments mein parallel builds run kiye ja sakte hain.

#### 3. Executor

Executor aik execution slot hota hai jo agent ya controller par build task run karta hai.

Agar kisi agent par 2 executors configured hain to woh simultaneously 2 build tasks execute kar sakta hai.

#### 4. Jenkins Dashboard

Dashboard se hum:

- Jobs create kar sakte hain.
- Pipelines execute kar sakte hain.
- Build logs check kar sakte hain.
- Build history dekh sakte hain.
- Plugins install kar sakte hain.
- Credentials configure kar sakte hain.

---

## 4. Jenkins Installation

Jenkins ko Linux, Windows, macOS aur Docker par install kiya ja sakta hai.

### Ubuntu Installation

Java install karein:

```bash
sudo apt update

sudo apt install fontconfig openjdk-21-jre -y
```

Java version check karein:

```bash
java -version
```

Jenkins repository add karein:

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
```

Repository configure karein:

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/" | \
sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Jenkins install karein:

```bash
sudo apt update

sudo apt install jenkins -y
```

Jenkins start karein:

```bash
sudo systemctl enable jenkins

sudo systemctl start jenkins
```

Status check karein:

```bash
sudo systemctl status jenkins
```

### Jenkins Dashboard

Browser mein open karein:

```text
http://localhost:8080
```

Agar remote VPS par Jenkins install hai:

```text
http://SERVER_IP:8080
```

### Initial Admin Password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Password enter karein aur recommended plugins install kar dein.

Official installation guide:

https://www.jenkins.io/doc/book/installing/

---

## 5. Jenkins Jobs

Jenkins mein Job aik task ya automation process hota hai.

Different types ke jobs available hain.

### 1. Freestyle Project

Simple automation tasks ke liye use hota hai.

Example:

- GitHub repository clone karna.
- Shell command execute karna.
- Application build karna.

### 2. Pipeline

Pipeline complex CI/CD workflows automate karne ke liye use hoti hai.

Example:

```text
GitHub
   |
   v
Build
   |
   v
Test
   |
   v
Docker Build
   |
   v
Deploy
```

### 3. Multibranch Pipeline

Different Git branches ke liye automatically pipelines create karta hai.

Example:

```text
main
develop
feature/login
feature/dashboard
```

Har branch ke liye separate pipeline execute ho sakti hai.

### 4. Multi-Configuration Project

Different environments aur configurations mein builds execute karne ke liye use hota hai.

Example:

- Linux
- Windows
- Different Java versions

---

## 6. Jenkins Pipeline Kya Hai?

Jenkins Pipeline aik automated workflow hai jo software development aur deployment ke multiple stages define karta hai.

Pipeline ko generally `Jenkinsfile` mein define kiya jata hai.

Example workflow:

```text
Developer Push Code
       |
       v
GitHub Repository
       |
       v
Jenkins Trigger
       |
       v
Install Dependencies
       |
       v
Build Application
       |
       v
Run Tests
       |
       v
Build Docker Image
       |
       v
Push Image to Registry
       |
       v
Deploy Application
```

### Pipeline Ke Types

#### 1. Declarative Pipeline

Declarative Pipeline simple aur structured syntax provide karti hai.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }
}
```

#### 2. Scripted Pipeline

Scripted Pipeline Groovy-based syntax use karti hai aur complex logic ke liye flexibility provide karti hai.

Example:

```groovy
node {
    stage('Build') {
        echo 'Building Application'
    }

    stage('Test') {
        echo 'Running Tests'
    }

    stage('Deploy') {
        echo 'Deploying Application'
    }
}
```

---

## 7. Jenkinsfile

`Jenkinsfile` aik configuration file hai jisme Jenkins Pipeline define hoti hai.

Is file ko application ki Git repository mein store kiya jata hai.

Example project structure:

```text
my-project/
│
├── src/
├── public/
├── tests/
├── package.json
├── package-lock.json
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### Basic Jenkinsfile

```groovy
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading Source Code'
            }
        }

        stage('Install') {
            steps {
                echo 'Installing Dependencies'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Application'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'
            }
        }
    }
}
```

### Jenkinsfile Components

**pipeline**

Pipeline ka starting block hota hai.

**agent**

Define karta hai ke pipeline kis machine ya environment par execute hogi.

```groovy
agent any
```

**stages**

Pipeline ke tamam stages define karta hai.

**stage**

Workflow ka aik individual step ya phase represent karta hai.

**steps**

Stage ke andar execute hone wale commands define karta hai.

**post**

Pipeline complete hone ke baad actions perform karta hai.

Example:

```groovy
post {
    always {
        echo 'Pipeline Finished'
    }

    success {
        echo 'Build Successful'
    }

    failure {
        echo 'Build Failed'
    }
}
```

---

## 8. Jenkins Pipeline with Node.js

Ab aik practical example dekhte hain jisme Jenkins Node.js application build aur test karega.

### Project Structure

```text
node-app/
│
├── src/
├── package.json
├── package-lock.json
└── Jenkinsfile
```

### Jenkinsfile

```groovy
pipeline {
    agent any

    tools {
        nodejs 'NodeJS'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/username/node-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }

    post {
        success {
            echo 'Application Built Successfully'
        }

        failure {
            echo 'Application Build Failed'
        }
    }
}
```

Note: Jenkins mein NodeJS tool configure hona chahiye aur project ke `package.json` mein `build` aur `test` scripts available honi chahiye.

---

## 9. Jenkins Plugins

Jenkins plugins additional functionality provide karte hain.

Inki help se Jenkins ko different development aur deployment tools ke sath integrate kiya ja sakta hai.

### Important Plugins

| Plugin | Purpose |
|---|---|
| Git Plugin | Git repositories integrate karna |
| GitHub Plugin | GitHub integration |
| Pipeline Plugin | Pipeline support |
| Docker Pipeline | Docker integration |
| NodeJS Plugin | Node.js environment |
| Maven Integration | Maven builds |
| Credentials Plugin | Credentials management |
| SSH Agent Plugin | SSH authentication |
| Blue Ocean | Pipeline visualization |
| Slack Notification | Slack notifications |
| JUnit Plugin | Test reports |
| SonarQube Scanner | Code quality analysis |

Plugins install karne ke liye:

```text
Manage Jenkins
    |
    v
Plugins
    |
    v
Available Plugins
```

Official Plugin Directory:

https://plugins.jenkins.io/

---

## 10. Jenkins with GitHub

Jenkins GitHub repository ke sath integrate ho sakta hai.

Jab developer repository mein code push karta hai, Jenkins automatically pipeline trigger kar sakta hai.

### Integration Process

1. GitHub repository create karein.
2. Project mein `Jenkinsfile` add karein.
3. Jenkins mein GitHub repository configure karein.
4. Webhook setup karein.
5. Pipeline create karein.
6. Code push karein.
7. Jenkins automatically build execute karega.

### GitHub Webhook

Webhook aik HTTP request hoti hai jo GitHub kisi event par Jenkins ko send karta hai.

Example:

```text
Developer Push
      |
      v
GitHub Webhook
      |
      v
Jenkins Server
      |
      v
Pipeline Trigger
```

Webhook URL ka example:

```text
http://YOUR_SERVER_IP:8080/github-webhook/
```

Production mein Jenkins ko HTTPS aur secure network access ke sath configure karna chahiye.

---

## 11. Jenkins with Docker

Jenkins Docker ke sath integrate ho kar application ki Docker images automatically build kar sakta hai.

### Workflow

```text
GitHub
   |
   v
Jenkins
   |
   v
Install Dependencies
   |
   v
Run Tests
   |
   v
Docker Build
   |
   v
Docker Image
   |
   v
Docker Registry
```

### Dockerfile Example

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]
```

### Jenkinsfile Example

```groovy
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/username/node-app.git'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t my-node-app:latest .'
            }
        }

        stage('Docker Run') {
            steps {
                sh '''
                docker rm -f my-node-app || true

                docker run -d \
                  --name my-node-app \
                  -p 3000:3000 \
                  my-node-app:latest
                '''
            }
        }
    }
}
```

Note: Jenkins agent par Docker CLI aur Docker daemon accessible hona chahiye. Production mein Jenkins ko Docker access dene se pehle security implications samajhna zaroori hai.

---

## 12. Jenkins with AWS

Jenkins AWS services ke sath integrate ho sakta hai.

Common AWS services:

- EC2
- ECR
- ECS
- EKS
- S3
- CodeDeploy

### Example Workflow

```text
GitHub
   |
   v
Jenkins
   |
   v
Build Application
   |
   v
Docker Image
   |
   v
AWS ECR
   |
   v
AWS ECS / EKS
   |
   v
Production
```

### Common Use Cases

**AWS EC2**

Application ko EC2 instance par deploy karna.

**AWS ECR**

Docker images store karna.

**AWS ECS**

Containerized applications run karna.

**AWS EKS**

Kubernetes-based container orchestration.

**AWS S3**

Build artifacts aur static files store karna.

---

## 13. Jenkins Credentials Management

Credentials Management Jenkins ka important security feature hai.

Iski help se passwords, API keys, SSH keys aur access tokens securely store kiye ja sakte hain.

Example credentials:

- GitHub Personal Access Token
- Docker Hub Password
- AWS Access Keys
- SSH Private Key
- Database Password

### Credentials Add Karna

```text
Manage Jenkins
      |
      v
Credentials
      |
      v
System
      |
      v
Global Credentials
      |
      v
Add Credentials
```

### Jenkinsfile Example

```groovy
pipeline {
    agent any

    stages {
        stage('Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                    echo "$DOCKER_PASS" | docker login \
                      -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }
    }
}
```

Credentials ko kabhi bhi directly Jenkinsfile ya Git repository mein hardcode nahi karna chahiye.

---

## 14. Jenkins Environment Variables

Environment variables dynamic configuration provide karte hain.

Jenkins automatically kuch built-in variables provide karta hai.

| Variable | Purpose |
|---|---|
| BUILD_NUMBER | Current build number |
| BUILD_ID | Build identifier |
| JOB_NAME | Job ka naam |
| BUILD_URL | Build URL |
| WORKSPACE | Workspace directory |
| BRANCH_NAME | Current branch |
| JENKINS_URL | Jenkins server URL |

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Environment') {
            steps {
                echo "Build Number: ${env.BUILD_NUMBER}"

                echo "Job Name: ${env.JOB_NAME}"

                echo "Workspace: ${env.WORKSPACE}"
            }
        }
    }
}
```

Custom environment variables:

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'my-application'
        NODE_ENV = 'production'
    }

    stages {
        stage('Check') {
            steps {
                echo "Application: ${env.APP_NAME}"

                echo "Environment: ${env.NODE_ENV}"
            }
        }
    }
}
```

---

## 15. Jenkins Build Triggers

Build Trigger define karta hai ke pipeline kab execute hogi.

### Common Triggers

**1. GitHub Webhook**

Code push hone par pipeline execute hoti hai.

**2. Poll SCM**

Jenkins periodically repository check karta hai.

**3. Build Periodically**

Scheduled time par pipeline execute hoti hai.

**4. Upstream Job**

Aik job complete hone ke baad doosri job trigger hoti hai.

### Cron Example

```groovy
pipeline {
    agent any

    triggers {
        cron('H 2 * * *')
    }

    stages {
        stage('Backup') {
            steps {
                echo 'Running Daily Backup'
            }
        }
    }
}
```

Yeh example daily approximately 2 AM par execute hota hai.

---

## 16. Jenkins Parallel Execution

Jenkins parallel stages support karta hai.

Iska purpose multiple tasks simultaneously execute karna hai.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Parallel Tests') {

            parallel {

                stage('Frontend Tests') {
                    steps {
                        echo 'Running Frontend Tests'
                    }
                }

                stage('Backend Tests') {
                    steps {
                        echo 'Running Backend Tests'
                    }
                }

                stage('Security Tests') {
                    steps {
                        echo 'Running Security Tests'
                    }
                }
            }
        }
    }
}
```

Is approach se build time reduce ho sakta hai.

---

## 17. Jenkins with Kubernetes

Jenkins Kubernetes ke sath integrate ho kar dynamically build agents create kar sakta hai.

Jab pipeline execute hoti hai to Kubernetes mein temporary Pods create ho sakte hain.

### Workflow

```text
Jenkins Controller
       |
       v
Kubernetes Cluster
       |
       v
Build Agent Pod
       |
       v
Application Build
       |
       v
Docker Image
       |
       v
Kubernetes Deployment
```

### Benefits

- Dynamic build agents.
- Parallel builds.
- Resource management.
- Container-based execution.
- Scalable CI/CD infrastructure.

---

## 18. Jenkins Build Artifacts

Build artifacts woh files hoti hain jo application build hone ke baad generate hoti hain.

Examples:

- JAR files
- WAR files
- ZIP files
- Build folders
- Test reports

### Archive Artifacts Example

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'mkdir -p dist'

                sh 'echo "Build Complete" > dist/app.txt'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'dist/**',
                fingerprint: true
        }
    }
}
```

Artifacts ko Jenkins build page se access kiya ja sakta hai.

---

## 19. Jenkins Testing

Jenkins automated testing integrate kar sakta hai.

Different testing tools:

- Jest
- Vitest
- Mocha
- JUnit
- PyTest
- Selenium
- Cypress
- Playwright

### Example

```groovy
pipeline {
    agent any

    stages {
        stage('Install') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }
}
```

### Test Reports

JUnit XML report publish karne ke liye:

```groovy
post {
    always {
        junit 'reports/**/*.xml'
    }
}
```

Project ko test reports generate karni chahiye aur Jenkins mein JUnit plugin installed hona chahiye.

---

## 20. Jenkins Security

Production environment mein Jenkins security bohat important hai.

### Important Security Practices

**1. Authentication**

Jenkins dashboard ko authentication ke baghair publicly accessible nahi rakhna chahiye.

**2. Authorization**

Users ko sirf required permissions deni chahiye.

**3. Credentials Management**

Passwords aur API keys Jenkins Credentials Store mein rakhein.

**4. HTTPS**

Jenkins access ke liye HTTPS use karein.

**5. Plugin Updates**

Plugins ko regularly update karein.

**6. Access Control**

Admin access limited users ko dein.

**7. Agent Isolation**

Build agents ko isolated environments mein run karein.

**8. Secret Protection**

Logs mein passwords aur tokens print na karein.

**9. Network Security**

Jenkins port ko public internet par unnecessarily expose na karein.

**10. Backups**

Jenkins configuration aur important data ka regular backup rakhein.

---

## 21. Jenkins Backup and Restore

Jenkins ka important data generally `JENKINS_HOME` directory mein store hota hai.

Common location:

```bash
/var/lib/jenkins
```

### Backup

Jenkins ko safely stop karein:

```bash
sudo systemctl stop jenkins
```

Backup create karein:

```bash
sudo tar -czf jenkins-backup.tar.gz \
    -C /var/lib jenkins
```

Jenkins restart karein:

```bash
sudo systemctl start jenkins
```

### Restore

Restore se pehle Jenkins stop karein aur existing data ka backup rakhein.

```bash
sudo systemctl stop jenkins

sudo tar -xzf jenkins-backup.tar.gz -C /var/lib

sudo chown -R jenkins:jenkins /var/lib/jenkins

sudo systemctl start jenkins
```

Production mein backup ko remote storage par bhi store karna chahiye.

---

## 22. Jenkins Logs and Troubleshooting

Jenkins logs errors identify karne ke liye use hote hain.

### Service Status

```bash
sudo systemctl status jenkins
```

### Live Logs

```bash
sudo journalctl -u jenkins -f
```

### Recent Logs

```bash
sudo journalctl -u jenkins -n 100
```

### Common Problems

| Problem | Possible Solution |
|---|---|
| Jenkins start nahi ho raha | Java version aur logs check karein |
| Port 8080 busy hai | Port configuration check karein |
| Git checkout fail | Git credentials aur repository URL check karein |
| Docker permission denied | Agent Docker access check karein |
| Build fail | Console Output check karein |
| Plugin error | Plugin compatibility check karein |
| SSH connection fail | SSH key aur network configuration check karein |

### Console Output

Jenkins Dashboard:

```text
Job
  |
  v
Build History
  |
  v
Build Number
  |
  v
Console Output
```

Yahan pipeline ke complete execution logs available hote hain.

---

## 23. Jenkins vs GitHub Actions

Dono CI/CD automation tools hain lekin inka architecture aur management different hai.

| Feature | Jenkins | GitHub Actions |
|---|---|---|
| Type | Automation Server | CI/CD Platform |
| Hosting | Self-hosted ya managed | GitHub-hosted ya self-hosted runners |
| Configuration | Jenkinsfile | YAML |
| Plugins | Large Plugin Ecosystem | Actions Marketplace |
| Maintenance | Self-hosted mein required | GitHub-hosted runners mein kam |
| Customization | Highly customizable | Flexible workflows |
| Learning | Comparatively complex | Relatively easy |

### Jenkins Kab Use Karein?

- Complex enterprise pipelines.
- Custom build infrastructure.
- Advanced plugin integrations.
- Self-hosted CI/CD requirements.

### GitHub Actions Kab Use Karein?

- GitHub-based projects.
- Simple CI/CD workflows.
- Fast repository automation.
- GitHub ecosystem integration.

---

## 24. Jenkins CI/CD Real-World Example

Suppose humne aik Full-Stack application develop ki hai.

Technology Stack:

- Frontend: React
- Backend: Node.js + Hono
- Database: PostgreSQL
- Cache: Redis
- Containerization: Docker
- Server: Linux VPS
- CI/CD: Jenkins

### Complete Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Webhook
    |
    v
Checkout Code
    |
    v
Install Dependencies
    |
    v
Frontend Build
    |
    v
Backend Build
    |
    v
Automated Tests
    |
    v
Docker Image Build
    |
    v
Push to Docker Registry
    |
    v
SSH / Deployment Process
    |
    v
Production VPS
    |
    v
Docker Compose
    |
    v
Live Application
```

### Deployment Benefits

- Automated builds.
- Consistent deployment.
- Automated testing.
- Faster releases.
- Reduced manual errors.
- Easy rollback planning.

---

## 25. Jenkins Best Practices

1. Har project mein `Jenkinsfile` use karein.
2. Pipeline code Git repository mein maintain karein.
3. Credentials kabhi hardcode na karein.
4. Build agents ko isolated rakhein.
5. Unnecessary plugins install na karein.
6. Automated testing implement karein.
7. Pipeline stages clearly define karein.
8. Build artifacts archive karein.
9. Production deployment se pehle staging environment use karein.
10. Jenkins aur plugins regularly update karein.
11. Failed builds par notifications configure karein.
12. Jenkins configuration ka backup rakhein.
13. Deployment rollback strategy implement karein.
14. Least privilege access follow karein.
15. Pipeline logs aur build history monitor karein.

---

## 26. Practical Jenkins Projects

### Beginner Projects

**Project 1: Basic Jenkins Pipeline**

- Jenkins install karein.
- GitHub repository connect karein.
- Simple Jenkinsfile create karein.
- Build execute karein.

**Project 2: Node.js CI Pipeline**

- Node.js application create karein.
- Dependencies install karein.
- Tests execute karein.
- Build report generate karein.

### Intermediate Projects

**Project 3: Docker CI/CD**

- Jenkins ko Docker ke sath integrate karein.
- Docker image build karein.
- Docker Hub par push karein.
- Application deploy karein.

**Project 4: React + Node.js Deployment**

- Frontend aur backend build karein.
- Automated tests run karein.
- Docker images generate karein.
- Linux VPS par deploy karein.

### Advanced Projects

**Project 5: AWS Deployment Pipeline**

- Jenkins ko AWS ke sath integrate karein.
- ECR mein Docker image push karein.
- ECS ya EKS par deploy karein.

**Project 6: Kubernetes CI/CD**

- Jenkins Kubernetes integration configure karein.
- Dynamic build agents create karein.
- Application deploy karein.
- Deployment status monitor karein.

---

## 27. Jenkins Learning Roadmap

Jenkins seekhne ke liye yeh sequence follow karein:

```text
1. CI/CD Fundamentals
        |
        v
2. Jenkins Installation
        |
        v
3. Jenkins Architecture
        |
        v
4. Jenkins Jobs
        |
        v
5. Jenkins Pipelines
        |
        v
6. Jenkinsfile
        |
        v
7. GitHub Integration
        |
        v
8. Jenkins Plugins
        |
        v
9. Docker Integration
        |
        v
10. Automated Testing
        |
        v
11. AWS Integration
        |
        v
12. Kubernetes Integration
        |
        v
13. Production Deployment
```

---

## 28. Official Documentation & Resources

| Resource | Link |
|---|---|
| Jenkins Official Website | https://www.jenkins.io/ |
| Jenkins Documentation | https://www.jenkins.io/doc/ |
| Jenkins Installation | https://www.jenkins.io/doc/book/installing/ |
| Jenkins Pipeline | https://www.jenkins.io/doc/book/pipeline/ |
| Jenkinsfile | https://www.jenkins.io/doc/book/pipeline/jenkinsfile/ |
| Jenkins Plugins | https://plugins.jenkins.io/ |
| Jenkins Tutorials | https://www.jenkins.io/doc/tutorials/ |
| Jenkins GitHub | https://github.com/jenkinsci/jenkins |

---

## Conclusion

Jenkins aik powerful open-source automation server hai jo CI/CD pipelines build karne ke liye use hota hai.

Iski help se GitHub integration, automated testing, Docker image building, AWS deployment aur Kubernetes deployment automate ki ja sakti hai.

Aik Full-Stack Developer ke liye Jenkins seekhna useful hai kyun ke is se application development ke sath production deployment aur DevOps workflows ki understanding bhi improve hoti hai.