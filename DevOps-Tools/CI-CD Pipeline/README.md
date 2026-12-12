# CI/CD Pipeline – Complete Learning Guide

## Table of Contents

1. CI/CD Kya Hai?
2. CI/CD Ki Zaroorat Kyun Hai?
3. CI/CD Kaise Kaam Karta Hai?
4. Continuous Integration (CI)
5. Continuous Delivery (CD)
6. Continuous Deployment
7. CI vs CD vs Continuous Deployment
8. CI/CD Pipeline Architecture
9. CI/CD Pipeline Stages
10. Source Code Management
11. Build Automation
12. Automated Testing
13. Code Quality Checks
14. Artifact Management
15. Deployment Automation
16. GitHub Actions
17. GitHub Actions Workflow
18. GitHub Actions Events
19. Jobs aur Steps
20. GitHub Actions Secrets
21. GitHub Actions Runners
22. GitLab CI/CD
23. Jenkins
24. Docker Integration
25. Kubernetes Integration
26. Environment Management
27. Database Migrations
28. Rollback Strategy
29. Blue-Green Deployment
30. Canary Deployment
31. Monitoring aur Notifications
32. CI/CD Security
33. CI/CD Best Practices
34. Practical Projects
35. Learning Roadmap
36. Useful Resources

---

# 1. CI/CD Kya Hai?

CI/CD aik software development practice hai jo application ke code ko automatically build, test aur deploy karne ke process ko automate karti hai.

CI/CD ke do main concepts hain:

- CI: Continuous Integration
- CD: Continuous Delivery ya Continuous Deployment

Iska main purpose software development aur deployment ko fast, reliable aur automated banana hai.

### Example

Suppose humne aik Node.js application develop ki hai.

Jab bhi developer GitHub par code push karta hai to automatically:

1. Latest code download hota hai.
2. Dependencies install hoti hain.
3. Application build hoti hai.
4. Tests execute hote hain.
5. Code quality check hoti hai.
6. Docker image build hoti hai.
7. Application server par deploy hoti hai.

Ye tamam steps aik CI/CD Pipeline ke through automate kiye ja sakte hain.

---

# 2. CI/CD Ki Zaroorat Kyun Hai?

Traditional development mein developer manually application build, test aur deploy karta hai.

Is process mein mistakes aur delays hone ke chances zyada hote hain.

CI/CD in problems ko solve karta hai.

### Important Benefits

**1. Automation**

Build, testing aur deployment automatically perform hote hain.

**2. Faster Development**

Developers ko repetitive deployment tasks manually perform nahi karne parte.

**3. Early Bug Detection**

Code mein errors jaldi identify ho jate hain.

**4. Better Code Quality**

Automated testing aur code analysis se code quality improve hoti hai.

**5. Reliable Deployment**

Same deployment process har dafa follow hota hai.

**6. Team Collaboration**

Multiple developers aik hi project par efficiently kaam kar sakte hain.

**7. Faster Releases**

New features aur bug fixes users tak jaldi deliver kiye ja sakte hain.

---

# 3. CI/CD Kaise Kaam Karta Hai?

CI/CD pipeline ka general workflow:

```text
Developer Writes Code
        |
        v
   Git Commit
        |
        v
   Git Push
        |
        v
 CI/CD Pipeline Starts
        |
        v
 Install Dependencies
        |
        v
    Build Project
        |
        v
   Run Automated Tests
        |
        v
   Code Quality Check
        |
        v
   Build Docker Image
        |
        v
   Push Image to Registry
        |
        v
   Deploy Application
        |
        v
   Production Environment
```

Agar kisi important stage mein failure hota hai to pipeline normally stop ho jati hai aur developer ko failure ki notification mil sakti hai.

---

# 4. Continuous Integration (CI)

Continuous Integration aik development practice hai jisme developers apna code frequently shared repository mein merge karte hain.

Har code change par automated checks execute kiye jate hain.

### CI Workflow

```text
Developer
    |
    v
Git Commit
    |
    v
GitHub Repository
    |
    v
CI Pipeline
    |
    v
Install Dependencies
    |
    v
Run Tests
    |
    v
Build Application
    |
    v
Validation Successful
```

### Example

Node.js application mein:

```bash
npm install
npm run lint
npm test
npm run build
```

Ye commands CI pipeline automatically execute kar sakti hai.

### CI ke Benefits

