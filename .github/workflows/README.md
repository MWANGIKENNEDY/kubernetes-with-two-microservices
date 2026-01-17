# GitHub Actions Workflows

This directory contains automated CI/CD workflows for deploying microservices to Kubernetes.

## Workflows

### 1. Deploy to UAT (`deploy-uat.yml`)

**Trigger:** Push to `develop` branch

**What it does:**
1. Runs tests for both services
2. Builds Docker images
3. Pushes images to Docker Hub with tags:
   - `<commit-sha>` (unique version)
   - `uat-latest` (latest UAT version)
4. Deploys to Kubernetes UAT namespace
5. Verifies deployment

**No manual approval required** - Deploys automatically

### 2. Deploy to Production (`deploy-prod.yml`)

**Trigger:** 
- Push to `main` branch
- Manual trigger (workflow_dispatch)

**What it does:**
1. Runs tests and linting for both services
2. Builds Docker images
3. Pushes images to Docker Hub with tags:
   - `<commit-sha>` (unique version)
   - `prod-latest` (latest production version)
   - `latest` (overall latest)
4. **Waits for manual approval** ⏸️
5. Deploys to Kubernetes Production namespace
6. Runs smoke tests
7. Verifies deployment

**Requires manual approval** - Must approve in GitHub UI

## Required Secrets

Configure these in: Settings → Secrets and variables → Actions

| Secret Name | Description | How to Get |
|-------------|-------------|------------|
| `DOCKER_USERNAME` | Docker Hub username | Your Docker Hub account |
| `DOCKER_PASSWORD` | Docker Hub access token | Docker Hub → Account Settings → Security → New Access Token |
| `KUBECONFIG_UAT` | Base64-encoded kubeconfig for UAT | `kubectl config view --flatten --minify \| base64 \| tr -d '\n'` |
| `KUBECONFIG_PROD` | Base64-encoded kubeconfig for Production | Same as above, for prod cluster |

## Required Environments

Configure these in: Settings → Environments

### UAT Environment
- Name: `UAT`
- Protection rules: None
- Purpose: Automatic testing environment

### Production Environment
- Name: `Production`
- Protection rules:
  - ✅ Required reviewers (add team members)
  - ✅ Wait timer: 5 minutes (optional)
  - ✅ Deployment branches: Only `main`
- Purpose: Live production environment

## Workflow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Developer Workflow                        │
└─────────────────────────────────────────────────────────────┘

Feature Branch
    ↓
    git push origin feature/my-feature
    ↓
Create PR to develop
    ↓
Merge to develop
    ↓
┌─────────────────────────────────────┐
│   deploy-uat.yml (Automatic)        │
│   1. Test                           │
│   2. Build                          │
│   3. Push to Docker Hub             │
│   4. Deploy to UAT namespace        │
└─────────────────────────────────────┘
    ↓
Test in UAT
    ↓
Create PR to main
    ↓
Merge to main
    ↓
┌─────────────────────────────────────┐
│   deploy-prod.yml                   │
│   1. Test & Lint                    │
│   2. Build                          │
│   3. Push to Docker Hub             │
│   4. ⏸️  WAIT FOR APPROVAL          │
│   5. Deploy to Production namespace │
│   6. Run smoke tests                │
└─────────────────────────────────────┘
    ↓
Live in Production
```

## How to Use

### Deploy to UAT

```bash
# Create and push to develop branch
git checkout -b develop
git push origin develop

# Or push changes to existing develop branch
git checkout develop
git add .
git commit -m "Your changes"
git push origin develop

# Workflow runs automatically
# Check: GitHub → Actions tab
```

### Deploy to Production

```bash
# Push to main branch
git checkout main
git merge develop
git push origin main

# Workflow starts automatically
# Go to: GitHub → Actions tab
# Click on the running workflow
# Click "Review deployments"
# Select "Production"
# Click "Approve and deploy"
```

### Manual Trigger (Production only)

```bash
# Via GitHub UI:
# 1. Go to Actions tab
# 2. Select "Deploy to Production" workflow
# 3. Click "Run workflow"
# 4. Select branch (main)
# 5. Click "Run workflow"

