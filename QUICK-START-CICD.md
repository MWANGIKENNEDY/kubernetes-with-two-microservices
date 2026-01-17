# Quick Start: CI/CD Setup

Get your automated deployments running in 30 minutes!

## Prerequisites Checklist

- [ ] GitHub account
- [ ] Docker Hub account (free tier is fine)
- [ ] Kubernetes cluster access (or use local Docker Desktop for testing)
- [ ] kubectl installed locally

## Step-by-Step Setup

### Step 1: Docker Hub Setup (5 minutes)

1. **Create Docker Hub account**: https://hub.docker.com/signup

2. **Create repositories**:
   - Go to https://hub.docker.com/repositories
   - Click "Create Repository"
   - Create: `user-service` (Public or Private)
   - Create: `order-service` (Public or Private)

3. **Generate access token**:
   - Go to Account Settings → Security
   - Click "New Access Token"
   - Name it: `github-actions`
   - Copy the token (you won't see it again!)

### Step 2: GitHub Secrets Setup (5 minutes)

1. **Go to your GitHub repository**

2. **Navigate to Settings → Secrets and variables → Actions**

3. **Add these secrets** (click "New repository secret"):

   ```
   Name: DOCKER_USERNAME
   Value: your-dockerhub-username

   Name: DOCKER_PASSWORD
   Value: your-dockerhub-access-token (from Step 1)
   ```

4. **For Kubernetes deployment** (skip if testing locally first):

   ```bash
   # Get your kubeconfig
   kubectl config view --flatten --minify > kubeconfig.yaml
   
   # Encode it
   cat kubeconfig.yaml | base64 | tr -d '\n'
   
   # Copy the output
   ```

   Add secrets:
   ```
   Name: KUBECONFIG_UAT
   Value: <paste-base64-encoded-kubeconfig>

   Name: KUBECONFIG_PROD
   Value: <paste-base64-encoded-kubeconfig>
   ```

### Step 3: Update Workflow Files (5 minutes)

1. **Update image names in workflows**:

   Edit `.github/workflows/deploy-uat.yml`:
   ```yaml
   # Change this line (around line 50):
   tags: |
     ${{ secrets.DOCKER_USERNAME }}/user-service:${{ env.IMAGE_TAG }}
     ${{ secrets.DOCKER_USERNAME }}/user-service:uat-latest
   ```

   Do the same for `deploy-prod.yml`

2. **Update Dockerfiles** (if needed):

   Make sure your Dockerfiles don't have `imagePullPolicy: Never`:
   
   ```dockerfile
   # user-service/Dockerfile should look like:
   FROM node:20-alpine
   WORKDIR /app
   COPY package*.json ./
   RUN npm install --only=production
   COPY . .
   EXPOSE 4001
   CMD ["npm", "start"]
   ```

### Step 4: Create Kubernetes Namespaces (2 minutes)

```bash
# Create UAT namespace
kubectl create namespace uat

# Create Production namespace
kubectl create namespace production

# Verify
kubectl get namespaces
```

### Step 5: Test Locally First (5 minutes)

Before pushing to GitHub, test your Docker builds locally:

```bash
# Build images
docker build -t your-username/user-service:test ./user-service
docker build -t your-username/order-service:test ./order-service

# Test images
docker run -p 4001:4001 your-username/user-service:test
docker run -p 4000:4000 your-username/order-service:test

# Push to Docker Hub (test)
docker login
docker push your-username/user-service:test
docker push your-username/order-service:test
```

### Step 6: Set Up GitHub Environments (5 minutes)

1. **Go to Settings → Environments**

2. **Create UAT environment**:
   - Click "New environment"
   - Name: `UAT`
   - No protection rules needed
   - Click "Configure environment"

3. **Create Production environment**:
   - Click "New environment"
   - Name: `Production`
   - Add protection rules:
     - ✅ Required reviewers (add yourself)
     - ✅ Wait timer: 5 minutes (optional)
   - Click "Configure environment"

### Step 7: Deploy! (3 minutes)

1. **Create develop branch**:
   ```bash
   git checkout -b develop
   git push origin develop
   ```

2. **Make a small change** (to trigger workflow):
   ```bash
   echo "# CI/CD Test" >> README.md
   git add .
   git commit -m "Test CI/CD pipeline"
   git push origin develop
   ```

3. **Watch the magic happen**:
   - Go to GitHub → Actions tab
   - Watch your workflow run
   - See it build, test, and deploy!

4. **Check deployment**:
   ```bash
   kubectl get pods -n uat
   kubectl get services -n uat
   ```

### Step 8: Deploy to Production (2 minutes)

1. **Merge to main**:
   ```bash
   git checkout main
   git merge develop
   git push origin main
   ```

2. **Approve deployment**:
   - Go to GitHub → Actions
   - Click on the running workflow
   - Click "Review deployments"
   - Select "Production"
   - Click "Approve and deploy"

3. **Verify**:
   ```bash
   kubectl get pods -n production
   kubectl get services -n production
   ```

## Testing Your Setup

### Test UAT Deployment

```bash
# Get the service URL
kubectl get svc -n uat

# If using NodePort
curl http://localhost:30XXX/api/users/1

# If using port-forward
kubectl port-forward svc/user-service 4001:4001 -n uat
curl http://localhost:4001/api/users/1
```

### Test Production Deployment

```bash
# Get the service URL
kubectl get svc -n production

# Test endpoints
kubectl port-forward svc/order-service 4000:4000 -n production
curl http://localhost:4000/api/orders/123
```

## Troubleshooting

### Workflow Not Triggering

**Problem**: Pushed to develop but workflow didn't run

**Solution**:
```bash
# Check if workflow file exists
ls -la .github/workflows/

# Check branch name
git branch

# Manually trigger workflow
# Go to GitHub → Actions → Select workflow → Run workflow
```

### Docker Push Fails

**Problem**: `unauthorized: authentication required`

**Solution**:
```bash
# Verify Docker Hub credentials
docker login

# Check GitHub secrets are correct
# Go to Settings → Secrets → Verify DOCKER_USERNAME and DOCKER_PASSWORD
```

### Kubernetes Deployment Fails

**Problem**: `error: You must be logged in to the server (Unauthorized)`

**Solution**:
```bash
# Verify kubeconfig is correct
kubectl get nodes

# Re-encode kubeconfig
kubectl config view --flatten --minify > kubeconfig.yaml
cat kubeconfig.yaml | base64 | tr -d '\n'

# Update GitHub secret KUBECONFIG_UAT or KUBECONFIG_PROD
```

### Image Pull Error

**Problem**: `ErrImagePull` or `ImagePullBackOff`

**Solution**:
```bash
# Check if image exists in Docker Hub
docker pull your-username/user-service:latest

# Verify image name in deployment
cat k8s/user-deployment.yaml

# Check imagePullPolicy
# Should be "Always" for remote images, not "Never"
```

## What Happens in Each Workflow

### UAT Workflow (develop branch)

```
1. Checkout code
2. Install dependencies
3. Run tests
4. Build Docker images
5. Push to Docker Hub with tags:
   - <commit-sha>
   - uat-latest
6. Deploy to Kubernetes UAT namespace
7. Verify deployment
```

### Production Workflow (main branch)

```
1. Checkout code
2. Install dependencies
3. Run tests and linting
4. Build Docker images
5. Push to Docker Hub with tags:
   - <commit-sha>
   - prod-latest
   - latest
6. Wait for manual approval ⏸️
7. Deploy to Kubernetes Production namespace
8. Run smoke tests
9. Verify deployment
```

## Daily Workflow

### Making Changes

```bash
# 1. Create feature branch
git checkout develop
git pull
git checkout -b feature/my-feature

# 2. Make changes
# ... edit code ...

# 3. Test locally
docker-compose up

# 4. Commit and push
git add .
git commit -m "Add my feature"
git push origin feature/my-feature

# 5. Create Pull Request to develop
# ... review and merge ...

# 6. Automatic deployment to UAT
# ... test in UAT ...

# 7. Create Pull Request to main
# ... review and approve ...

# 8. Approve production deployment
# ... done! ...
```

## Monitoring Your Deployments

### Check Deployment Status

```bash
# UAT
kubectl get pods -n uat -w
kubectl logs -f deployment/user-service -n uat

# Production
kubectl get pods -n production -w
kubectl logs -f deployment/order-service -n production
```

### View GitHub Actions Logs

1. Go to repository → Actions tab
2. Click on workflow run
3. Click on job name
4. Expand steps to see detailed logs

### Rollback if Needed

```bash
# Rollback to previous version
kubectl rollout undo deployment/user-service -n production
kubectl rollout undo deployment/order-service -n production

# Check rollout status
kubectl rollout status deployment/user-service -n production
```

## Next Steps

Now that your CI/CD is working:

1. **Add Tests**: Write unit and integration tests
2. **Add Monitoring**: Set up Prometheus and Grafana
3. **Add Logging**: Set up ELK stack or Loki
4. **Add Alerts**: Configure Alertmanager
5. **Add Security Scanning**: Use Trivy or Snyk
6. **Optimize**: Implement caching, multi-stage builds

## Quick Reference

### Useful Commands

```bash
# View all workflows
gh workflow list

# View workflow runs
gh run list

# View specific run
gh run view <run-id>

# Re-run failed workflow
gh run rerun <run-id>

# Check pods
kubectl get pods -n uat
kubectl get pods -n production

# Check services
kubectl get svc -n uat
kubectl get svc -n production

# View logs
kubectl logs -f deployment/user-service -n uat
kubectl logs -f deployment/order-service -n production

# Describe pod (for troubleshooting)
kubectl describe pod <pod-name> -n uat
```

### GitHub Actions Syntax

```yaml
# Trigger on push to specific branch
on:
  push:
    branches:
      - develop

# Trigger on pull request
on:
  pull_request:
    branches:
      - main

# Manual trigger
on:
  workflow_dispatch:

# Multiple triggers
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  workflow_dispatch:
```

## Success Checklist

- [ ] Docker Hub account created
- [ ] GitHub Secrets configured
- [ ] Workflow files in `.github/workflows/`
- [ ] Kubernetes namespaces created
- [ ] UAT deployment successful
- [ ] Production deployment successful
- [ ] Services accessible
- [ ] Logs visible
- [ ] Rollback tested

Congratulations! Your CI/CD pipeline is now fully automated! 🎉
