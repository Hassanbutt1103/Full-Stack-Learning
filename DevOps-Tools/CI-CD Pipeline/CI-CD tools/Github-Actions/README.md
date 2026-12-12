# GitHub Actions – Complete Learning Guide

## 1. GitHub Actions Kya Hai?

GitHub Actions aik CI/CD (Continuous Integration / Continuous Deployment) automation platform hai jo GitHub provide karta hai.

Iski help se hum apne software development ke different tasks automatically execute karwa sakte hain.

Jab developer GitHub repository mein code push karta hai, Pull Request create karta hai ya koi doosra event perform karta hai, to GitHub Actions automatically defined workflow execute kar sakta hai.

GitHub Actions ke zariye hum:

- Application build kar sakte hain.
- Automated tests run kar sakte hain.
- Code quality check kar sakte hain.
- Docker images build kar sakte hain.
- Docker images registry mein push kar sakte hain.
- Application ko Linux VPS par deploy kar sakte hain.
- AWS, Azure aur Google Cloud par deployment automate kar sakte hain.
- Scheduled tasks execute kar sakte hain.
- Repository ke issues aur pull requests automate kar sakte hain.

### Simple Example

Suppose humne React aur Node.js ki application develop ki hai.

Jab bhi developer `main` branch mein code push karega:

1. GitHub Actions trigger hoga.
2. Repository ka latest code download hoga.
3. Node.js setup hoga.
4. Dependencies install hongi.
5. Application build hogi.
6. Automated tests execute honge.
7. Agar tamam steps successful hon to application deploy hogi.

Is poore process ko automate karne ke liye GitHub Actions use hota hai.

---

## 2. GitHub Actions Kyun Use Karte Hain?

GitHub Actions software development aur deployment process ko automate karne ke liye use hota hai.

### Main Benefits

**1. Automation**

Repeated development tasks automatically execute kar sakte hain.

**2. Continuous Integration**

Developers ke code changes automatically build aur test ho sakte hain.

**3. Continuous Deployment**

Successful workflow ke baad application automatically production environment mein deploy ho sakti hai.

**4. GitHub Integration**

GitHub repositories ke sath directly integrated hota hai.

**5. YAML Configuration**

Workflows simple YAML files mein define kiye jate hain.

**6. Multiple Operating Systems**

Linux, Windows aur macOS environments par workflows execute kar sakte hain.

**7. Parallel Execution**

Multiple jobs simultaneously execute kiye ja sakte hain.

**8. Marketplace**

Thousands of reusable actions available hain.

**9. Cloud Deployment**

AWS, Azure, Google Cloud aur doosre platforms par applications deploy kar sakte hain.

**10. Scheduled Automation**

Cron expressions ke zariye scheduled tasks execute kar sakte hain.

---

## 3. GitHub Actions Architecture

GitHub Actions multiple components par kaam karta hai.

### Main Components

#### 1. Workflow

Workflow aik automated process hota hai jo YAML file mein define hota hai.

Example:

```text
.github/workflows/ci.yml
```

Aik repository mein multiple workflows ho sakte hain.

Example:

- CI Workflow
- Deployment Workflow
- Testing Workflow
- Security Workflow
- Docker Workflow

#### 2. Event

Event woh action hota hai jo workflow ko trigger karta hai.

Examples:

- Code push.
- Pull Request create.
- Branch merge.
- Release publish.
- Issue create.
- Scheduled time.

#### 3. Job

Job workflow ka aik major unit hota hai.

Aik workflow mein multiple jobs ho sakte hain.

Example:

```text
Workflow
   |
   |---- Build Job
   |
   |---- Test Job
   |
   |---- Security Job
   |
   |---- Deploy Job
```

Jobs default tor par parallel execute ho sakte hain, lekin `needs` ke zariye dependencies define ki ja sakti hain.

#### 4. Step

Step job ke andar execute hone wala individual task hota hai.

Example:

```text
Job
 |
 |---- Checkout Code
 |
 |---- Setup Node.js
 |
 |---- Install Dependencies
 |
 |---- Run Tests
 |
 |---- Build Application
```

#### 5. Action

Action aik reusable unit hota hai jo kisi specific task ko perform karta hai.

Example:

- Repository checkout karna.
- Node.js setup karna.
- Docker image build karna.
- AWS credentials configure karna.

#### 6. Runner

Runner woh machine ya environment hota hai jahan workflow execute hota hai.

Common runners:

- Ubuntu Linux
- Windows
- macOS

GitHub-hosted runners ke ilawa self-hosted runners bhi use kiye ja sakte hain.

---

## 4. GitHub Actions Project Structure