- Bugs early detect hote hain.
- Code integration easy hoti hai.
- Merge conflicts jaldi identify hote hain.
- Application build verify hoti hai.
- Development process reliable hota hai.

---

# 5. Continuous Delivery (CD)

Continuous Delivery aik practice hai jisme application ka code automatically build, test aur deployment ke liye ready kiya jata hai.

Lekin production deployment se pehle manual approval required ho sakti hai.

### Workflow

```text
Code Push
    |
    v
Automated Build
    |
    v
Automated Testing
    |
    v
Staging Deployment
    |
    v
Manual Approval
    |
    v
Production Deployment
```

### Example

Developer GitHub par code push karta hai.

Pipeline:

1. Code test karti hai.
2. Docker image build karti hai.
3. Staging server par deploy karti hai.
4. Production deployment ke liye approval ka wait karti hai.

Approval milne ke baad application production mein deploy hoti hai.

---

# 6. Continuous Deployment

Continuous Deployment mein successful code changes automatically production environment mein deploy ho jati hain.

Is process mein normally manual production approval required nahi hoti.

### Workflow

```text
Code Push
    |
    v
Automated Build
    |
    v
Automated Tests
    |
    v
Security Checks
    |
    v
Production Deployment
    |
    v
Application Live
```

### Example

Developer main branch mein code merge karta hai.

Agar tamam automated checks successful hain to pipeline automatically latest version production server par deploy kar deti hai.

Is approach ke liye strong automated testing, monitoring aur rollback strategy important hoti hai.

---

# 7. CI vs CD vs Continuous Deployment

| Feature | Continuous Integration | Continuous Delivery | Continuous Deployment |
|---|---|---|---|
| Code Integration | Automated | Automated | Automated |
| Build | Automated | Automated | Automated |
| Testing | Automated | Automated | Automated |
| Staging Deployment | Optional | Commonly automated | Commonly automated |
| Production Deployment | Separate process | Manual approval possible | Automated |
| Manual Approval | Not required for CI | Often required | Normally not required |

---

# 8. CI/CD Pipeline Architecture

```text
              Developer
                  |
                  v
             Git Repository
                  |
                  v
              CI Pipeline
                  |
       -----------------------
       |          |          |
       v          v          v
     Build      Testing    Security
       |          |          |
       -----------------------
                  |
                  v
             Docker Build
                  |
                  v
            Image Registry
                  |
                  v
             CD Pipeline
                  |
           --------------
           |            |
           v            v
         Staging     Production
```

### Main Components

- Git Repository
- CI/CD Platform
- Build Server
- Test Environment
- Artifact Repository
- Container Registry
- Deployment Server
- Monitoring System

---

# 9. CI/CD Pipeline Stages

Aik standard pipeline mein multiple stages hoti hain.

### Stage 1: Source

Git repository se source code retrieve hota hai.

### Stage 2: Install

Application ki dependencies install hoti hain.

Example:

```bash
npm ci
```

### Stage 3: Build

Application production ke liye build hoti hai.

```bash
npm run build
```

### Stage 4: Test

Automated tests execute hote hain.

```bash
npm test
```

### Stage 5: Code Quality

Linting aur static analysis execute hoti hai.

```bash
npm run lint
```

### Stage 6: Security Scanning

Dependencies aur application mein vulnerabilities check hoti hain.

### Stage 7: Package

Application ka deployable artifact ya Docker image create hota hai.

### Stage 8: Deploy

Application staging ya production server par deploy hoti hai.

### Stage 9: Monitor

Deployment ke baad application ki health aur performance monitor hoti hai.

---

# 10. Source Code Management

Source Code Management ka purpose application code ko version control ke through manage karna hai.

Popular tools:

- Git
- GitHub
- GitLab
- Bitbucket

### Common Git Commands

Repository clone:

```bash
git clone https://github.com/username/project.git
```

New branch:

```bash
git checkout -b feature/login
```

Changes stage:

```bash
git add .
```

Commit:

```bash
git commit -m "Add login feature"
```

Push:

```bash
git push origin feature/login
```

Main branch update:

```bash
git pull origin main
```

CI/CD pipeline Git repository ke events ko monitor karke automatically start ho sakti hai.

---

# 11. Build Automation

Build Automation ka matlab application ko manually build karne ke bajaye automated tools ke through build karna hai.

### Node.js

```bash
npm ci
npm run build
```

### React

```bash
npm ci
npm run build
```

### Java Spring Boot