# Via GitHub CLI:
gh workflow run deploy-prod.yml --ref main
```

## Monitoring Workflows

### View Running Workflows

```bash
# Via GitHub UI
# Go to: Repository → Actions tab

# Via GitHub CLI
gh run list
gh run view <run-id>
gh run watch <run-id>
```

### View Logs

```bash
# Via GitHub UI
# Actions → Click on workflow run → Click on job → Expand steps

# Via GitHub CLI
gh run view <run-id> --log
```

### Re-run Failed Workflow

```bash
# Via GitHub UI
# Actions → Click on failed run → Re-run all jobs

# Via GitHub CLI
gh run rerun <run-id>
```

## Customization

### Change Trigger Branches

Edit the workflow file:

```yaml
on:
  push:
    branches:
      - develop  # Change this to your branch name
```

### Add More Environments

1. Create new workflow file (e.g., `deploy-staging.yml`)
2. Copy from `deploy-uat.yml`
3. Change:
   - Branch trigger
   - Environment name
   - Namespace
   - Image tags

### Add Slack Notifications

Add this step at the end of your workflow:

```yaml
- name: Notify Slack
  if: always()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    text: 'Deployment to ${{ github.ref }} - ${{ job.status }}'
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
```

### Add Security Scanning

Add this step before pushing images:

```yaml
- name: Scan image for vulnerabilities
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ secrets.DOCKER_USERNAME }}/user-service:${{ env.IMAGE_TAG }}
    format: 'sarif'
    output: 'trivy-results.sarif'

- name: Upload scan results
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: 'trivy-results.sarif'
```

## Troubleshooting

### Workflow Not Triggering

**Problem:** Pushed to branch but workflow didn't run

**Solutions:**
1. Check workflow file is in `.github/workflows/` directory
2. Verify branch name matches trigger in workflow file
3. Check workflow file syntax (YAML is valid)
4. Ensure workflows are enabled: Settings → Actions → General

### Authentication Errors

**Problem:** `Error: unauthorized: authentication required`

**Solutions:**
1. Verify Docker Hub credentials in GitHub Secrets
2. Check Docker Hub access token is valid
3. Ensure token has push permissions

### Kubernetes Deployment Fails

**Problem:** `Error: error: You must be logged in to the server`

**Solutions:**
1. Verify kubeconfig secret is correct
2. Re-encode kubeconfig: `kubectl config view --flatten --minify | base64 | tr -d '\n'`
3. Update GitHub secret
4. Check kubeconfig has correct cluster URL and credentials

### Image Pull Errors

**Problem:** `ErrImagePull` or `ImagePullBackOff`

**Solutions:**
1. Verify image was pushed to Docker Hub
2. Check image name in deployment matches Docker Hub repository
3. Change `imagePullPolicy: Never` to `imagePullPolicy: Always`
4. For private images, add imagePullSecrets to deployment

## Best Practices

1. **Always test in UAT first** - Never deploy directly to production
2. **Use semantic versioning** - Tag releases with version numbers
3. **Keep workflows simple** - Complex logic belongs in scripts
4. **Use matrix builds** - Build multiple services in parallel
5. **Cache dependencies** - Speed up builds with caching
6. **Fail fast** - Run tests before building images
7. **Use environments** - Leverage GitHub environment protection
8. **Monitor deployments** - Check logs and metrics after deploy

## Workflow Status Badges

Add these to your README.md:

```markdown
![UAT Deployment](https://github.com/your-username/your-repo/actions/workflows/deploy-uat.yml/badge.svg?branch=develop)

![Production Deployment](https://github.com/your-username/your-repo/actions/workflows/deploy-prod.yml/badge.svg?branch=main)
```

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)
- [GitHub Environments](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [Docker Build Push Action](https://github.com/docker/build-push-action)
- [Kubectl Action](https://github.com/azure/setup-kubectl)

## Support

For issues or questions:
1. Check the [troubleshooting section](#troubleshooting)
2. Review workflow logs in Actions tab
3. Check [CI-CD-SETUP.md](../CI-CD-SETUP.md) for detailed setup
4. See [QUICK-START-CICD.md](../QUICK-START-CICD.md) for quick start guide