GitHub Actions ki workflow files repository ke andar `.github/workflows/` directory mein store hoti hain.

Example:

```text
my-project/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── cd.yml
│       ├── docker.yml
│       └── security.yml
│
├── src/
├── public/
├── tests/
│
├── package.json
├── package-lock.json
├── Dockerfile
├── README.md
└── .gitignore
```

### Important Directory

```text
.github/workflows/
```

Is directory mein jitni bhi valid workflow YAML files hongi, GitHub unhein workflow definitions ke tor par recognize karega.

File extensions:

```text
.yml
.yaml
```

---

## 5. First GitHub Actions Workflow

Ab aik simple workflow create karte hain.

Project mein yeh directory banayein:

```bash
mkdir -p .github/workflows
```

Workflow file create karein:

```bash
touch .github/workflows/hello.yml
```

### hello.yml

```yaml
name: Hello GitHub Actions

on:
  push:
    branches:
      - main

jobs:
  hello:
    runs-on: ubuntu-latest

    steps:
      - name: Print Message
        run: echo "Hello from GitHub Actions!"

      - name: Check Node Version
        run: node --version

      - name: Check NPM Version
        run: npm --version
```

### Explanation

**name**

Workflow ka naam define karta hai.

```yaml
name: Hello GitHub Actions
```

**on**

Define karta hai ke workflow kis event par execute hoga.

```yaml
on:
  push:
```

**branches**

Workflow ko specific branch tak restrict karta hai.

```yaml
branches:
  - main
```

**jobs**

Workflow ke andar jobs define karta hai.

**runs-on**

Runner ka operating system define karta hai.

```yaml
runs-on: ubuntu-latest
```

**steps**

Job ke andar execute hone wale steps define karta hai.

**run**

Terminal command execute karta hai.

```yaml
run: echo "Hello World"
```

Ab file commit aur push karein:

```bash
git add .

git commit -m "Add GitHub Actions workflow"

git push origin main
```

GitHub repository ke Actions tab mein workflow ka execution dekh sakte hain.

---

## 6. GitHub Actions Events

Events define karte hain ke workflow kab execute hona chahiye.

### 1. Push Event

Jab repository mein code push hota hai.

```yaml
on:
  push:
```

Specific branch:

```yaml
on:
  push:
    branches:
      - main
      - develop
```

Specific file changes:

```yaml
on:
  push:
    paths:
      - "src/**"
      - "package.json"
```

Is example mein workflow tab trigger hoga jab `src/` ke andar ya `package.json` mein changes honge.

### 2. Pull Request Event

Jab Pull Request create ya update hoti hai.

```yaml
on:
  pull_request:
    branches:
      - main
```

Use cases:

- Automated testing.
- Code validation.
- Build verification.
- Pull Request quality checks.

### 3. Workflow Dispatch

Manually workflow execute karne ke liye use hota hai.

```yaml
on:
  workflow_dispatch:
```

Iske baad repository ke Actions tab se workflow manually run kiya ja sakta hai.

### 4. Schedule Event

Scheduled tasks execute karne ke liye use hota hai.

```yaml
on:
  schedule:
    - cron: "0 2 * * *"
```

Yeh example daily 02:00 UTC par workflow schedule karta hai.

Note: Scheduled workflows UTC time use karte hain aur scheduling mein delay ho sakta hai.

### 5. Release Event

Jab repository mein new release publish hoti hai.

```yaml
on:
  release:
    types:
      - published
```

Use cases:

- Production build.
- Release assets generate karna.
- Docker image publish karna.

### 6. Issues Event

Jab repository mein issue create ya update hota hai.

```yaml
on:
  issues:
    types:
      - opened
      - closed
```

### Multiple Events

Aik workflow multiple events par trigger ho sakta hai.

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

---

## 7. Jobs in GitHub Actions

Job workflow ka independent execution unit hota hai.

Aik workflow mein multiple jobs define kiye ja sakte hain.

Example:

```yaml
name: Multiple Jobs

on:
  push:

jobs:

  build:
    runs-on: ubuntu-latest

    steps:
      - name: Build Application
        run: echo "Building Application"

  test:
    runs-on: ubuntu-latest

    steps:
      - name: Run Tests
        run: echo "Running Tests"

  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy Application
        run: echo "Deploying Application"
```

By default, independent jobs parallel execute ho sakte hain.

### Job Dependencies

Agar hum chahte hain ke `deploy` job sirf `build` aur `test` complete hone ke baad execute ho to `needs` use karte hain.