```bash
./mvnw clean package
```

### Docker

```bash
docker build -t my-app .
```

Build process ka output deployable artifact ho sakta hai, jaise:

- Java JAR
- React production build
- Node.js application bundle
- Docker Image

---

# 12. Automated Testing

Automated Testing application ke different features ko automatically verify karti hai.

### Unit Testing

Individual functions aur components test hote hain.

Popular tools:

- Jest
- Vitest
- JUnit

Example:

```javascript
function add(a, b) {
  return a + b;
}

test("adds two numbers", () => {
  expect(add(2, 3)).toBe(5);
});
```

### Integration Testing

Different modules ya services ke darmiyan communication test hoti hai.

Example:

- API + Database
- Backend + Redis
- Authentication + Database

### End-to-End Testing

Complete application workflow test hota hai.

Popular tools:

- Playwright
- Cypress
- Selenium

Example:

```text
User Opens Website
       |
       v
Enters Login Details
       |
       v
Clicks Login
       |
       v
Dashboard Opens
       |
       v
Test Successful
```

---

# 13. Code Quality Checks

CI/CD pipeline mein code quality automatically check ki ja sakti hai.

Popular tools:

- ESLint
- Prettier
- SonarQube
- SonarCloud

### ESLint Example

```bash
npm run lint
```

### Prettier Example

```bash
npx prettier --check .
```

### SonarQube

SonarQube source code ka static analysis karta hai.

Ye identify karne mein help karta hai:

- Bugs
- Code smells
- Security hotspots
- Maintainability issues

---

# 14. Artifact Management

Build process ke baad jo deployable files generate hoti hain unhein artifacts kaha jata hai.

Examples:

- JAR files
- ZIP files
- JavaScript bundles
- Docker Images

Artifacts ko store aur distribute karne ke liye repositories use hoti hain.

Popular tools:

- GitHub Packages
- GitHub Container Registry
- Docker Hub
- Amazon ECR
- JFrog Artifactory
- Sonatype Nexus

Artifact versioning se previous builds ko identify aur deploy karna easy hota hai.

---

# 15. Deployment Automation

Deployment Automation application ko server ya cloud environment par automatically deploy karti hai.

Popular deployment targets:

- Linux VPS
- AWS EC2
- AWS ECS
- Kubernetes
- Azure
- Google Cloud

### SSH Deployment Example

```bash
ssh user@server-ip
```

Server par application update:

```bash
cd /var/www/my-app

git pull origin main

npm ci

npm run build

pm2 restart my-app
```

Production pipeline mein deployment scripts ko secure credentials ke sath execute karna chahiye.

---

# 16. GitHub Actions

GitHub Actions GitHub ka built-in automation platform hai.

Iske through developers CI/CD workflows create kar sakte hain.

Official documentation:

https://docs.github.com/en/actions

### GitHub Actions Features

- Automated builds
- Automated testing
- Docker image builds
- Deployment automation
- Scheduled workflows
- Pull request validation
- Release automation

GitHub Actions workflows YAML files mein define hote hain.

---

# 17. GitHub Actions Workflow

Workflow files repository ke andar is directory mein hoti hain:

```text
.github/
    |
    v
 workflows/
    |
    v
 ci.yml
```

### Example: Node.js CI Pipeline

File:

`.github/workflows/ci.yml`

```yaml
name: Node.js CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  test:

    runs-on: ubuntu-latest

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm

      - name: Install Dependencies
        run: npm ci

      - name: Run Lint
        run: npm run lint --if-present

      - name: Run Tests
        run: npm test --if-present

      - name: Build Application
        run: npm run build
```

### Explanation

**name**

Workflow ka naam define karta hai.

**on**

Define karta hai ke workflow kab execute hoga.

**push**

Jab code push hota hai.

**pull_request**

Jab pull request create ya update hoti hai.

**jobs**

Workflow ke andar jobs define karta hai.

**runs-on**

Runner ka environment specify karta hai.

**steps**

Job ke individual tasks define karta hai.

**uses**

Reusable GitHub Action execute karta hai.

**run**

Terminal command execute karta hai.

---

# 18. GitHub Actions Events

GitHub Actions different events par trigger ho sakta hai.

### Push Event

```yaml
on:
  push:
    branches:
      - main
```

### Pull Request Event

```yaml
on:
  pull_request:
    branches:
      - main
```

### Scheduled Event

```yaml
on:
  schedule:
    - cron: "0 0 * * *"
```

