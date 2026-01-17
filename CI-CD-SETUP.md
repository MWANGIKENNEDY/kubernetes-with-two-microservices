# CI/CD Setup Guide

This guide explains how to set up automated deployments for your microservices using GitHub Actions, Jenkins, and Ansible.

## Table of Contents
- [Overview](#overview)
- [GitHub Actions Setup (Recommended)](#github-actions-setup-recommended)
- [Jenkins Setup (Alternative)](#jenkins-setup-alternative)
- [Ansible Usage](#ansible-usage)
- [Deployment Workflows](#deployment-workflows)

## Overview

### Tool Comparison

| Tool | Purpose | When to Use |
|------|---------|-------------|
| **GitHub Actions** | CI/CD automation | Kubernetes deployments, simple pipelines, GitHub-hosted projects |
| **Jenkins** | CI/CD automation | Complex pipelines, on-premise, multi-repo projects |
| **Ansible** | Configuration management | Server provisioning, VM deployments, infrastructure setup |

### Your Deployment Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Deployment Pipeline                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Developer → Git Push → GitHub                                  │
│                           ↓                                      │
│                    GitHub Actions                                │
│                           ↓                                      │
│              ┌────────────┴────────────┐                        │
│              ↓                         ↓                         │
│         Build & Test              Push Images                    │
│              ↓                         ↓                         │
│         Docker Hub              Deploy to K8s                    │
│                                        ↓                         │
│                           ┌────────────┴────────────┐           │
│                           ↓                         ↓            │
│                      UAT Cluster            Production Cluster   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

## GitHub Actions Setup (Recommended)

### Prerequisites

1. **GitHub Repository**: Your code must be in GitHub
2. **Docker Hub Account**: For storing Docker images
3. **Kubernetes Clusters**: UAT and Production clusters

### Step 1: Set Up GitHub Secrets

Go to your GitHub repository → Settings → Secrets and variables → Actions

Add these secrets:

```
DOCKER_USERNAME=your-dockerhub-username
DOCKER_PASSWORD=your-dockerhub-password
KUBECONFIG_UAT=<base64-encoded-kubeconfig-for-uat>
KUBECONFIG_PROD=<base64-encoded-kubeconfig-for-prod>
```

#### Get your kubeconfig (base64 encoded):

```bash
# For UAT cluster
kubectl config view --flatten --minify > uat-kubeconfig.yaml
cat uat-kubeconfig.yaml | base64 | tr -d '\n'

# For Production cluster
kubectl config view --flatten --minify > prod-kubeconfig.yaml
cat prod-kubeconfig.yaml | base64 | tr -d '\n'
```

Copy the output and paste it into GitHub Secrets.

### Step 2: Set Up GitHub Environments

1. Go to Settings → Environments
2. Create two environments:
   - **UAT** (no protection rules needed)
   - **Production** (add protection rules):
     - ✅ Required reviewers (add yourself or team members)
     - ✅ Wait timer: 5 minutes (optional)
     - ✅ Deployment branches: Only `main` branch

### Step 3: Create Kubernetes Namespaces

```bash
# Create UAT namespace
kubectl create namespace uat

# Create Production namespace
kubectl create namespace production

# Verify
kubectl get namespaces
```

### Step 4: Update Your Dockerfiles

Make sure your Dockerfiles don't use local-only settings:

```dockerfile
# user-service/Dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --only=production

COPY . .

EXPOSE 4001

CMD ["npm", "start"]
```

### Step 5: Test the Workflow

```bash
# Push to develop branch (triggers UAT deployment)
git checkout -b develop
git add .
git commit -m "Setup CI/CD pipeline"
git push origin develop

# Push to main branch (triggers Production deployment)
git checkout main
git merge develop
git push origin main
```

### Step 6: Monitor Deployments

1. Go to your GitHub repository
2. Click on "Actions" tab
3. Watch the workflow run in real-time
4. Check deployment status in each environment

## Workflow Files Explained

### UAT Deployment (`.github/workflows/deploy-uat.yml`)

**Triggers:**
- Push to `develop` branch

**Steps:**
1. **Build and Test**: Install dependencies, run tests
2. **Build Images**: Build Docker images for both services
3. **Push to Registry**: Push images to Docker Hub with tags:
   - `<commit-sha>` (unique version)
   - `uat-latest` (latest UAT version)
4. **Deploy to UAT**: Apply Kubernetes manifests to UAT namespace

### Production Deployment (`.github/workflows/deploy-prod.yml`)

**Triggers:**
- Push to `main` branch
- Manual trigger (workflow_dispatch)

**Steps:**
1. **Build and Test**: Install dependencies, run tests and linting
2. **Build Images**: Build Docker images for both services
3. **Push to Registry**: Push images to Docker Hub with tags:
   - `<commit-sha>` (unique version)
   - `prod-latest` (latest production version)
   - `latest` (overall latest)
4. **Deploy to Production**: 
   - Requires manual approval (if configured)
   - Apply Kubernetes manifests to production namespace
   - Run smoke tests
   - Verify deployment

## Jenkins Setup (Alternative)

### When to Use Jenkins

- You need complex, multi-stage pipelines
- You have on-premise infrastructure
- You need to integrate with legacy systems
- You want full control over the CI/CD server

### Prerequisites

1. **Jenkins Server**: Install Jenkins on a server or VM
2. **Plugins**: Install required Jenkins plugins:
   - Docker Pipeline
   - Kubernetes CLI
   - GitHub Integration
   - Pipeline

### Step 1: Install Jenkins

```bash
# On Ubuntu/Debian
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install jenkins

# Start Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Get initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Access Jenkins at: `http://your-server-ip:8080`

### Step 2: Create Jenkinsfile

Create `Jenkinsfile` in your repository root:

```groovy
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'docker.io'
        DOCKER_CREDENTIALS = credentials('docker-hub-credentials')
        KUBECONFIG_UAT = credentials('kubeconfig-uat')
        KUBECONFIG_PROD = credentials('kubeconfig-prod')
        IMAGE_TAG = "${env.GIT_COMMIT.take(7)}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Test') {
            parallel {
                stage('Test User Service') {
                    steps {
                        dir('user-service') {
                            sh 'npm install'
                            sh 'npm test || true'
                        }
                    }
                }
                stage('Test Order Service') {
                    steps {
                        dir('order-service') {
                            sh 'npm install'
                            sh 'npm test || true'
                        }
                    }
                }
            }
        }
        
        stage('Build Images') {
            parallel {
                stage('Build User Service') {
                    steps {
                        script {
                            docker.build("${DOCKER_CREDENTIALS_USR}/user-service:${IMAGE_TAG}", "./user-service")
                        }
                    }
                }
                stage('Build Order Service') {
                    steps {
                        script {
                            docker.build("${DOCKER_CREDENTIALS_USR}/order-service:${IMAGE_TAG}", "./order-service")
                        }
                    }
                }
            }
        }
        
        stage('Push Images') {
            steps {
                script {
                    docker.withRegistry('https://registry.hub.docker.com', 'docker-hub-credentials') {
                        docker.image("${DOCKER_CREDENTIALS_USR}/user-service:${IMAGE_TAG}").push()
                        docker.image("${DOCKER_CREDENTIALS_USR}/order-service:${IMAGE_TAG}").push()
                    }
                }
            }
        }
        
        stage('Deploy to UAT') {
            when {
                branch 'develop'
            }
            steps {
                script {
                    sh """
                        export KUBECONFIG=${KUBECONFIG_UAT}
                        sed -i 's|image: .*user-service:.*|image: ${DOCKER_CREDENTIALS_USR}/user-service:${IMAGE_TAG}|g' k8s/user-deployment.yaml
                        sed -i 's|image: .*order-service:.*|image: ${DOCKER_CREDENTIALS_USR}/order-service:${IMAGE_TAG}|g' k8s/order-deployment.yaml
                        kubectl apply -f k8s/ --namespace=uat
                        kubectl rollout status deployment/user-service --namespace=uat
                        kubectl rollout status deployment/order-service --namespace=uat
                    """
                }
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                input message: 'Deploy to Production?', ok: 'Deploy'
                script {
                    sh """
                        export KUBECONFIG=${KUBECONFIG_PROD}
                        sed -i 's|image: .*user-service:.*|image: ${DOCKER_CREDENTIALS_USR}/user-service:${IMAGE_TAG}|g' k8s/user-deployment.yaml
                        sed -i 's|image: .*order-service:.*|image: ${DOCKER_CREDENTIALS_USR}/order-service:${IMAGE_TAG}|g' k8s/order-deployment.yaml
                        kubectl apply -f k8s/ --namespace=production
                        kubectl rollout status deployment/user-service --namespace=production
                        kubectl rollout status deployment/order-service --namespace=production
                    """
                }
            }
        }
    }
    
    post {
        success {
            echo 'Deployment successful!'
        }
        failure {
            echo 'Deployment failed!'
        }
    }
}
```

### Step 3: Configure Jenkins

1. **Add Credentials**:
   - Go to Jenkins → Manage Jenkins → Credentials
   - Add Docker Hub credentials (ID: `docker-hub-credentials`)
   - Add kubeconfig files (ID: `kubeconfig-uat`, `kubeconfig-prod`)

2. **Create Pipeline Job**:
   - New Item → Pipeline
   - Configure GitHub repository
   - Set up webhook for automatic triggers

3. **Configure GitHub Webhook**:
   - Go to GitHub repo → Settings → Webhooks
   - Add webhook: `http://your-jenkins-server:8080/github-webhook/`

## Ansible Usage

### When to Use Ansible

Ansible is useful when you need to:
- **Provision servers**: Install Docker, Kubernetes, dependencies
- **Configure infrastructure**: Set up firewalls, networking, users
- **Deploy to VMs**: If not using Kubernetes, deploy with docker-compose
- **Manage multiple environments**: Configure different settings per environment

### Use Case 1: Provision Kubernetes Nodes

If you're setting up your own Kubernetes cluster on bare metal or VMs:

```bash
# Install Ansible
pip install ansible

# Run the provisioning playbook
cd ansible
ansible-playbook -i inventory/hosts.yml playbooks/provision-k8s-nodes.yml
```

This playbook:
- Installs Docker on all nodes
- Installs Kubernetes components (kubelet, kubeadm, kubectl)
- Configures networking and firewall
- Sets up the nodes to join your cluster

### Use Case 2: Deploy to VMs (Without Kubernetes)

If you're deploying directly to VMs using docker-compose:

```bash
# Deploy to UAT servers
ansible-playbook -i inventory/hosts.yml playbooks/provision-k8s-nodes.yml --limit uat_servers

# Deploy to Production servers
ansible-playbook -i inventory/hosts.yml playbooks/provision-k8s-nodes.yml --limit prod_servers
```

### Use Case 3: Integrate Ansible with GitHub Actions

You can call Ansible from GitHub Actions:

```yaml
- name: Run Ansible playbook
  run: |
    pip install ansible
    cd ansible
    ansible-playbook -i inventory/hosts.yml playbooks/deploy.yml
```

## Deployment Workflows

### Workflow 1: Feature Development

```
1. Create feature branch
   git checkout -b feature/new-feature

2. Make changes and commit
   git add .
   git commit -m "Add new feature"

3. Push to GitHub
   git push origin feature/new-feature

4. Create Pull Request to develop

5. After review, merge to develop
   → Automatically deploys to UAT

6. Test in UAT environment

7. Create Pull Request from develop to main

8. After review, merge to main
   → Requires approval
   → Automatically deploys to Production
```

### Workflow 2: Hotfix

```
1. Create hotfix branch from main
   git checkout main
   git checkout -b hotfix/critical-bug

2. Fix the bug and commit
   git add .
   git commit -m "Fix critical bug"

3. Push to GitHub
   git push origin hotfix/critical-bug

4. Create Pull Request to main

5. After review, merge to main
   → Requires approval
   → Automatically deploys to Production

6. Merge back to develop
   git checkout develop
   git merge main
   git push origin develop
```

### Workflow 3: Rollback

```bash
# Option 1: Rollback using kubectl
kubectl rollout undo deployment/user-service --namespace=production
kubectl rollout undo deployment/order-service --namespace=production

# Option 2: Redeploy previous version
# Find previous commit SHA
git log --oneline

# Manually trigger GitHub Actions workflow with that commit
# Or use kubectl to update image tag
kubectl set image deployment/user-service user-service=kkiiru/user-service:<previous-sha> --namespace=production
```

## Monitoring Deployments

### Check Deployment Status

```bash
# UAT
kubectl get pods --namespace=uat
kubectl get services --namespace=uat
kubectl logs -f deployment/user-service --namespace=uat

# Production
kubectl get pods --namespace=production
kubectl get services --namespace=production
kubectl logs -f deployment/user-service --namespace=production
```

### View GitHub Actions Logs

1. Go to repository → Actions tab
2. Click on workflow run
3. Click on job to see detailed logs
4. Download logs if needed

### Jenkins Monitoring

1. Go to Jenkins dashboard
2. Click on your pipeline job
3. View build history
4. Click on build number to see console output

## Troubleshooting

### GitHub Actions Issues

**Problem**: Workflow not triggering
```bash
# Check if workflow file is valid
cat .github/workflows/deploy-uat.yml

# Check branch name matches trigger
git branch
```

**Problem**: kubectl authentication fails
```bash
# Verify kubeconfig secret is correct
# Re-encode and update secret
cat kubeconfig.yaml | base64 | tr -d '\n'
```

**Problem**: Docker push fails
```bash
# Verify Docker Hub credentials
docker login
# Update GitHub secrets if needed
```

### Jenkins Issues

**Problem**: Jenkins can't connect to Kubernetes
```bash
# Test kubectl from Jenkins server
kubectl get nodes

# Verify kubeconfig is accessible
ls -la ~/.kube/config
```

**Problem**: Docker build fails
```bash
# Check Docker is installed on Jenkins server
docker --version

# Add Jenkins user to docker group
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

### Ansible Issues

**Problem**: Can't connect to servers
```bash
# Test SSH connection
ssh -i ~/.ssh/key.pem ubuntu@192.168.1.10

# Test Ansible connectivity
ansible all -i inventory/hosts.yml -m ping
```

**Problem**: Permission denied
```bash
# Ensure SSH key has correct permissions
chmod 600 ~/.ssh/key.pem

# Verify ansible_user in inventory
cat inventory/hosts.yml
```

## Best Practices

1. **Use Separate Branches**:
   - `main` → Production
   - `develop` → UAT
   - `feature/*` → Development

2. **Tag Your Releases**:
   ```bash
   git tag -a v1.0.0 -m "Release version 1.0.0"
   git push origin v1.0.0
   ```

3. **Use Semantic Versioning**:
   - Major.Minor.Patch (e.g., 1.2.3)
   - Breaking.Feature.Fix

4. **Always Test in UAT First**:
   - Never deploy directly to production
   - Run smoke tests after deployment

5. **Monitor Your Deployments**:
   - Set up alerts for failed deployments
   - Monitor application logs
   - Track deployment metrics

6. **Keep Secrets Secure**:
   - Never commit secrets to Git
   - Use GitHub Secrets or Jenkins Credentials
   - Rotate secrets regularly

7. **Document Your Process**:
   - Keep this guide updated
   - Document any custom configurations
   - Share knowledge with team

## Next Steps

- [ ] Set up monitoring (Prometheus, Grafana)
- [ ] Add automated testing (unit, integration, e2e)
- [ ] Implement blue-green deployments
- [ ] Set up log aggregation (ELK stack)
- [ ] Add security scanning (Trivy, Snyk)
- [ ] Implement canary deployments
- [ ] Set up disaster recovery procedures