```yaml
jobs:

  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Build Completed"

  test:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Tests Completed"

  deploy:
    needs:
      - build
      - test

    runs-on: ubuntu-latest

    steps:
      - run: echo "Deploying Application"
```

### Job Dependencies Diagram

```text
       Workflow
           |
      -------------
      |           |
    Build       Test
      |           |
      -------------
           |
         Deploy
```

---

## 8. Steps in GitHub Actions

Steps job ke andar execute hone wale individual operations hain.

Do common types:

### 1. Run Step

Shell commands execute karta hai.

```yaml
steps:
  - name: Check Node Version
    run: node --version
```

Multiple commands:

```yaml
steps:
  - name: Install Dependencies
    run: |
      npm install
      npm run build
      npm test
```

### 2. Uses Step

Reusable action execute karta hai.

```yaml
steps:
  - name: Checkout Repository
    uses: actions/checkout@v4
```

`uses` ke through hum marketplace actions aur reusable actions use kar sakte hain.

---

## 9. GitHub Actions Runners

Runner woh environment hota hai jahan workflow execute hota hai.

### GitHub-Hosted Runners

GitHub apni taraf se managed machines provide karta hai.

Examples:

```yaml
runs-on: ubuntu-latest
```

```yaml
runs-on: windows-latest
```

```yaml
runs-on: macos-latest
```

### Self-Hosted Runners

Self-hosted runner apni machine, VPS ya cloud server par configure kiya ja sakta hai.

Example:

```yaml
runs-on: self-hosted
```

Specific labels:

```yaml
runs-on:
  - self-hosted
  - linux
  - x64
```

### GitHub-Hosted vs Self-Hosted

| Feature | GitHub-Hosted | Self-Hosted |
|---|---|---|
| Infrastructure | GitHub manage karta hai | Hum manage karte hain |
| Setup | Easy | Manual setup |
| Maintenance | GitHub manage karta hai | Hum manage karte hain |
| Customization | Available images tak limited | Zyada control |
| Resources | Plan aur runner type par depend | Machine par depend |
| Security | Managed isolation | Apni security responsibility |

Self-hosted runners mein untrusted Pull Requests execute karne se security risks ho sakte hain. Runner isolation aur access control zaroor configure karein.

---

## 10. GitHub Actions with Node.js

Ab aik practical React ya Node.js project ke liye CI pipeline banate hain.

### Project Structure

```text
node-app/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── src/
├── tests/
├── package.json
├── package-lock.json
└── README.md
```

### ci.yml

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
  build:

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

      - name: Run Tests
        run: npm test

      - name: Build Application
        run: npm run build
```

### Workflow Explanation

**Checkout Code**

Repository ka code runner mein download karta hai.

**Setup Node.js**

Required Node.js version setup karta hai.

**Cache npm**

NPM dependencies ka cache use karke future workflow executions fast karne mein help karta hai.

**npm ci**

Lockfile ke mutabiq clean aur consistent dependencies install karta hai.

**npm test**

Automated tests execute karta hai.

**npm run build**

Production build generate karta hai.

Note: Project ke `package.json` mein `test` aur `build` scripts defined honi chahiye.

---

## 11. GitHub Actions with React / Next.js

Frontend applications ke liye bhi CI workflow create kiya ja sakta hai.

### Workflow Example

```yaml
name: Frontend CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:

  frontend:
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
        run: npm run lint

      - name: Build Frontend
        run: npm run build
```

Is workflow mein:

1. Code checkout hoga.
2. Node.js setup hoga.
3. Dependencies install hongi.
4. ESLint run hoga.
5. Production build generate hogi.

Next.js projects mein build ke liye required environment variables bhi configure karne par sakte hain.

---

## 12. GitHub Actions with Python

GitHub Actions Python applications ko bhi automate kar sakta hai.

### Python Workflow

```yaml
name: Python CI

on:
  push:
    branches:
      - main

jobs:

  test:
    runs-on: ubuntu-latest

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Tests
        run: pytest
```

Is example mein:

- Python setup hota hai.
- Dependencies install hoti hain.
- Pytest ke through automated tests execute hote hain.

---

## 13. GitHub Actions Secrets

Secrets sensitive information securely manage karne ke liye use hote hain.

Examples:

- API Keys.
- Database Passwords.
- AWS Credentials.
- Docker Hub Password.
- SSH Private Keys.
- Deployment Tokens.

Secrets ko workflow file mein directly hardcode nahi karna chahiye.

### Secrets Add Karna

GitHub Repository open karein:

```text
Settings
   |
   v
Secrets and variables
   |
   v
Actions
   |
   v
New repository secret
```

Example:

```text
Name: DATABASE_URL