Ye workflow daily UTC midnight par run hoga.

### Manual Trigger

```yaml
on:
  workflow_dispatch:
```

Manual trigger GitHub Actions interface se workflow run karne ki facility deta hai.

---

# 19. Jobs aur Steps

GitHub Actions mein workflow multiple jobs par consist kar sakta hai.

Har job ke andar multiple steps hoti hain.

### Example

```yaml
name: Full Pipeline

on:
  push:
    branches:
      - main

jobs:

  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - run: npm ci

      - run: npm test

  build:
    needs: test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - run: npm ci

      - run: npm run build
```

### needs

`needs` aik job ko doosre job ke successful completion ke baad execute karwata hai.

Is example mein build job tab execute hogi jab test job successful hogi.

---

# 20. GitHub Actions Secrets

Secrets sensitive information store karne ke liye use hote hain.

Examples:

- Database passwords
- API keys
- SSH private keys
- Cloud credentials
- Docker registry tokens

GitHub repository settings mein:

Settings → Secrets and variables → Actions

Secret create kar sakte hain.

### Secret Use Karna

```yaml
steps:
  - name: Deploy
    run: echo "Deploying application"
    env:
      API_KEY: ${{ secrets.API_KEY }}
```

Secret ki actual value logs mein print nahi karni chahiye.

Production deployments ke liye GitHub Environments aur restricted deployment permissions use karna bhi useful hai.

---

# 21. GitHub Actions Runners

Runner aik machine ya execution environment hota hai jahan workflow jobs run hoti hain.

### GitHub-Hosted Runners

GitHub automatically managed machines provide karta hai.

Example:

```yaml
runs-on: ubuntu-latest
```

Other options:

```yaml
runs-on: windows-latest
```

```yaml
runs-on: macos-latest
```

### Self-Hosted Runners

Organizations apni machines ya servers ko GitHub Actions runners ke taur par configure kar sakti hain.

Benefits:

- Custom environment
- Private network access
- Specialized hardware
- Internal deployment access

Self-hosted runners ko security ke sath configure karna important hai, khas taur par untrusted pull requests ke liye.

---

# 22. GitLab CI/CD

GitLab CI/CD GitLab ka built-in automation system hai.

Ismein pipeline configuration `.gitlab-ci.yml` file mein define hoti hai.

Official documentation:

https://docs.gitlab.com/ci/

### Example

```yaml
stages:
  - install
  - test
  - build

install:
  stage: install
  script:
    - npm ci

test:
  stage: test
  script:
    - npm test

build:
  stage: build
  script:
    - npm run build
```

### Important Concepts

**Stages**

Pipeline ke different phases define karti hain.

**Jobs**

Har stage ke andar tasks define hote hain.

**Runners**

Jobs execute karte hain.

**Artifacts**

Generated files ko next jobs ya users ke liye preserve kar sakte hain.

**Variables**

Configuration aur sensitive values provide karti hain.

---

# 23. Jenkins

Jenkins aik open-source automation server hai jo CI/CD pipelines build karne ke liye use hota hai.

Official website:

https://www.jenkins.io/

### Jenkins Features

- Automated builds
- Automated testing
- Deployment automation
- Plugin ecosystem
- Pipeline as Code
- Distributed build execution

### Jenkins Pipeline

Jenkins pipeline normally `Jenkinsfile` mein define hoti hai.

Example:

```groovy
pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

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

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

    }

}
```

### Jenkins Architecture

```text
       Jenkins Controller
               |
       ------------------
       |                |
       v                v
    Agent 1          Agent 2
       |                |
       v                v
    Build Job        Test Job
```

Controller pipeline aur agents ko manage karta hai, jabke agents jobs execute karte hain.

---

# 24. Docker Integration

Docker ko CI/CD pipeline ke sath integrate karke application ki container images automatically build aur publish ki ja sakti hain.

### Workflow

```text
GitHub Push
     |
     v
CI Pipeline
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
     |
     v
Production Server
```

### GitHub Actions Docker Example

File:

`.github/workflows/docker.yml`

