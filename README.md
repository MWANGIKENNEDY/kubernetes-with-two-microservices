# Microservices: Docker to Kubernetes Setup

This project demonstrates a microservices architecture with two services (`user-service` and `order-service`) that can be deployed using either Docker Compose or Kubernetes.

## Architecture Overview

- **user-service**: Manages user data (Port 4001)
- **order-service**: Manages orders and communicates with user-service (Port 4000)

## Why One docker-compose.yaml but Two Dockerfiles?

**docker-compose.yaml**: Orchestrates multiple services together. It defines how all your microservices run, connect, and communicate as a system.

**Dockerfiles** (one per service): Each microservice has its own Dockerfile because:
- Each service has different dependencies and build steps
- Services can use different base images or configurations
- Allows independent building and versioning of each service
- Enables separate deployment and scaling

Think of it as: Dockerfiles = "how to build each service", docker-compose = "how to run them together"

## Docker Setup

### Build Images

```bash
# Build all services defined in docker-compose
docker compose build

# Or build individually
docker build -t kkiiru/user-service:1.0 ./user-service
docker build -t kkiiru/order-service:1.0 ./order-service
```

### Create and Start Containers

```bash
# Start all services (builds if needed)
docker compose up

# Start in detached mode (background)
docker compose up -d

# Start specific service
docker compose up user-service
```

### Check Logs

```bash
# View all logs
docker compose logs

# Follow logs in real-time
docker compose logs -f

# Logs for specific service
docker compose logs -f user-service
docker compose logs -f order-service

# Or using docker directly
docker logs user-service
docker logs order-service -f
```

### Test Communication Between Services

```bash
# Test user-service directly
curl http://localhost:4001/users

# Test order-service (which calls user-service internally)
curl http://localhost:4000/orders

# Exec into order-service container to test internal networking
docker exec -it order-service sh
wget -qO- http://user-service:4001/users
```

### Stop and Remove Containers

```bash
# Stop all services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# Stop specific service
docker-compose stop user-service
```

### Delete Images

```bash
# Remove specific images
docker rmi kkiiru/user-service:1.0
docker rmi kkiiru/order-service:1.0

# Remove all unused images
docker image prune -a
```

## Kubernetes Setup

### Prerequisites

```bash
# Ensure Kubernetes is running (Docker Desktop, Minikube, etc.)
kubectl cluster-info

# Verify nodes are ready
kubectl get nodes
```

### Build Images for Kubernetes

```bash
# Build images (same as Docker)
docker build -t kkiiru/user-service:1.0 ./user-service
docker build -t kkiiru/order-service:1.0 ./order-service

# Note: imagePullPolicy is set to "Never" in deployments
# This tells K8s to use local images instead of pulling from registry
```

### Deploy to Kubernetes

```bash
# Deploy user-service
kubectl apply -f k8s/user-deployment.yaml
kubectl apply -f k8s/user-service.yaml

# Deploy order-service
kubectl apply -f k8s/order-deployment.yaml
kubectl apply -f k8s/order-service.yaml

# Or deploy all at once
kubectl apply -f k8s/
```

### Check Deployment Status

```bash
# View all deployments
kubectl get deployments

# View all pods
kubectl get pods

# View all services
kubectl get services

# Detailed info about specific deployment
kubectl describe deployment user-service
kubectl describe deployment order-service

# Check pod logs
kubectl logs -l app=user-service
kubectl logs -l app=order-service

# Follow logs in real-time
kubectl logs -f -l app=order-service
```

### Test Networking in Kubernetes

```bash
# Get service details
kubectl get svc

# Port-forward to access services locally
kubectl port-forward service/user-service 4001:4001
kubectl port-forward service/order-service 4000:4000

# In another terminal, test the services
curl http://localhost:4001/users
curl http://localhost:4000/orders

# Test internal service-to-service communication
# Exec into order-service pod
kubectl exec -it $(kubectl get pod -l app=order-service -o jsonpath="{.items[0].metadata.name}") -- sh

# Inside the pod, test calling user-service
wget -qO- http://user-service:4001/users
```

### Scale Deployments

```bash
# Scale user-service to 3 replicas
kubectl scale deployment user-service --replicas=3

# Scale order-service to 5 replicas
kubectl scale deployment order-service --replicas=5

# Verify scaling
kubectl get pods
```

### Update Deployments

```bash
# After rebuilding images with new changes
kubectl rollout restart deployment/user-service
kubectl rollout restart deployment/order-service

# Check rollout status
kubectl rollout status deployment/user-service
```

### Stop/Delete Kubernetes Deployment

```bash
# Delete specific resources
kubectl delete -f k8s/user-deployment.yaml
kubectl delete -f k8s/user-service.yaml
kubectl delete -f k8s/order-deployment.yaml
kubectl delete -f k8s/order-service.yaml

# Or delete all at once
kubectl delete -f k8s/

# Verify deletion
kubectl get all
```

## Service Communication

### Docker Compose
Services communicate using service names as hostnames:
- `order-service` calls `http://user-service:4001`
- Docker's internal DNS resolves service names to container IPs

### Kubernetes
Services communicate using Kubernetes Service DNS:
- `order-service` calls `http://user-service:4001`
- Kubernetes DNS resolves to the Service, which load balances across pod replicas
- Full DNS name: `user-service.default.svc.cluster.local` (short form `user-service` works within same namespace)

## Key Differences: Docker Compose vs Kubernetes

| Feature | Docker Compose | Kubernetes |
|---------|---------------|------------|
| **Orchestration** | Single host | Multi-node cluster |
| **Scaling** | Manual (`docker-compose up --scale`) | Declarative (`replicas: 2`) |
| **Load Balancing** | Basic round-robin | Advanced with health checks |
| **Self-healing** | Restart on failure | Automatic pod replacement |
| **Rolling Updates** | Manual | Built-in with zero downtime |
| **Production Ready** | Development/testing | Production-grade |

## Troubleshooting

### Docker Issues

```bash
# Container won't start
docker-compose logs service-name

# Network issues
docker network ls
docker network inspect microservices_default

# Clean slate
docker-compose down -v
docker system prune -a
```

### Kubernetes Issues

```bash
# Pod stuck in pending
kubectl describe pod <pod-name>

# Image pull errors (check imagePullPolicy)
kubectl get events --sort-by=.metadata.creationTimestamp

# Service not accessible
kubectl get endpoints user-service
kubectl get endpoints order-service

# Reset everything
kubectl delete -f k8s/
kubectl get all  # verify clean state
```

## Project Structure

```
.
├── docker-compose.yaml          # Orchestrates both services
├── k8s/
│   ├── user-deployment.yaml     # User service pods
│   ├── user-service.yaml        # User service networking
│   ├── order-deployment.yaml    # Order service pods
│   └── order-service.yaml       # Order service networking
├── user-service/
│   ├── Dockerfile               # Build instructions for user-service
│   ├── .env                     # Environment variables
│   └── src/                     # Source code
└── order-service/
    ├── Dockerfile               # Build instructions for order-service
    ├── .env                     # Environment variables
    └── src/                     # Source code
```

## Quick Start Commands

```bash
# Docker Compose (Development)
docker-compose up -d
docker-compose logs -f
curl http://localhost:4000/orders
docker-compose down

# Kubernetes (Production-like)
kubectl apply -f k8s/
kubectl get pods
kubectl port-forward service/order-service 4000:4000
curl http://localhost:4000/orders
kubectl delete -f k8s/
```