Value: Your Database Connection String
```

### Secret Access Karna

```yaml
name: Secret Example

on:
  workflow_dispatch:

jobs:
  example:
    runs-on: ubuntu-latest

    steps:
      - name: Access Secret
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

        run: |
          echo "Database configuration loaded"
```

Sensitive values ko logs mein print na karein.

### Repository Secrets vs Environment Secrets

**Repository Secrets**

Repository ke workflows mein use kiye ja sakte hain.

**Environment Secrets**

Specific environments jaise staging aur production ke liye configure kiye jate hain.

Production environment ke liye approvals aur deployment restrictions bhi configure ki ja sakti hain.

---

## 14. GitHub Actions Environment Variables

Environment variables workflow ke andar dynamic configuration provide karte hain.

Example:

```yaml
name: Environment Variables

on:
  push:

env:
  APP_NAME: MyApplication
  NODE_ENV: production

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Print Variables
        run: |
          echo "App: $APP_NAME"
          echo "Environment: $NODE_ENV"
```

### Job-Level Variables

```yaml
jobs:
  build:
    runs-on: ubuntu-latest

    env:
      APP_ENV: staging

    steps:
      - run: echo "$APP_ENV"
```

### Step-Level Variables

```yaml
steps:
  - name: Build
    env:
      API_URL: https://api.example.com

    run: echo "Building application"
```

### GitHub Default Variables

GitHub automatically kuch variables provide karta hai.

| Variable | Purpose |
|---|---|
| GITHUB_REPOSITORY | Repository name |
| GITHUB_SHA | Current commit SHA |
| GITHUB_REF | Branch ya tag reference |
| GITHUB_WORKFLOW | Workflow name |
| GITHUB_RUN_ID | Workflow run ID |
| GITHUB_RUN_NUMBER | Run number |
| GITHUB_ACTOR | Workflow trigger karne wala user |
| GITHUB_WORKSPACE | Repository workspace |

Example:

```yaml
steps:
  - name: Repository Information
    run: |
      echo "Repository: $GITHUB_REPOSITORY"
      echo "Commit: $GITHUB_SHA"
      echo "Actor: $GITHUB_ACTOR"
```

---

## 15. GitHub Actions Expressions

Expressions workflow ke andar dynamic values access karne aur conditions implement karne ke liye use hoti hain.

Expressions ka syntax:

```yaml
${{ expression }}
```

### Common Contexts

**github**

GitHub event aur repository information provide karta hai.

```yaml
${{ github.repository }}
```

**env**

Environment variables access karta hai.

```yaml
${{ env.APP_NAME }}
```

**secrets**

Stored secrets access karta hai.

```yaml
${{ secrets.API_KEY }}
```

**vars**

Repository ya environment variables access karta hai.

```yaml
${{ vars.APP_ENV }}
```

**needs**

Dependent jobs ke outputs access karta hai.

```yaml
${{ needs.build.result }}
```

**steps**

Previous steps ke outputs aur status access karta hai.

```yaml
${{ steps.build.outputs.version }}
```

### Conditional Execution

```yaml
steps:
  - name: Deploy to Production
    if: github.ref == 'refs/heads/main'
    run: echo "Production Deployment"
```

### Success Condition

```yaml
if: success()
```

### Failure Condition

```yaml
if: failure()
```

### Always Execute

```yaml
if: always()
```

---

## 16. GitHub Actions Matrix Strategy

Matrix strategy aik hi job ko multiple configurations ke sath execute karne ke liye use hoti hai.

Example:

```yaml
name: Matrix Testing

on:
  push:

jobs:

  test:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20, 22, 24]

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Check Node Version
        run: node --version
```

Is example mein same job 3 different Node.js versions ke sath execute hoga.

### Matrix Benefits

- Multiple versions testing.
- Multiple operating systems testing.
- Browser compatibility.
- Parallel execution.
- Cross-platform validation.

---

## 17. GitHub Actions Artifacts

Artifacts workflow execution ke dauran generate hone wali files ko store aur share karne ke liye use hote hain.

Examples:

- Build output.
- Test reports.
- Coverage reports.
- ZIP files.
- Application packages.

### Upload Artifact

```yaml
name: Upload Build

on:
  push:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install Dependencies
        run: npm ci

      - name: Build Application
        run: npm run build

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: production-build
          path: dist/
```

### Download Artifact

```yaml
- name: Download Artifact
  uses: actions/download-artifact@v4
  with:
    name: production-build
    path: ./downloaded-build