```yaml
name: Docker CI/CD

on:
  push:
    branches:
      - main

jobs:

  docker:

    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push Docker Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

Is example mein:

1. GitHub repository ka code checkout hota hai.
2. GitHub Container Registry mein login hota hai.
3. Docker image build hoti hai.
4. Image registry mein push hoti hai.

Production mein immutable tags, jaise Git commit SHA, use karna behtar hai.

---

# 25. Kubernetes Integration

Kubernetes containerized applications ko cluster par deploy aur manage karta hai.

CI/CD pipeline Kubernetes ke sath integrate ho sakti hai.

### Workflow

```text
Developer Push
      |
      v
 CI/CD Pipeline
      |
      v
  Run Tests
      |
      v
 Docker Build
      |
      v
 Push Image
      |
      v
 Kubernetes Deployment
      |
      v
 Application Running
```

### Kubernetes Deployment Command

```bash
kubectl set image deployment/backend \
  backend=ghcr.io/username/backend:v1
```

Deployment status:

```bash
kubectl rollout status deployment/backend
```

Rollback:

```bash
kubectl rollout undo deployment/backend
```

Production mein Kubernetes credentials aur deployment permissions securely manage karni chahiye.

---

# 26. Environment Management

CI/CD mein different environments maintain kiye jate hain.

### Development

Developers apne features aur changes test karte hain.

### Testing

Automated aur manual testing perform hoti hai.

### Staging

Production jaisa environment hota hai jahan final verification hoti hai.

### Production

Actual users application use karte hain.

### Architecture

```text
Developer
    |
    v
Development
    |
    v
Testing
    |
    v
Staging
    |
    v
Production
```

Har environment ke database, credentials aur configuration separate rakhna behtar hai.

---

# 27. Database Migrations

Database migrations database schema ko version control ke through update karne ke liye use hoti hain.

Popular tools:

- Prisma Migrate
- Sequelize Migrations
- TypeORM Migrations
- Flyway
- Liquibase

### Prisma Example

```bash
npx prisma migrate deploy
```

CI/CD pipeline mein deployment ke waqt migrations execute ki ja sakti hain.

Important practices:

- Database backup maintain karein.
- Migration production mein test karein.
- Destructive changes carefully deploy karein.
- Backward-compatible schema changes prefer karein.

---

# 28. Rollback Strategy

Rollback ka matlab application ko previous stable version par wapas le jana hai.

Suppose new deployment ke baad application mein issue aa jata hai.

Rollback ke through previous version restore kiya ja sakta hai.

### Docker Rollback Example

```bash
docker pull username/my-app:v1
```

Previous image ke sath container deploy karein.

### Kubernetes Rollback

```bash
kubectl rollout undo deployment/backend
```

### Rollback Benefits

- Production downtime reduce hota hai.
- Failed releases recover karna easy hota hai.
- Application stability improve hoti hai.

Database migrations ke liye separate recovery strategy bhi required ho sakti hai.

---

# 29. Blue-Green Deployment

Blue-Green Deployment aik deployment strategy hai jisme production ke do environments maintain kiye jate hain.

- Blue: Current production version
- Green: New application version

### Workflow

```text
              Load Balancer
                    |
              -------------
              |           |
              v           v
            Blue        Green
           Version 1   Version 2
              |
              v
        Current Traffic
```

New version Green environment mein deploy aur test hoti hai.

Successful verification ke baad traffic Green environment par switch kar diya jata hai.

### Benefits

- Fast rollback
- Reduced deployment downtime
- Safer releases

---

# 30. Canary Deployment

Canary Deployment mein new application version ko pehle limited users ke liye release kiya jata hai.

Agar application properly work karti hai to gradually traffic increase kar diya jata hai.

### Example

```text
Initial Traffic:

Version 1 = 100%
Version 2 = 0%

Canary Release:

Version 1 = 90%
Version 2 = 10%

After Validation:

Version 1 = 50%
Version 2 = 50%

Final Release:

Version 1 = 0%
Version 2 = 100%
```

### Benefits

- Production risk reduce hota hai.
- Real user traffic par testing hoti hai.
- Issues early identify hote hain.
- Gradual deployment possible hoti hai.

---

# 31. Monitoring aur Notifications

Deployment ke baad application ki health monitor karna important hai.

Popular monitoring tools:

- Prometheus
- Grafana
- Sentry
- Datadog
- New Relic

### Notifications

Pipeline success ya failure par notifications send ki ja sakti hain.

Popular notification channels:

- Slack
- Microsoft Teams
- Email
- Discord

### Important Metrics

- Deployment Success Rate
- Deployment Frequency
- Build Duration
- Test Failure Rate
- Application Error Rate
- Recovery Time
- Application Availability

---

# 32. CI/CD Security

CI/CD pipeline ko secure rakhna bohat important hai.

### Important Security Practices

**1. Secrets Management**

API keys aur passwords securely store karein.

**2. Least Privilege**

Pipeline ko sirf required permissions dein.

**3. Dependency Scanning**

Third-party packages mein vulnerabilities check karein.

**4. Container Image Scanning**

Docker images scan karein.

**5. Branch Protection**

Main branch par direct unauthorized changes prevent karein.

**6. Code Review**

Production code merge hone se pehle review karein.

**7. Secure Deployment Credentials**

SSH keys aur cloud credentials securely manage karein.

**8. Action Pinning**

Critical GitHub Actions ko reviewed commit SHA par pin karna supply-chain security improve kar sakta hai.

**9. Audit Logs**

Deployment aur access activities track karein.

**10. Protected Environments**

Production deployment ke liye approval aur restricted access configure karein.

---

# 33. CI/CD Best Practices

1. Har code change par automated tests run karein.
2. Main branch ko protected rakhein.
3. Build aur test stages separate rakhein.
4. Dependencies lock files ke through manage karein.
5. Production secrets repository mein commit na karein.
6. Docker images ko version aur tag karein.
7. Build artifacts preserve karein.
8. Staging environment maintain karein.
9. Production deployment se pehle validation karein.
10. Rollback strategy ready rakhein.
11. Pipeline failures par notifications configure karein.
12. Deployment logs maintain karein.
13. Automated security scanning use karein.
14. Pipeline execution time optimize karein.
15. Database migrations carefully execute karein.

---

# 34. Practical Projects

### Project 1: Node.js CI Pipeline

Implement karein:

- GitHub repository
- GitHub Actions
- npm install
- ESLint
- Jest tests
- Production build

### Project 2: React CI Pipeline

Implement karein:

- React application
- GitHub Actions
- Dependency installation
- TypeScript checks
- Unit tests
- Production build

### Project 3: Docker CI/CD

Implement karein:

- Node.js backend
- Dockerfile
- GitHub Actions
- Docker image build
- GitHub Container Registry
- Image publishing

### Project 4: VPS Automated Deployment

Implement karein:

- Linux VPS
- Docker
- GitHub Actions
- SSH deployment
- Docker Compose
- Nginx
- SSL
- Automatic rollback strategy

### Project 5: Full-Stack Production Pipeline

Architecture:

```text
          GitHub Repository
                  |
                  v
             CI Pipeline
                  |
          -----------------
          |       |       |
          v       v       v
        Build   Testing  Security
          |
          v
       Docker Build
          |
          v
    Container Registry
          |
          v
       CD Pipeline
          |
          v
       Linux VPS
          |
          v
    Docker Compose
          |
    ----------------
    |      |       |
    v      v       v
 Frontend Backend Database
                  |
                  v
             Monitoring
```

---

# 35. Learning Roadmap

### Beginner

1. Git aur GitHub
2. CI/CD Introduction
3. Continuous Integration
4. Continuous Delivery
5. GitHub Actions Basics
6. YAML Configuration
7. Automated Testing

### Intermediate

8. Build Automation
9. Artifact Management
10. GitLab CI/CD
11. Jenkins
12. Docker Integration
13. Environment Management
14. Deployment Automation

### Advanced

15. Kubernetes CI/CD
16. Infrastructure as Code
17. Blue-Green Deployment
18. Canary Deployment
19. Rollback Strategies
20. Security Scanning
21. Monitoring
22. Production CI/CD Architecture

---

# 36. Useful Resources

### Official Documentation

- GitHub Actions: https://docs.github.com/en/actions
- GitLab CI/CD: https://docs.gitlab.com/ci/
- Jenkins: https://www.jenkins.io/doc/
- Docker: https://docs.docker.com/
- Kubernetes: https://kubernetes.io/docs/
- Git: https://git-scm.com/doc
- SonarQube: https://docs.sonarsource.com/

---

# Conclusion

CI/CD modern software development ka important part hai. Iski madad se developers code integration, testing, building aur deployment automate kar sakte hain.

Full-Stack Developer ke liye GitHub Actions, Docker, Automated Testing, Linux VPS Deployment aur CI/CD pipeline architecture par strong command hona bohat useful hai.

### Recommended Learning Sequence

Git → GitHub → GitHub Actions → Automated Testing → Docker → Docker Registry → Linux VPS → Automated Deployment → Kubernetes → Monitoring.