# Production Monorepo with Turborepo

A production-grade monorepo setup using Turborepo, npm workspaces, and shared packages for microservices architecture.

## Table of Contents
- [What is a Monorepo?](#what-is-a-monorepo)
- [How Monorepos Work](#how-monorepos-work)
- [Advantages Over Traditional Methods](#advantages-over-traditional-methods)
- [Architecture](#architecture)
- [Creating a Monorepo from Scratch](#creating-a-monorepo-from-scratch)
- [Setup](#setup)
- [Docker Setup](#docker-setup)
- [Kubernetes Setup](#kubernetes-setup)
- [Complete Workflow](#complete-workflow)

## What is a Monorepo?

A **monorepo** (monolithic repository) is a software development strategy where code for multiple projects, services, or packages is stored in a single Git repository.

### Simple Example

**Traditional Approach (Polyrepo):**
```
github.com/company/user-service     ← Separate repo
github.com/company/order-service    ← Separate repo
github.com/company/payment-service  ← Separate repo
```

**Monorepo Approach:**
```
github.com/company/microservices    ← One repo
├── apps/
│   ├── user-service/
│   ├── order-service/
│   └── payment-service/
└── packages/
    └── shared/                     ← Shared code
```

### Key Concepts

1. **Single Repository**: All code lives in one Git repo
2. **Multiple Projects**: Each service/app is independent but connected
3. **Shared Code**: Common utilities, types, and configs in shared packages
4. **Unified Versioning**: One commit can update multiple services atomically
5. **Workspace Management**: Tools like npm workspaces link packages together

## How Monorepos Work

### 1. Workspace Structure

```
monorepo/
├── package.json              ← Root: defines workspaces
├── node_modules/             ← Shared dependencies
│   └── @monorepo/shared/     ← Symlink to packages/shared
├── apps/                     ← Applications (services)
│   ├── user-service/
│   │   ├── package.json      ← Depends on @monorepo/shared
│   │   └── src/
│   └── order-service/
│       ├── package.json      ← Depends on @monorepo/shared
│       └── src/
└── packages/                 ← Shared libraries
    └── shared/
        ├── package.json      ← Published as @monorepo/shared
        └── src/
```

### 2. Dependency Linking

When you run `npm install` in the root:

```bash
# npm workspaces automatically:
# 1. Installs dependencies for all packages
# 2. Creates symlinks between internal packages
# 3. Hoists common dependencies to root node_modules

npm install
# Creates: node_modules/@monorepo/shared → ../../packages/shared
```

### 3. Build Pipeline

Turborepo orchestrates builds based on dependency graph:

```
packages/shared (build first)
    ↓
apps/user-service (depends on shared)
    ↓
apps/order-service (depends on shared)
```

```bash
npm run build
# Turborepo:
# 1. Analyzes dependencies
# 2. Builds packages in correct order
# 3. Caches results (only rebuilds what changed)
# 4. Runs tasks in parallel when possible
```

### 4. Code Sharing

**Before (Duplicate Code):**
```typescript
// user-service/src/types.ts
export interface User { id: string; name: string; }

// order-service/src/types.ts
export interface User { id: string; name: string; }  // Duplicate!
```

**After (Shared Package):**
```typescript
// packages/shared/src/types.ts
export interface User { id: string; name: string; }

// user-service/src/controller.ts
import { User } from '@monorepo/shared';  // ✅ Single source of truth

// order-service/src/controller.ts
import { User } from '@monorepo/shared';  // ✅ Same types
```

## Advantages Over Traditional Methods

### Monorepo vs Polyrepo (Multiple Repositories)

| Feature | Monorepo | Polyrepo |
|---------|----------|----------|
| **Code Sharing** | Easy - import from shared packages | Hard - publish to npm or copy/paste |
| **Atomic Changes** | One commit updates all services | Multiple PRs across repos |
| **Refactoring** | Change interface + all usages together | Update each repo separately |
| **Dependency Management** | Centralized, consistent versions | Each repo manages independently |
| **CI/CD** | Single pipeline, test everything | Separate pipelines per repo |
| **Onboarding** | Clone once, see everything | Clone multiple repos |
| **Code Discovery** | Search across all code | Search each repo separately |
| **Version Drift** | Prevented by shared packages | Common problem |

### Real-World Example: Updating a Shared Type

**Polyrepo Approach:**
```bash
# 1. Update shared library repo
cd shared-library
# Edit User interface
git commit -m "Add phone field to User"
npm version patch
npm publish

# 2. Update user-service repo
cd ../user-service
npm install shared-library@latest
# Update code to use new field
git commit -m "Use new User.phone field"

# 3. Update order-service repo
cd ../order-service
npm install shared-library@latest
# Update code to use new field
git commit -m "Use new User.phone field"

# Result: 3 separate PRs, 3 deployments, potential version mismatches
```

**Monorepo Approach:**
```bash
cd monorepo

# 1. Update shared package
vim packages/shared/src/types.ts
# Add phone field to User interface

# 2. Update all services in same commit
vim apps/user-service/src/controller.ts
vim apps/order-service/src/controller.ts

# 3. Commit everything atomically
git commit -m "Add phone field to User across all services"

# Result: 1 PR, atomic change, no version drift
```

### Key Advantages

#### 1. **Atomic Changes**
```bash
# One commit can update:
# - Shared types
# - User service using those types
# - Order service using those types
# - Tests for both services
# All guaranteed to be in sync!
```

#### 2. **Code Reuse**
```typescript
// Shared utilities used by all services
import { 
  createHttpClient,    // HTTP client config
  User, Order,         // Common types
  generateId,          // Utility functions
  formatError          // Error handling
} from '@monorepo/shared';
```

#### 3. **Consistent Tooling**
```json
// Root package.json - applies to all services
{
  "devDependencies": {
    "typescript": "^5.3.0",    // Same version everywhere
    "prettier": "^3.0.0",      // Same formatting
    "eslint": "^8.0.0"         // Same linting rules
  }
}
```

#### 4. **Simplified CI/CD**
```yaml
# Single GitHub Actions workflow
- name: Build and Test
  run: |
    npm install
    npm run build    # Builds all services
    npm run test     # Tests all services
    npm run lint     # Lints all services
```

#### 5. **Better Refactoring**
```bash
# Rename a function across all services
# IDE can find and update all usages in one go
# TypeScript catches any missed updates
```

#### 6. **Faster Development**
```bash
# Turborepo caching
npm run build
# ✓ packages/shared: cached (not changed)
# ✓ apps/user-service: cached (not changed)
# ⚡ apps/order-service: built (changed)

# Only rebuilds what changed!
```

### When to Use Monorepo

**Good Fit:**
- Microservices that share code/types
- Multiple apps with common components
- Teams working on related projects
- Need for atomic cross-service changes
- Want consistent tooling/dependencies

**Not Ideal:**
- Completely unrelated projects
- Different tech stacks (Python + Node + Go)
- Very large codebases (millions of lines)
- Teams with strict separation requirements

### Companies Using Monorepos

- **Google**: Single monorepo with billions of lines of code
- **Facebook/Meta**: React, React Native, Jest all in one repo
- **Microsoft**: Windows, Office components
- **Uber**: Microservices platform
- **Twitter**: Backend services
- **Airbnb**: Frontend and backend services

### Monorepo Tools Comparison

| Tool | Best For | Key Features |
|------|----------|--------------|
| **Turborepo** | JavaScript/TypeScript | Fast caching, simple config |
| **Nx** | Enterprise apps | Advanced features, plugins |
| **Lerna** | npm packages | Publishing, versioning |
| **Bazel** | Large scale (Google) | Language-agnostic, powerful |
| **Rush** | Microsoft projects | Strict dependency management |

This project uses **Turborepo** because it's:
- Fast and simple
- Great for TypeScript microservices
- Excellent caching
- Easy to learn

## Architecture

```
monorepo/
├── apps/                      # Applications
│   ├── user-service/         # User microservice
│   └── order-service/        # Order microservice
├── packages/                  # Shared packages
│   └── shared/               # Common utilities, types, HTTP client
├── k8s/                      # Kubernetes manifests
├── turbo.json                # Turborepo pipeline config
└── package.json              # Root workspace config
```

## Key Features

### Turborepo Benefits
- **Smart caching**: Builds are cached and only rebuilt when dependencies change
- **Parallel execution**: Tasks run in parallel across workspaces
- **Dependency graph**: Automatically builds packages in correct order
- **Remote caching**: Share build cache across team (optional)

### Shared Package
The `@monorepo/shared` package contains:
- Common TypeScript types (User, Order, ApiResponse)
- HTTP client utilities
- Shared helper functions
- Centralized configuration

Both services import from `@monorepo/shared` instead of duplicating code.

## Creating a Monorepo from Scratch

### Step 1: Initialize Root Package

```bash
# Create project directory
mkdir my-monorepo
cd my-monorepo

# Initialize root package.json
npm init -y
```

### Step 2: Configure Workspaces

Edit `package.json`:
```json
{
  "name": "my-monorepo",
  "private": true,
  "workspaces": [
    "apps/*",
    "packages/*"
  ]
}
```

### Step 3: Install Turborepo

```bash
npm install turbo --save-dev
```

### Step 4: Create Turbo Config

Create `turbo.json`:
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

**Note:** Turbo 2.0+ uses `tasks` instead of `pipeline`. If you see an error about `pipeline`, rename it to `tasks`.

### Step 5: Create Shared Package

```bash
# Create shared package structure
mkdir -p packages/shared/src
cd packages/shared

# Initialize package
npm init -y
```

Edit `packages/shared/package.json`:
```json
{
  "name": "@monorepo/shared",
  "version": "1.0.0",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "scripts": {
    "build": "tsc",
    "dev": "tsc --watch"
  }
}
```

Create `packages/shared/tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "declaration": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true
  }
}
```

Create `packages/shared/src/index.ts`:
```typescript
export interface User {
  id: string;
  name: string;
  email: string;
}
```

### Step 6: Create First Service

```bash
# From monorepo root
mkdir -p apps/user-service/src
cd apps/user-service

# Initialize service
npm init -y
```

Edit `apps/user-service/package.json`:
```json
{
  "name": "@monorepo/user-service",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "build": "tsc",
    "dev": "ts-node src/server.ts",
    "start": "node dist/server.js"
  },
  "dependencies": {
    "@monorepo/shared": "*",
    "express": "^4.18.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.0",
    "typescript": "^5.3.0",
    "ts-node": "^10.9.0"
  }
}
```

### Step 7: Install All Dependencies

```bash
# From monorepo root
cd ../..
npm install
```

This installs dependencies for all workspaces and links them together.

### Step 8: Build Everything

```bash
npm run build
```

Turborepo builds packages in dependency order (shared first, then services).

### Step 9: Add Docker Support

Create `apps/user-service/Dockerfile`:
```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json turbo.json ./
COPY packages/shared ./packages/shared
COPY apps/user-service ./apps/user-service
RUN npm install
RUN npm run build -- --filter=@monorepo/user-service

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/packages/shared/dist ./packages/shared/dist
COPY --from=builder /app/apps/user-service/dist ./apps/user-service/dist
COPY package*.json ./
RUN npm install --only=production --workspaces
WORKDIR /app/apps/user-service
EXPOSE 4001
CMD ["node", "dist/server.js"]
```

### Step 10: Add Docker Compose

Create `docker-compose.yaml`:
```yaml
version: "3.9"
services:
  user-service:
    build:
      context: .
      dockerfile: apps/user-service/Dockerfile
    ports:
      - "4001:4001"
```

### Step 11: Add Kubernetes Manifests

Create `k8s/user-deployment.yaml` and `k8s/user-service.yaml` (see examples in this repo).

## Setup

### Install Dependencies

```bash
cd monorepo
npm install
```

This installs dependencies for all workspaces (root, apps, packages).

### Build All Packages

```bash
# Build everything (shared package + both services)
npm run build

# Turborepo builds in correct order:
# 1. packages/shared
# 2. apps/user-service
# 3. apps/order-service
```

**Important:** Always build after installing dependencies. The shared package must be compiled before services can import from it.

**Common Build Issues:**

If you see `Cannot find module '@monorepo/shared'`:
```bash
# Solution: Build the shared package first
npm run build

# Or build just the shared package
npx turbo build --filter=@monorepo/shared

# Then reload your IDE (VS Code: Cmd+Shift+P → "Developer: Reload Window")
```

**Note:** Don't use `npm run build --filter` - npm doesn't support the `--filter` flag. Use `npx turbo build --filter` instead.

### Development Mode

```bash
# Run all services in dev mode
npm run dev

# Or run specific service
npm run dev --filter=@monorepo/user-service
npm run dev --filter=@monorepo/order-service
```

## Docker Setup

### Build Images

```bash
# Build all services
docker-compose build

# Or build individually
docker build -t monorepo/user-service:1.0 -f apps/user-service/Dockerfile .
docker build -t monorepo/order-service:1.0 -f apps/order-service/Dockerfile .
```

Note: Dockerfiles build from monorepo root to access shared packages.

### Run with Docker Compose

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Test Services

```bash
# Test user-service
curl http://localhost:4001/users

# Test order-service
curl http://localhost:4000/orders

# Create order (calls user-service internally)
curl -X POST http://localhost:4000/orders \
  -H "Content-Type: application/json" \
  -d '{"userId":"1","product":"Laptop","quantity":1,"total":999}'
```

## Kubernetes Setup

### Build Images

```bash
# Build from monorepo root
docker build -t monorepo/user-service:1.0 -f apps/user-service/Dockerfile .
docker build -t monorepo/order-service:1.0 -f apps/order-service/Dockerfile .
```

### Deploy to Kubernetes

```bash
# Deploy all services
kubectl apply -f k8s/

# Check status
kubectl get deployments
kubectl get pods
kubectl get services
```

### Test in Kubernetes

```bash
# Port-forward to access services
kubectl port-forward service/user-service 4001:4001
kubectl port-forward service/order-service 4000:4000

# Test endpoints
curl http://localhost:4001/users
curl http://localhost:4000/orders
```

### Scale Services

```bash
kubectl scale deployment user-service --replicas=3
kubectl scale deployment order-service --replicas=5
```

### Clean Up

```bash
kubectl delete -f k8s/
```

## Complete Workflow

### From Zero to Running Services

#### 1. Clone and Setup
```bash
# Clone the repository
git clone <repo-url>
cd monorepo

# Install all dependencies
npm install

# Build all packages
npm run build
```

#### 2. Local Development
```bash
# Run all services in dev mode
npm run dev

# Or run specific service
npm run dev --filter=@monorepo/user-service

# Test locally
curl http://localhost:4001/users
curl http://localhost:4000/orders
```

#### 3. Docker Development
```bash
# Build Docker images
docker-compose build

# Start containers
docker-compose up -d

# View logs
docker-compose logs -f

# Test services
curl http://localhost:4001/users
curl http://localhost:4000/orders

# Stop containers
docker-compose down
```

#### 4. Kubernetes Deployment
```bash
# Build images for Kubernetes
docker build -t monorepo/user-service:1.0 -f apps/user-service/Dockerfile .
docker build -t monorepo/order-service:1.0 -f apps/order-service/Dockerfile .

# Verify images
docker images | grep monorepo

# Deploy to Kubernetes
kubectl apply -f k8s/

# Check deployment status
kubectl get all

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app=user-service --timeout=60s
kubectl wait --for=condition=ready pod -l app=order-service --timeout=60s

# Port-forward to access services
kubectl port-forward service/user-service 4001:4001 &
kubectl port-forward service/order-service 4000:4000 &

# Test services
curl http://localhost:4001/users
curl http://localhost:4000/orders

# View logs
kubectl logs -l app=user-service --tail=50
kubectl logs -l app=order-service --tail=50

# Scale services
kubectl scale deployment user-service --replicas=3
kubectl scale deployment order-service --replicas=5

# Check scaling
kubectl get pods -w

# Clean up
kubectl delete -f k8s/
```

### Making Changes to Shared Package

```bash
# 1. Edit shared package
vim packages/shared/src/types.ts

# 2. Rebuild shared package
npm run build --filter=@monorepo/shared

# 3. Rebuild dependent services (automatic with Turborepo)
npm run build

# 4. Rebuild Docker images
docker-compose build

# 5. Restart containers
docker-compose up -d

# Or for Kubernetes
docker build -t monorepo/user-service:1.0 -f apps/user-service/Dockerfile .
docker build -t monorepo/order-service:1.0 -f apps/order-service/Dockerfile .
kubectl rollout restart deployment/user-service
kubectl rollout restart deployment/order-service
```

### Adding a New Service

```bash
# 1. Create service directory
mkdir -p apps/payment-service/src

# 2. Initialize package
cd apps/payment-service
npm init -y

# 3. Update package.json
# Set name to "@monorepo/payment-service"
# Add "@monorepo/shared": "*" to dependencies

# 4. Create source files
# src/server.ts, src/routes/, src/controllers/, etc.

# 5. Create tsconfig.json
# Extend from shared package config

# 6. Install dependencies (from root)
cd ../..
npm install

# 7. Build new service
npm run build --filter=@monorepo/payment-service

# 8. Create Dockerfile
# apps/payment-service/Dockerfile

# 9. Add to docker-compose.yaml
# Add payment-service configuration

# 10. Create Kubernetes manifests
# k8s/payment-deployment.yaml
# k8s/payment-service.yaml
```

### Image Management

```bash
# List all images
docker images

# Remove specific image
docker rmi monorepo/user-service:1.0

# Remove all monorepo images
docker images | grep monorepo | awk '{print $3}' | xargs docker rmi

# Build with different tag
docker build -t monorepo/user-service:2.0 -f apps/user-service/Dockerfile .

# Tag for registry
docker tag monorepo/user-service:1.0 myregistry.com/user-service:1.0

# Push to registry
docker push myregistry.com/user-service:1.0

# Pull from registry
docker pull myregistry.com/user-service:1.0
```

### Container Management

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop specific container
docker stop user-service

# Start stopped container
docker start user-service

# Restart container
docker restart user-service

# Remove container
docker rm user-service

# Remove all stopped containers
docker container prune

# View container logs
docker logs user-service
docker logs -f user-service --tail=100

# Execute command in container
docker exec -it user-service sh
docker exec user-service ls -la

# Inspect container
docker inspect user-service

# View container stats
docker stats user-service
```

### Kubernetes Deployment Management

```bash
# View deployment details
kubectl describe deployment user-service

# View deployment history
kubectl rollout history deployment/user-service

# Update deployment (after rebuilding image)
kubectl rollout restart deployment/user-service

# Check rollout status
kubectl rollout status deployment/user-service

# Rollback to previous version
kubectl rollout undo deployment/user-service

# Rollback to specific revision
kubectl rollout undo deployment/user-service --to-revision=2

# Pause rollout
kubectl rollout pause deployment/user-service

# Resume rollout
kubectl rollout resume deployment/user-service
```

### Kubernetes Pod Management

```bash
# List pods
kubectl get pods

# List pods with more details
kubectl get pods -o wide

# Describe specific pod
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>
kubectl logs -f <pod-name>
kubectl logs <pod-name> --previous  # Previous container logs

# Execute command in pod
kubectl exec -it <pod-name> -- sh
kubectl exec <pod-name> -- ls -la

# Delete pod (will be recreated by deployment)
kubectl delete pod <pod-name>

# Get pods by label
kubectl get pods -l app=user-service
```

### Kubernetes Service Management

```bash
# List services
kubectl get services
kubectl get svc

# Describe service
kubectl describe service user-service

# View service endpoints
kubectl get endpoints user-service

# Port-forward to service
kubectl port-forward service/user-service 4001:4001

# Port-forward to specific pod
kubectl port-forward <pod-name> 4001:4001

# Test service from within cluster
kubectl run test-pod --rm -it --image=alpine -- sh
# Inside pod: wget -qO- http://user-service:4001/users
```

### Testing Service Communication

```bash
# Test from outside cluster (port-forward first)
kubectl port-forward service/order-service 4000:4000 &
curl http://localhost:4000/orders

# Test internal communication
kubectl exec -it <order-service-pod> -- sh
# Inside pod:
wget -qO- http://user-service:4001/users
curl http://user-service:4001/users

# Create test order (tests order-service -> user-service communication)
curl -X POST http://localhost:4000/orders \
  -H "Content-Type: application/json" \
  -d '{"userId":"1","product":"Laptop","quantity":1,"total":999}'
```

### Debugging

```bash
# Check if images exist
docker images | grep monorepo

# Check if pods are running
kubectl get pods

# Check pod events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check pod logs for errors
kubectl logs -l app=user-service --tail=100

# Check service endpoints
kubectl get endpoints

# Describe failing pod
kubectl describe pod <pod-name>

# Check resource usage
kubectl top nodes
kubectl top pods

# Verify environment variables
kubectl exec <pod-name> -- env

# Test DNS resolution
kubectl exec <pod-name> -- nslookup user-service
```

### Clean Up Everything

```bash
# Stop and remove Docker containers
docker-compose down -v

# Remove Docker images
docker rmi monorepo/user-service:1.0
docker rmi monorepo/order-service:1.0

# Delete Kubernetes resources
kubectl delete -f k8s/

# Verify cleanup
docker ps -a
docker images
kubectl get all

# Clean build artifacts
npm run clean
rm -rf node_modules apps/*/node_modules packages/*/node_modules
rm -rf .turbo apps/*/.turbo packages/*/.turbo
```

## Turborepo Commands

### Build Specific Service

```bash
# Build only order-service and its dependencies
npm run build -- --filter=@monorepo/order-service

# This automatically builds @monorepo/shared first
```

### Run Tasks in Parallel

```bash
# Lint all packages
npm run lint

# Test all packages
npm run test
```

### Clear Cache

```bash
# Clear Turborepo cache
rm -rf .turbo

# Clean all build outputs
npm run clean
```

## Workspace Management

### Add New Package

```bash
# Create new shared package
mkdir -p packages/new-package
cd packages/new-package
npm init -y

# Update name to @monorepo/new-package
# Add to workspaces in root package.json (already configured with packages/*)
```

### Add New Service

```bash
# Create new service
mkdir -p apps/new-service
cd apps/new-service
npm init -y

# Update name to @monorepo/new-service
# Add to workspaces in root package.json (already configured with apps/*)
```

### Install Dependencies

```bash
# Install in specific workspace
npm install express --workspace=@monorepo/user-service

# Install in all workspaces
npm install typescript --workspaces

# Install in root
npm install turbo --save-dev
```

## Production vs Simple Monorepo

### Simple Monorepo (your original setup)
- Multiple services in one repo
- No build orchestration
- Duplicate code between services
- Manual dependency management

### Production Monorepo (this setup)
- **Turborepo**: Smart caching and parallel builds
- **Shared packages**: Reusable code across services
- **Workspace management**: Centralized dependency management
- **Type safety**: Shared TypeScript types
- **Optimized builds**: Only rebuild what changed
- **Scalable**: Easy to add new services/packages

## Key Differences

### Code Sharing
```typescript
// Before: Duplicate httpClient in each service
// order-service/src/utils/httpClient.ts
// user-service/src/utils/httpClient.ts

// After: Import from shared package
import { createHttpClient, User } from '@monorepo/shared';
```

### Build Optimization
```bash
# Before: Rebuild everything every time
docker build ./user-service
docker build ./order-service

# After: Turborepo caches unchanged packages
npm run build  # Only rebuilds what changed
```

### Type Safety
```typescript
// Shared types ensure consistency
import { User, Order, ApiResponse } from '@monorepo/shared';

// Both services use same types - no drift
```

## Troubleshooting

### Cannot find module '@monorepo/shared'

**Cause:** The shared package hasn't been built yet, so TypeScript can't find the type declarations.

**Solution:**
```bash
cd monorepo
npm install
npm run build

# Reload your IDE
# VS Code: Cmd+Shift+P → "Developer: Reload Window"
```

**Verify the fix:**
```bash
# Check if shared package is built
ls -la packages/shared/dist/
# Should see: index.js, index.d.ts, types.d.ts, etc.

# Check if workspace is linked
ls -la node_modules/@monorepo/shared
# Should be a symlink to ../../packages/shared
```

### Turbo Error: "Found `pipeline` field instead of `tasks`"

**Cause:** Turbo 2.0+ renamed `pipeline` to `tasks` in turbo.json.

**Solution:**
```bash
# Edit turbo.json and change "pipeline" to "tasks"
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {  // Changed from "pipeline"
    "build": { ... }
  }
}
```

### npm warn Unknown cli config "--filter"

**Cause:** The `--filter` flag is a Turbo feature, not an npm feature.

**Wrong:**
```bash
npm run build --filter=@monorepo/shared  # ❌ Doesn't work
```

**Correct:**
```bash
npm run build                             # ✅ Builds everything
npx turbo build --filter=@monorepo/shared  # ✅ Builds specific package
```

### Workspace Not Found
```bash
# Reinstall dependencies
rm -rf node_modules apps/*/node_modules packages/*/node_modules
npm install
```

### Build Errors
```bash
# Clean and rebuild
npm run clean
npm run build
```

### Docker Build Issues
```bash
# Ensure building from monorepo root
docker build -f apps/user-service/Dockerfile .
# NOT: docker build apps/user-service/
```

## Next Steps

- Add testing framework (Jest, Vitest)
- Set up CI/CD pipeline with Turborepo caching
- Add remote caching for team collaboration
- Implement shared ESLint/Prettier configs
- Add more shared packages (database, auth, logging)


---

# Kubernetes Concepts Explained

This section explains the key Kubernetes concepts discussed in our chat, specifically in the context of running microservices on your laptop.

## Cluster, Node, Pod Hierarchy

### What is a Cluster?
A **cluster** is your entire Kubernetes environment - think of it as your "data center". It's the master container that manages everything.

### What is a Node?
**Nodes** are physical or virtual machines that make up your cluster. Each node runs:
- **kubelet** (communicates with the cluster)
- **Container runtime** (Docker/containerd)
- **kube-proxy** (handles networking)

### What is a Pod?
**Pods** are the smallest deployable unit in Kubernetes. A pod wraps one or more containers that:
- Share the same network (IP address)
- Share storage volumes
- Live and die together

Most pods contain just one container, but they can have "sidecar" containers for logging, monitoring, etc.

### How They Work Together

```
Cluster
├── Node 1
│   ├── Pod A (user-service container)
│   └── Pod B (database container)
├── Node 2
│   ├── Pod C (order-service container)
│   └── Pod D (user-service container - replica)
└── Node 3
    └── Pod E (monitoring container)
```

## Your Laptop Setup

When running Kubernetes on your laptop, you have:

### 1 Cluster = Your entire Kubernetes environment
This is managed by whatever Kubernetes distribution you're running:
- Docker Desktop Kubernetes
- minikube 
- kind
- k3s

### 1 Node = Your laptop
Your laptop acts as the single worker node that runs all the pods.

You can verify this by running:
```bash
kubectl get nodes
```

### Your Setup Breakdown:
```
Cluster (your Kubernetes environment)
└── Node (your laptop)
    ├── user-service pod #1
    ├── user-service pod #2
    ├── order-service pod #1
    └── order-service pod #2
```

### Pod Distribution on Your Laptop

When you run `kubectl apply -f k8s/`, you'll get:

**4 total pods:**
- 2 user-service pods (replicas: 2)
- 2 order-service pods (replicas: 2)

Since you only have **one node** (your laptop), all 4 pods will run on that same machine:

```
Your Laptop (Single Node)
├── user-service pod #1
├── user-service pod #2  
├── order-service pod #1
└── order-service pod #2
```

### Resource Sharing

All pods share your laptop's:
- **CPU cores** - Each pod gets a slice of processing time
- **RAM** - Memory is divided between the pods
- **Network** - All pods use your laptop's network interface
- **Storage** - Disk space is shared

### Containers in Pods

Each pod in your setup has **exactly 1 container**:

```
Your Laptop (1 Node)
├── user-service pod #1
│   └── 1 container (kkiiru/user-service:1.0)
├── user-service pod #2  
│   └── 1 container (kkiiru/user-service:1.0)
├── order-service pod #1
│   └── 1 container (kkiiru/order-service:1.0)
└── order-service pod #2
    └── 1 container (kkiiru/order-service:1.0)
```

**Total: 4 pods, 4 containers**

## Service Types Explained

### ClusterIP (Default - your user-service)
**What it does:** Creates an internal-only IP address within your Kubernetes cluster

**On your laptop:**
- Only accessible from inside the cluster (pod-to-pod communication)
- Your order-service can reach user-service at `user-service:4001`
- You **cannot** access it from your browser or curl from your terminal
- Perfect for internal microservice communication

### NodePort (your order-service)
**What it does:** Exposes the service on your laptop's IP at a random high port (30000-32767)

**On your laptop:**
- Accessible from your browser at `localhost:30XXX` (Kubernetes picks the port)
- Also accessible at your laptop's IP: `192.168.1.100:30XXX`
- Great for development - you can test your API directly
- Check the assigned port with: `kubectl get svc order-service`

### LoadBalancer
**What it does:** Requests an external load balancer from your cloud provider

**On your laptop:**
- **Docker Desktop:** Creates a LoadBalancer that works like NodePort but on standard ports
- **minikube:** Shows "pending" unless you run `minikube tunnel`
- **kind:** Doesn't work without additional setup
- Basically becomes NodePort in most local setups

### Your Current Setup
```
Browser/Postman → localhost:30XXX → order-service (NodePort)
                                        ↓
order-service pod → user-service:4001 → user-service (ClusterIP)
```

You can hit your order-service from outside, but user-service stays internal - which is exactly what you want for a microservice architecture!

## What user-service.yaml Does

The `user-service.yaml` file creates a **Service** - it's the networking layer that makes your user-service pods accessible to other services.

### What it does:

**1. Creates a stable network endpoint:**
- Gives your user-service a permanent address: `user-service:4001`
- This address works even when pods get created/destroyed/moved

**2. Load balances traffic:**
- Routes incoming requests between your 2 user-service pod replicas
- If one pod is busy/unhealthy, traffic goes to the other

**3. Service discovery:**
- Other services (like order-service) can find user-service by name
- No need to know specific pod IP addresses

### The Flow:

```
order-service container
    ↓
calls: http://user-service:4001/api/users/1
    ↓
user-service.yaml (Service) receives the request
    ↓
Routes to one of: user-service pod #1 OR user-service pod #2
    ↓
Pod processes the request and returns user data
```

### Without this Service:
- order-service would need to know exact pod IP addresses
- If a pod restarts, its IP changes and everything breaks
- No load balancing between replicas

### With this Service:
- order-service just calls `user-service:4001` 
- Kubernetes handles all the routing magic
- Works reliably even as pods come and go

Think of it as a "phone book entry" - other services look up "user-service" and get connected to a healthy pod automatically.

## Port Configuration Explained

### The Two Ports in Service Configuration

```yaml
ports:
  # Port exposed by the service (cluster-internal)
  - port: 4001
    # Port on the pod where traffic is forwarded
    targetPort: 4001
```

### port: 4001 (Service Port)
- **What it is:** The port that OTHER services use to talk to this service
- **Who uses it:** order-service calls `user-service:4001`
- **Where it lives:** On the Service (the load balancer)

### targetPort: 4001 (Container Port)  
- **What it is:** The actual port your application is listening on inside the container
- **Who uses it:** Your Express.js app: `app.listen(4001)`
- **Where it lives:** Inside the pod/container

### The Traffic Flow:

```
order-service makes request
    ↓
http://user-service:4001  ← Service port (what others call)
    ↓
Service forwards to pod
    ↓  
Pod receives on port 4001  ← targetPort (where app listens)
```

### Why Two Ports?

They can be **different**! For example:

```yaml
ports:
  - port: 80          # Other services call user-service:80
    targetPort: 4001  # But your app still listens on 4001
```

This lets you:
- Expose a "standard" port (like 80 for HTTP) externally
- Keep your app running on whatever port it wants internally
- Change external ports without rebuilding your container

### In Your Case:
Both are 4001, so it's a straight pass-through. But the Service still acts as the load balancer and stable endpoint between the caller and your pods.

## Is This Really a Microservice?

**Yes, this IS a real microservice architecture!** Here's why:

### ✅ True Microservice Characteristics

**1. Separate Business Domains:**
- **user-service**: Manages user data (`/api/users/:id`)
- **order-service**: Manages orders (`/api/orders/:orderId`)

**2. Independent Deployments:**
- Each has its own Docker container
- Separate package.json files
- Can be deployed/scaled independently

**3. Service-to-Service Communication:**
- order-service calls user-service via HTTP: `${env.USER_SERVICE_URL}/api/users/${id}`
- Uses proper service discovery (Kubernetes DNS)

**4. Data Isolation:**
- user-service has its own repository layer
- Each service owns its data domain

**5. Technology Independence:**
- Both use Express/TypeScript, but they could use different stacks
- Independent dependency management

### The Architecture Flow
```
Client → order-service:4000/api/orders/123
         ↓
order-service → user-service:4001/api/users/1 (internal call)
         ↓
Returns: { orderId: "123", product: "Laptop", user: {...} }
```

### Running on Your Laptop ≠ Not Microservices

The fact that it's on your laptop doesn't make it less of a microservice architecture. You're just running a distributed system locally. In production, these would typically run on separate machines/containers across a cluster.

This is actually a great example of microservices done right - clear separation of concerns, proper inter-service communication, and independent deployability.

## Key Takeaways

1. **One cluster, one node** - Your laptop runs the entire Kubernetes environment
2. **Four pods, four containers** - Each service has 2 replicas, each pod has 1 container
3. **Services provide networking** - They create stable endpoints and load balance traffic
4. **Port mapping** - Service port (what others call) vs targetPort (where app listens)
5. **True microservices** - Separate domains, independent deployment, proper communication
6. **Local development** - Running distributed systems locally is perfectly valid

The beauty is that your Kubernetes manifests work exactly the same way in both local and production environments. When you're ready to deploy to production, you just point kubectl at a different cluster and run the same `kubectl apply` commands.

## Advanced Kubernetes Concepts

### Service Names and DNS Resolution

The service name is defined in the **Service YAML file** in the `metadata.name` field:

```yaml
# user-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service    # ← THIS IS THE SERVICE NAME
spec:
  selector:
    app: user-service
  ports:
    - port: 4001
      targetPort: 4001
```

Once deployed, Kubernetes automatically creates DNS entries:
- `user-service` → resolves to `10.96.39.99` (the ClusterIP)
- `order-service` → resolves to `10.107.220.144` (the ClusterIP)

#### How Service Names Are Used

**1. In Your Code:**
```typescript
// order-service calls user-service by name
const response = await httpClient.get<User>(
  `${env.USER_SERVICE_URL}/api/users/${id}`
);
// Where USER_SERVICE_URL = "http://user-service:4001"
//                                   ^^^^^^^^^^^^
//                                   Service name from YAML
```

**2. In Environment Variables:**
```yaml
# k8s/order-deployment.yaml
env:
  - name: USER_SERVICE_URL
    value: "http://user-service:4001"
#                  ^^^^^^^^^^^^
#                  Service name from user-service.yaml
```

**3. In kubectl Commands:**
```bash
kubectl get svc user-service    # Uses the service name
kubectl get svc order-service   # Uses the service name
```

#### Full DNS Names
The complete DNS name is actually:
```
<service-name>.<namespace>.svc.cluster.local
```

So:
- Short form: `user-service` (works within same namespace)
- Full form: `user-service.default.svc.cluster.local`

### Understanding Cluster IPs

You have **1 cluster** but **multiple Cluster IPs**. Each Service gets its own internal IP address:

```bash
kubectl get svc
```

```
NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
order-service   NodePort   10.107.220.144   <none>        4000:30754/TCP   121m
user-service    ClusterIP  10.96.39.99      <none>        4001/TCP         121m
```

**Why separate IPs?**
- Each service needs its own endpoint for routing
- Load balancing - each IP routes to different sets of pods
- Service isolation - traffic to each service is handled separately

Think of it like having:
```
Building: Kubernetes Cluster (1 cluster)
├── Sales Dept: 10.107.220.144 (order-service)
└── HR Dept: 10.96.39.99 (user-service)
```

### Service-to-Service Communication

Your services communicate through **Kubernetes internal DNS**:

#### 1. Environment Variable Configuration
```yaml
# order-deployment.yaml
env:
  - name: USER_SERVICE_URL
    value: "http://user-service:4001"
```

#### 2. Code Implementation
```typescript
// order-service/src/services/user.service.ts
export const getUserById = async (id: string): Promise<User> => {
  const response = await httpClient.get<User>(
    `${env.USER_SERVICE_URL}/api/users/${id}`
  );
  return response.data;
};
```

#### 3. Communication Flow
```
Client Request
    ↓
http://localhost:30754/api/orders/123
    ↓
order-service pod receives request
    ↓
order-service calls: http://user-service:4001/api/users/1
    ↓
Kubernetes DNS resolves "user-service" to ClusterIP: 10.96.39.99
    ↓
Traffic routes to user-service pod
    ↓
user-service pod processes request and returns user data
    ↓
order-service receives response and combines with order data
    ↓
Final response sent back to client
```

### Selectors and Labels

The **selector** is how the Service finds which pods to send traffic to.

#### Service Selector
```yaml
# user-service.yaml
spec:
  selector:
    app: user-service    # ← SERVICE LOOKS FOR THIS LABEL
  ports:
    - port: 4001
      targetPort: 4001
```

#### Pod Labels
```yaml
# user-deployment.yaml
template:
  metadata:
    labels:
      app: user-service    # ← PODS GET THIS LABEL
```

#### The Matching Process
```
Service Selector: app=user-service
    ↓
Kubernetes searches for pods with label: app=user-service
    ↓
Finds: user-service pod #1, user-service pod #2
    ↓
Routes traffic to these pods
```

#### Visual Representation
```
Service: user-service
├── selector: app=user-service
└── Routes traffic to:
    ├── Pod #1 (labels: app=user-service) ✅ MATCH
    ├── Pod #2 (labels: app=user-service) ✅ MATCH
    └── Pod #3 (labels: app=order-service) ❌ NO MATCH
```

#### Verify Label Matching
```bash
# See which pods have the label
kubectl get pods -l app=user-service

# See all pod labels
kubectl get pods --show-labels

# See service endpoints (which pods it routes to)
kubectl get endpoints user-service
```

#### What If Labels Don't Match?
If you had a mismatch:
```yaml
# Service selector
selector:
  app: user-service

# But pod labels were
labels:
  app: wrong-name    # ❌ MISMATCH
```

**Result:** Service would have **no endpoints** and traffic would fail:
```bash
kubectl get endpoints user-service
# NAME           ENDPOINTS   AGE
# user-service   <none>      5m    ← No pods found!
```

### Multi-Container Pods

If you had 2 containers in one pod, they would share everything:

#### Example Multi-Container Pod
```yaml
spec:
  containers:
    # Main application container
    - name: user-service
      image: kkiiru/user-service:1.0
      ports:
        - containerPort: 4001
    
    # Sidecar container (logging agent)
    - name: log-collector
      image: fluent/fluent-bit:latest
      volumeMounts:
        - name: app-logs
          mountPath: /var/log
```

#### What They Share

**1. Same Network (Same IP):**
```
Pod IP: 10.244.1.5
├── user-service container → listens on :4001
└── log-collector container → could listen on :8080
```

Both containers can reach each other via `localhost`:
```bash
# Inside user-service container
curl http://localhost:8080  # Reaches log-collector

# Inside log-collector container  
curl http://localhost:4001  # Reaches user-service
```

**2. Shared Storage Volumes:**
```
Pod Storage
├── /var/log (shared volume)
│   ├── user-service writes logs here
│   └── log-collector reads logs from here
```

**3. Same Lifecycle:**
- Both containers start together
- If pod dies, both containers die
- If pod restarts, both containers restart
- They're scheduled on the same node

#### Multi-Container vs Separate Pods

| Aspect | 2 Containers in 1 Pod | 2 Separate Pods |
|--------|----------------------|-----------------|
| **IP Address** | Share same IP | Different IPs |
| **Communication** | `localhost:port` | `service-name:port` |
| **Scaling** | Scale together | Scale independently |
| **Failure** | Fail together | Fail independently |
| **Resources** | Share CPU/memory limits | Separate limits |
| **Use Case** | Tightly coupled helpers | Independent services |

#### When to Use Multi-Container Pods

**Good for:**
- Logging sidecars
- Monitoring agents  
- SSL terminators
- Data processors that work with main app

**Bad for:**
- Independent microservices (like user-service + order-service)
- Services that scale differently
- Services with different lifecycles

Your current setup (separate pods) is perfect for microservices!

### NodePort Access

Your NodePort service exposes the order-service externally:

```bash
kubectl get svc order-service
```

```
NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
order-service   NodePort   10.107.220.144   <none>        4000:30754/TCP   121m
```

#### How to Access

**From your laptop:**
```bash
# Using localhost (easiest)
curl http://localhost:30754/api/orders/123

# Using your laptop's IP
curl http://192.168.1.100:30754/api/orders/123  # Replace with your actual IP
```

**From another device on same network:**
```bash
# From your phone, another laptop, etc.
curl http://192.168.1.100:30754/api/orders/123
```

#### Find Your Node IP
```bash
kubectl get nodes -o wide
```

This shows your laptop's IP address in the `INTERNAL-IP` column.

#### Complete Flow
```
Your Browser/Phone → 192.168.1.100:30754 (NodeIP:NodePort)
                           ↓
                    Your Laptop (Node)
                           ↓
                    order-service (Service)
                           ↓
                    order-service pod:4000 (targetPort)
```

### Service Type Identification

You can tell which services are externally accessible by looking at the **TYPE** and **PORT(S)** columns:

#### ClusterIP (Internal Only)
```
NAME           TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE
user-service   ClusterIP   10.96.39.99   <none>        4001/TCP   121m
               ^^^^^^^^^                               ^^^^^^^^
               ClusterIP type                          No NodePort mapping
```

#### NodePort (External Access)
```
NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
order-service   NodePort   10.107.220.144   <none>        4000:30754/TCP   121m
                ^^^^^^^^                                   ^^^^^^^^^^^^^^
                NodePort type                             Shows NodePort mapping
```

**Key Differences:**
- **ClusterIP**: `PORT(S) = 4001/TCP` (only internal port)
- **NodePort**: `PORT(S) = 4000:30754/TCP` (internal:external port mapping)

The colon in `4000:30754` indicates external access is available!


---

# CI/CD and Deployment Automation

This project includes complete CI/CD automation using GitHub Actions, with optional Jenkins and Ansible configurations.

## Quick Links

- **[Quick Start Guide](QUICK-START-CICD.md)** - Get CI/CD running in 30 minutes
- **[Complete CI/CD Setup](CI-CD-SETUP.md)** - Detailed guide for GitHub Actions, Jenkins, and Ansible
- **[Deployment Architecture](DEPLOYMENT-ARCHITECTURE.md)** - Visual diagrams and architecture decisions

## Overview

### Automated Deployment Pipeline

```
Developer Push → GitHub → GitHub Actions → Docker Hub → Kubernetes
                                                           ↓
                                              ┌────────────┴────────────┐
                                              ↓                         ↓
                                         UAT Environment        Production Environment
                                         (Auto-deploy)          (Manual approval)
```

### What's Included

✅ **GitHub Actions Workflows**
- `.github/workflows/deploy-uat.yml` - Auto-deploy to UAT on push to `develop`
- `.github/workflows/deploy-prod.yml` - Deploy to Production on push to `main` (requires approval)

✅ **Ansible Playbooks** (Optional - for VM/bare metal deployments)
- `ansible/playbooks/provision-k8s-nodes.yml` - Provision Kubernetes nodes
- `ansible/inventory/hosts.yml` - Server inventory

✅ **Documentation**
- Complete setup guides
- Troubleshooting tips
- Best practices

## Tool Comparison

| Tool | Purpose | When to Use |
|------|---------|-------------|
| **GitHub Actions** | CI/CD automation | ✅ Recommended for Kubernetes deployments |
| **Jenkins** | CI/CD automation | Complex pipelines, on-premise requirements |
| **Ansible** | Infrastructure setup | Provisioning servers, VM deployments |

### GitHub Actions (Recommended)

**Pros:**
- Built into GitHub (no separate server)
- Free for public repos
- Simple YAML configuration
- Great for Kubernetes deployments

**Use when:**
- You're using GitHub
- You want cloud-based CI/CD
- You're deploying to Kubernetes

### Jenkins (Alternative)

**Pros:**
- Self-hosted, full control
- Extensive plugin ecosystem
- Complex pipeline support

**Use when:**
- You need complex pipelines
- You have on-premise requirements
- You need legacy system integration

### Ansible (Infrastructure Management)

**Pros:**
- Server provisioning
- Configuration management
- Idempotent operations

**Use when:**
- Setting up Kubernetes nodes
- Provisioning VMs
- Deploying to VMs without Kubernetes

**NOT needed when:**
- Using managed Kubernetes (EKS, GKE, AKS)
- Kubernetes handles all deployment

## Quick Start

### 1. Set Up Docker Hub

```bash
# Create account at https://hub.docker.com
# Create repositories: user-service, order-service
# Generate access token
```

### 2. Configure GitHub Secrets

Go to Settings → Secrets and variables → Actions, add:

```
DOCKER_USERNAME=your-dockerhub-username
DOCKER_PASSWORD=your-dockerhub-access-token
KUBECONFIG_UAT=<base64-encoded-kubeconfig>
KUBECONFIG_PROD=<base64-encoded-kubeconfig>
```

### 3. Create Kubernetes Namespaces

```bash
kubectl create namespace uat
kubectl create namespace production
```

### 4. Deploy

```bash
# Deploy to UAT
git checkout -b develop
git push origin develop
# → Automatically deploys to UAT

# Deploy to Production
git checkout main
git merge develop
git push origin main
# → Requires manual approval → Deploys to Production
```

## Deployment Workflows

### Feature Development

```
1. Create feature branch from develop
2. Make changes and test locally
3. Push and create PR to develop
4. Merge → Auto-deploy to UAT
5. Test in UAT
6. Create PR to main
7. Merge → Approve → Deploy to Production
```

### Environments

| Environment | Branch | Namespace | Replicas | Auto-Deploy |
|-------------|--------|-----------|----------|-------------|
| Local | any | - | 1 | Manual |
| UAT | develop | uat | 2 | ✅ Yes |
| Production | main | production | 3+ | ⚠️ Requires approval |

## Monitoring Deployments

### Check Status

```bash
# UAT
kubectl get pods -n uat
kubectl logs -f deployment/user-service -n uat

# Production
kubectl get pods -n production
kubectl logs -f deployment/order-service -n production
```

### View GitHub Actions

1. Go to repository → Actions tab
2. Click on workflow run
3. View detailed logs

### Rollback

```bash
# Rollback to previous version
kubectl rollout undo deployment/user-service -n production
kubectl rollout undo deployment/order-service -n production
```

## Architecture Decisions

### Why GitHub Actions?

- ✅ Simple setup (no separate server)
- ✅ Free for public repos
- ✅ Built-in secrets management
- ✅ Great Kubernetes integration
- ✅ Perfect for microservices

### Why Not Ansible for Kubernetes?

- Kubernetes handles deployment, scaling, and self-healing
- Ansible is better for VM-based deployments
- Use Ansible only if provisioning your own K8s nodes

### When to Use Jenkins?

- Complex multi-stage pipelines
- On-premise requirements
- Multiple repository coordination
- Legacy system integration

## Security Best Practices

1. **Never commit secrets** - Use GitHub Secrets
2. **Use separate environments** - UAT and Production isolation
3. **Require approvals** - Manual approval for Production
4. **Scan images** - Add security scanning to pipeline
5. **Rotate credentials** - Regular secret rotation
6. **Use RBAC** - Kubernetes role-based access control

## Troubleshooting

### Workflow Not Triggering

```bash
# Check workflow file syntax
cat .github/workflows/deploy-uat.yml

# Verify branch name
git branch
```

### Docker Push Fails

```bash
# Test Docker Hub login
docker login

# Verify GitHub secrets
# Settings → Secrets → Check DOCKER_USERNAME and DOCKER_PASSWORD
```

### Kubernetes Deployment Fails

```bash
# Test kubectl access
kubectl get nodes

# Verify kubeconfig secret
kubectl config view --flatten --minify > kubeconfig.yaml
cat kubeconfig.yaml | base64 | tr -d '\n'
# Update GitHub secret
```

### Image Pull Error

```bash
# Verify image exists
docker pull your-username/user-service:latest

# Check imagePullPolicy in deployment
# Should be "Always" for remote images
```

## Next Steps

- [ ] Set up monitoring (Prometheus, Grafana)
- [ ] Add automated testing
- [ ] Implement blue-green deployments
- [ ] Set up log aggregation (ELK stack)
- [ ] Add security scanning (Trivy, Snyk)
- [ ] Configure alerts (Alertmanager)
- [ ] Implement canary deployments

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Hub Documentation](https://docs.docker.com/docker-hub/)
- [Ansible Documentation](https://docs.ansible.com/)

---

For detailed setup instructions, see [QUICK-START-CICD.md](QUICK-START-CICD.md)


Summary
I've created a complete CI/CD automation setup for your microservices! Here's what you now have:

🎯 What We Built
1. GitHub Actions Workflows (Recommended)

.github/workflows/deploy-uat.yml - Auto-deploys to UAT when you push to develop
.github/workflows/deploy-prod.yml - Deploys to Production (with approval) when you push to main
2. Ansible Playbooks (Optional - for VM/bare metal)

ansible/playbooks/provision-k8s-nodes.yml - Provisions Kubernetes nodes
ansible/inventory/hosts.yml - Server inventory
3. Comprehensive Documentation

QUICK-START-CICD.md - Get running in 30 minutes
CI-CD-SETUP.md - Complete guide for all tools
DEPLOYMENT-ARCHITECTURE.md - Visual diagrams and architecture decisions
CI-CD-FILES-SUMMARY.md - Overview of all files
🔧 How It Works
You push code → GitHub Actions → Builds Docker images → Pushes to Docker Hub → Deploys to Kubernetes

develop branch → UAT (automatic)
main branch → Production (requires approval)
📊 Tool Comparison
GitHub Actions (✅ Recommended for you)

Built into GitHub, no separate server
Perfect for Kubernetes deployments
Free for public repos
Jenkins (Alternative)

Self-hosted, more control
Good for complex pipelines
Requires server setup
Ansible (Infrastructure management)

Use ONLY if provisioning your own Kubernetes nodes
NOT needed if using managed Kubernetes (EKS, GKE, AKS)
Good for VM deployments without Kubernetes
🚀 Next Steps
Read: QUICK-START-CICD.md (30-minute setup)
Set up: Docker Hub account + GitHub Secrets
Deploy: Push to develop branch
Watch: Your services deploy automatically!
All the files are ready to use - just follow the Quick Start guide and you'll have automated deployments to UAT and Production with proper approval workflows!