```

Artifacts ki retention period aur storage limits GitHub plan aur configuration par depend karti hain.

---

## 18. GitHub Actions Caching

Caching dependencies ko dobara download karne ki zaroorat kam kar sakti hai.

Is se workflow execution time improve ho sakta hai.

### NPM Cache

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: npm
```

Yeh NPM cache automatically configure karta hai.

### Python Cache

```yaml
- name: Setup Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: pip
```

### Manual Cache

```yaml
- name: Cache Dependencies
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-npm-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-npm-
```

Cache aur artifacts ka purpose different hota hai:

| Cache | Artifact |
|---|---|
| Dependencies reuse karna | Build files store karna |
| Workflow speed improve karna | Files share karna |
| Performance optimization | Output preservation |

---

## 19. GitHub Actions with Docker

GitHub Actions Docker images build aur publish karne ke liye bohat useful hai.

### Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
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

### Dockerfile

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

### Docker Workflow

```yaml
name: Docker Build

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

      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push Image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ghcr.io/${{ github.repository }}:latest
```

Note: Registry aur image names ko production naming conventions ke mutabiq configure karein. Action versions ko review aur update karte rahein.

---

## 20. GitHub Container Registry (GHCR)

GHCR GitHub ka container registry hai.

Iski help se Docker aur OCI container images store aur distribute ki ja sakti hain.

Example image:

```text
ghcr.io/username/my-application:latest
```

### Docker Login

```bash
echo "$GITHUB_TOKEN" | docker login ghcr.io \
  -u USERNAME --password-stdin
```

### Docker Pull

```bash
docker pull ghcr.io/username/my-application:latest
```

### Docker Run

```bash
docker run -d \
  --name my-application \
  -p 3000:3000 \
  ghcr.io/username/my-application:latest
```

### Common Use Cases

- Docker image storage.
- CI/CD integration.
- Container deployment.
- Version management.
- Private container images.

Official documentation:

https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry

---

## 21. GitHub Actions with Linux VPS

GitHub Actions ke zariye application ko Linux VPS par automatically deploy kiya ja sakta hai.

Iske liye SSH connection use kar sakte hain.

### Deployment Workflow

```text
GitHub Repository
       |
       v
GitHub Actions
       |
       v
Build Application
       |
       v
Run Tests
       |
       v
SSH Connection
       |
       v
Linux VPS
       |
       v
Pull Latest Code
       |
       v
Restart Application
       |
       v
Production
```

### Required Secrets

GitHub repository mein following secrets configure karein:

```text
VPS_HOST
VPS_USERNAME
VPS_SSH_KEY
```

### Deployment Workflow

```yaml
name: Deploy to VPS

on:
  push:
    branches:
      - main

jobs:

  deploy:
    runs-on: ubuntu-latest

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Deploy Through SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.VPS_HOST }}
          username: ${{ secrets.VPS_USERNAME }}
          key: ${{ secrets.VPS_SSH_KEY }}
          script: |
            cd /var/www/my-app
            git pull origin main
            npm ci
            npm run build
            pm2 restart my-app
```

Important:

- VPS par Git, Node.js aur PM2 installed hone chahiye.
- SSH public key server ke `authorized_keys` mein configure honi chahiye.
- VPS par deployment directory aur permissions correctly configure honi chahiye.
- SSH host key verification ko securely configure karein.
- Production deployment se pehle backup aur rollback strategy rakhein.

---

## 22. GitHub Actions with AWS

GitHub Actions AWS services ke sath integrate ho sakta hai.

Common AWS services:

- EC2
- ECR
- ECS
- EKS
- S3
- Lambda
- CloudFront

### AWS Deployment Architecture

```text
GitHub
   |
   v
GitHub Actions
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

### AWS Authentication

AWS credentials ko GitHub Actions ke sath integrate karne ke liye OIDC (OpenID Connect) use karna recommended approach hai.

OIDC ki help se GitHub Actions temporary AWS credentials obtain kar sakta hai.

Is approach mein long-term AWS access keys ko GitHub Secrets mein store karne ki zaroorat nahi hoti.

Example:

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - name: Configure AWS Credentials
    uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: ${{ vars.AWS_ROLE_ARN }}
      aws-region: us-east-1

  - name: Check AWS Identity
    run: aws sts get-caller-identity
```

Iske liye AWS mein GitHub OIDC identity provider aur suitable IAM role configure karna zaroori hai.

### AWS Use Cases

**EC2**

Application ko virtual server par deploy karna.

**ECR**

Docker images store karna.

**ECS**

Containerized applications manage karna.

**EKS**

Kubernetes-based applications deploy karna.

**S3**

Static files aur build artifacts upload karna.

**Lambda**

Serverless functions deploy karna.

---

## 23. GitHub Actions with Kubernetes

GitHub Actions Kubernetes deployment workflows automate kar sakta hai.

### Architecture

```text
Developer
    |
    v
GitHub
    |
    v
GitHub Actions
    |
    v
Build Docker Image
    |
    v
Push to Registry
    |
    v
Kubernetes Cluster
    |
    v
Deployment
    |
    v
Pods
    |
    v
Application Running
```

### Kubernetes Deployment Example

```yaml
name: Kubernetes Deployment

on:
  push:
    branches:
      - main

jobs:

  deploy:
    runs-on: ubuntu-latest

    steps:

      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Configure Kubernetes
        run: |
          mkdir -p ~/.kube
          echo "${{ secrets.KUBE_CONFIG }}" | base64 -d > ~/.kube/config

      - name: Deploy Application
        run: |
          kubectl apply -f k8s/
          kubectl rollout status deployment/my-app
```

Important:

- Kubernetes cluster accessible hona chahiye.
- `kubectl` runner par installed hona chahiye.
- Kubernetes credentials secure hone chahiye.
- Service account ko minimum required permissions deni chahiye.
- Production mein short-lived credentials aur controlled deployment access prefer karein.

---

## 24. GitHub Actions Reusable Workflows

Reusable workflows aik workflow ko multiple repositories ya workflows mein reuse karne ki facility provide karte hain.

Is se duplicate YAML configuration maintain karne ki zaroorat kam hoti hai.

### Reusable Workflow

File:

```text
.github/workflows/reusable-build.yml
```

Example:

```yaml
name: Reusable Build

on:
  workflow_call:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Build
        run: echo "Building Application"
```

### Call Reusable Workflow

```yaml
name: Main Workflow

on:
  push:

jobs:
  build:
    uses: ./.github/workflows/reusable-build.yml
```

### Benefits

- Code reuse.
- Standardized pipelines.
- Easy maintenance.
- Multiple repositories mein same workflow.
- Less duplication.

---

## 25. Composite Actions

Composite Action multiple workflow steps ko aik reusable action mein combine karti hai.

Example structure:

```text
my-project/
│
├── .github/
│   ├── actions/
│   │   └── setup-project/
│   │       └── action.yml
│   │
│   └── workflows/
│       └── ci.yml
```

### action.yml

```yaml
name: Setup Project

description: Install Node.js dependencies

runs:
  using: composite

  steps:
    - name: Setup Node.js
      uses: actions/setup-node@v4
      with:
        node-version: 22

    - name: Install Dependencies
      shell: bash
      run: npm ci
```

### Use Composite Action

```yaml
steps:
  - name: Checkout Code
    uses: actions/checkout@v4

  - name: Setup Project
    uses: ./.github/actions/setup-project
```

Composite actions reusable steps ko package karne ka useful tareeqa hain.

---

## 26. GitHub Actions Workflow Outputs

Aik step ya job se doosre step ya job tak data transfer karne ke liye outputs use hote hain.

### Step Output Example

```yaml
name: Step Outputs

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Version
        id: version
        run: echo "app_version=1.0.0" >> "$GITHUB_OUTPUT"

      - name: Print Version
        run: echo "${{ steps.version.outputs.app_version }}"
```

### Job Output Example

```yaml
jobs:

  build:
    runs-on: ubuntu-latest

    outputs:
      version: ${{ steps.version.outputs.app_version }}

    steps:
      - name: Generate Version
        id: version
        run: echo "app_version=1.0.0" >> "$GITHUB_OUTPUT"

  deploy:
    needs: build
    runs-on: ubuntu-latest

    steps:
      - name: Print Version
        run: echo "${{ needs.build.outputs.version }}"
```

Outputs ko jobs ke darmiyan information transfer karne ke liye use kiya ja sakta hai.

---

## 27. GitHub Actions Concurrency

Concurrency aik waqt mein duplicate ya conflicting workflow executions ko control karne ke liye use hoti hai.

Example:

```yaml
name: CI Pipeline

on:
  push:
    branches:
      - main

concurrency:
  group: production-deployment
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - run: echo "Running CI"
```

### Benefits

- Duplicate workflows control karna.
- Unnecessary builds cancel karna.
- Deployment conflicts reduce karna.
- Resources save karna.

Production deployment mein `cancel-in-progress` carefully configure karein taake running deployment unexpectedly cancel na ho.

---

## 28. GitHub Actions Security

CI/CD workflows mein security bohat important hai.

### Important Security Practices

**1. Secrets Protection**

API keys aur passwords ko hardcode na karein.

**2. Least Privilege Permissions**

Workflow ko sirf required permissions dein.

Example:

```yaml
permissions:
  contents: read
```

**3. Pin Actions**

Critical production workflows mein third-party actions ko reviewed full commit SHA se pin karna zyada secure hota hai.

**4. Avoid Untrusted Code Execution**

Untrusted Pull Request code ko privileged secrets ke sath execute na karein.

**5. OIDC Authentication**

AWS aur other cloud platforms ke liye short-lived credentials prefer karein.

**6. Dependency Management**

Dependencies aur actions ko regularly update karein.

**7. Environment Protection**

Production deployment ke liye required approvals configure karein.

**8. Avoid Secret Exposure**

Secrets ko logs, artifacts ya public output mein expose na karein.

**9. Workflow Permissions**

Har workflow ke liye minimum required permissions define karein.

**10. Self-Hosted Runner Security**

Self-hosted runners ko untrusted repositories aur workflows se isolate rakhein.

---

## 29. GitHub Actions Notifications

Workflow complete hone par notifications send ki ja sakti hain.

Common notification platforms:

- Slack
- Microsoft Teams
- Discord
- Email
- Telegram

Example Slack notification ke liye third-party Slack action use ki ja sakti hai.

```yaml
- name: Slack Notification
  if: always()
  uses: slackapi/slack-github-action@v2
  with:
    webhook: ${{ secrets.SLACK_WEBHOOK_URL }}
    webhook-type: incoming-webhook
    payload: |
      {
        "text": "GitHub Actions workflow completed."
      }
```

Webhook URL ko GitHub Secrets mein store karein.

---

## 30. GitHub Actions Monitoring and Logs

GitHub Actions workflow execution ki details Actions tab mein available hoti hain.

Yahan hum:

- Workflow runs.
- Job status.
- Step execution.
- Error messages.
- Execution duration.
- Artifacts.
- Workflow history.

dekh sakte hain.

### Common Workflow Status

| Status | Meaning |
|---|---|
| Success | Workflow successfully complete |
| Failure | Workflow fail ho gaya |
| Cancelled | Workflow cancel ho gaya |
| In Progress | Workflow execute ho raha hai |
| Skipped | Workflow ya step execute nahi hua |

### Workflow Logs

```text
GitHub Repository
      |
      v
Actions
      |
      v
Select Workflow
      |
      v
Select Run
      |
      v
Select Job
      |
      v
View Logs
```

Logs se debugging aur troubleshooting easy ho jati hai.

---

## 31. GitHub Actions vs Jenkins

Dono tools CI/CD automation ke liye use hote hain.

| Feature | GitHub Actions | Jenkins |
|---|---|---|
| Platform | GitHub integrated | Independent automation server |
| Configuration | YAML | Jenkinsfile / Groovy |
| Hosting | GitHub-hosted ya self-hosted | Self-hosted ya managed |
| Setup | Relatively easy | Comparatively complex |
| Plugins | Marketplace Actions | Jenkins Plugins |
| Maintenance | GitHub-hosted runners mein kam | Self-hosted setup mein required |
| Customization | Flexible | Highly customizable |
| Best For | GitHub-based automation | Custom enterprise CI/CD |

### GitHub Actions Kab Use Karein?

- GitHub repositories ke sath automation.
- Simple aur medium CI/CD pipelines.
- Quick deployments.
- GitHub ecosystem integration.
- Low infrastructure maintenance.

### Jenkins Kab Use Karein?

- Custom automation infrastructure.
- Complex enterprise workflows.
- Advanced plugin integrations.
- Existing Jenkins-based infrastructure.

---

## 32. GitHub Actions Best Practices

1. Workflows ko small aur manageable rakhein.
2. Reusable workflows use karein.
3. Dependencies ke liye caching configure karein.
4. Build artifacts ko properly manage karein.
5. Secrets kabhi hardcode na karein.
6. Minimum permissions define karein.
7. Pull Requests par automated tests run karein.
8. Production deployment ke liye approvals use karein.
9. Actions ko regularly update karein.
10. Critical actions ko full commit SHA se pin karein.
11. Workflow logs regularly check karein.
12. Unnecessary workflow executions avoid karein.
13. Matrix strategy se multiple versions test karein.
14. Deployment ke liye rollback strategy rakhein.
15. Environment-specific configurations use karein.
16. OIDC ke zariye cloud authentication prefer karein.
17. Self-hosted runners ko secure rakhein.
18. Workflow files ko Git repository mein version control karein.

---

## 33. Real-World Full-Stack CI/CD Project

Ab aik complete Full-Stack application ka CI/CD architecture samajhte hain.

### Technology Stack

```text
Frontend:
React / Next.js

Backend:
Node.js / Hono.js

Database:
PostgreSQL

Cache:
Redis

Containerization:
Docker

Registry:
GitHub Container Registry

CI/CD:
GitHub Actions

Server:
Linux VPS / AWS

Monitoring:
Prometheus / Grafana
```

### Complete Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions Trigger
    |
    v
Checkout Source Code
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
Code Quality Checks
    |
    v
Docker Image Build
    |
    v
Push Image to GHCR
    |
    v
Deploy to Linux VPS
    |
    v
Docker Compose
    |
    v
Production Application
    |
    v
Prometheus + Grafana
```

### Is Architecture Ke Benefits

- Automated code integration.
- Consistent application builds.
- Automated testing.
- Docker-based deployment.
- Centralized container registry.
- Faster production releases.
- Deployment monitoring.

---

## 34. Practical GitHub Actions Projects

### Beginner Level

**Project 1: Hello GitHub Actions**

- Simple workflow create karein.
- Push event configure karein.
- Terminal commands execute karein.
- Workflow logs check karein.

**Project 2: Node.js CI**

- Node.js application create karein.
- Dependencies install karein.
- Tests run karein.
- Application build karein.

**Project 3: React CI**

- React application setup karein.
- ESLint configure karein.
- Build workflow create karein.
- Pull Request validation implement karein.

### Intermediate Level

**Project 4: Docker Image Automation**

- Dockerfile create karein.
- GitHub Actions configure karein.
- Docker image build karein.
- GHCR par push karein.

**Project 5: VPS Deployment**

- Linux VPS setup karein.
- SSH authentication configure karein.
- GitHub Secrets configure karein.
- Automatic deployment implement karein.

**Project 6: Full-Stack CI/CD**

- React frontend.
- Node.js backend.
- PostgreSQL database.
- Docker Compose.
- Automated testing.
- Production deployment.

### Advanced Level

**Project 7: AWS Deployment**

- GitHub OIDC configure karein.
- AWS IAM role create karein.
- ECR integration karein.
- ECS ya EKS deployment automate karein.

**Project 8: Kubernetes Deployment**

- Kubernetes cluster setup karein.
- GitHub Actions integrate karein.
- Container images publish karein.
- Kubernetes manifests apply karein.

**Project 9: Complete DevOps Pipeline**

- CI/CD automation.
- Security scanning.
- Docker registry.
- Kubernetes deployment.
- Monitoring.
- Notifications.
- Rollback strategy.

---

## 35. GitHub Actions Learning Roadmap

GitHub Actions seekhne ke liye following sequence follow karein:

```text
1. CI/CD Fundamentals
        |
        v
2. Git and GitHub Basics
        |
        v
3. GitHub Actions Introduction
        |
        v
4. Workflow YAML
        |
        v
5. Events and Triggers
        |
        v
6. Jobs and Steps
        |
        v
7. Actions and Runners
        |
        v
8. Environment Variables
        |
        v
9. Secrets and Expressions
        |
        v
10. Matrix Strategy
        |
        v
11. Artifacts and Caching
        |
        v
12. Docker Integration
        |
        v
13. VPS Deployment
        |
        v
14. AWS Integration
        |
        v
15. Kubernetes Deployment
        |
        v
16. Security and Monitoring
```

---

## 36. Official Documentation & Resources

| Resource | Link |
|---|---|
| GitHub Actions Official Documentation | https://docs.github.com/en/actions |
| GitHub Actions Quickstart | https://docs.github.com/en/actions/get-started/quickstart |
| Workflow Syntax | https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax |
| Events That Trigger Workflows | https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows |
| GitHub Actions Marketplace | https://github.com/marketplace?type=actions |
| GitHub-Hosted Runners | https://docs.github.com/en/actions/reference/runners/github-hosted-runners |
| Self-Hosted Runners | https://docs.github.com/en/actions/hosting-your-own-runners |
| Encrypted Secrets | https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets |
| Workflow Artifacts | https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts |
| GitHub Actions Security | https://docs.github.com/en/actions/reference/security/secure-use |
| GitHub Actions Repository | https://github.com/features/actions |

---

## Conclusion

GitHub Actions aik powerful CI/CD automation platform hai jo software development, testing, building aur deployment processes ko automate karta hai.

Aik Full-Stack Developer GitHub Actions ki help se React, Next.js, Node.js, Hono.js aur doosri applications ke automated workflows create kar sakta hai.

Docker, AWS, Linux VPS aur Kubernetes ke sath integration seekhne se complete production-level CI/CD pipelines develop ki ja sakti hain.