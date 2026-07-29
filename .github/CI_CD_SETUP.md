# GitHub Actions CI/CD Setup Guide

## Overview

This project includes a comprehensive CI/CD pipeline using GitHub Actions with the following workflows:

## Workflows

### 1. **CI Pipeline** (`.github/workflows/ci.yml`)

Runs on every push to `main`/`develop` and on pull requests.

**Jobs:**

- **Client CI**: TypeScript checking, dependency installation
- **Server CI**: ESLint checks, security audit, dependency installation
- **Docker Build Test**: Validates Docker images can be built

**Triggers:** Push to main/develop, Pull requests

---

### 2. **Docker Build & Push** (`.github/workflows/docker-build.yml`)

Builds and pushes Docker images to GitHub Container Registry (GHCR).

**Features:**

- Multi-architecture support with Buildx
- Automatic tagging (branch, semver, SHA)
- Security scanning with Trivy
- Separate jobs for client and server

**Triggers:** Push to main, version tags (v\*), manual dispatch

**Requires:**

- `GITHUB_TOKEN` (automatic)
- Docker buildx setup

---

### 3. **Deploy to Production** (`.github/workflows/deploy.yml`)

Deploys to your production server via SSH.

**Features:**

- SSH-based deployment
- Health check verification
- Slack notifications
- Environment-based secrets

**Triggers:** Push to main, version tags (v\*), manual dispatch

**Required Secrets:**

- `DEPLOY_HOST`: Your server hostname/IP
- `DEPLOY_USER`: SSH username
- `DEPLOY_SSH_KEY`: SSH private key
- `DEPLOY_PORT`: SSH port (usually 22)
- `DEPLOY_PATH`: Path on server where repo is cloned
- `DEPLOY_URL`: Base URL for health checks
- `SLACK_WEBHOOK`: Slack webhook URL (optional)
DEPLOY_HOST       # Your server IP/domain
DEPLOY_USER       # SSH username
DEPLOY_SSH_KEY    # SSH private key
DEPLOY_PORT       # SSH port (22)
DEPLOY_PATH       # Server path (/home/deploy/pmt)
DEPLOY_URL        # Health check URL
SLACK_WEBHOOK     # (Optional) For notifications

---

### 4. **Lint & Format** (`.github/workflows/lint-format.yml`)

Code quality checks with ESLint and Prettier.

**Features:**

- ESLint for server
- Prettier for client and server
- Non-blocking warnings

**Triggers:** Push to main/develop, Pull requests

---

### 5. **Code Quality Analysis** (`.github/workflows/code-quality.yml`)

Comprehensive code quality and dependency checks.

**Jobs:**

- SonarCloud analysis
- Dependency vulnerability audits
- Outdated dependency checks

**Triggers:** Push to main/develop, Pull requests

**Optional:**

- `SONARCLOUD_TOKEN`: Required for SonarCloud integration

---

## Setup Instructions

### Step 1: Add Required Secrets

Go to **Settings → Secrets and variables → Actions** and add:

#### For Docker Build:

```
GITHUB_TOKEN - automatically provided by GitHub
```

#### For Deployment:

```
DEPLOY_HOST          # e.g., example.com
DEPLOY_USER          # e.g., deploy
DEPLOY_SSH_KEY       # Your private SSH key content
DEPLOY_PORT          # e.g., 22
DEPLOY_PATH          # e.g., /home/deploy/pmt
DEPLOY_URL           # e.g., https://example.com
SLACK_WEBHOOK        # (optional) Slack webhook for notifications
```

### Step 2: Generate SSH Key (for deployment)

```bash
ssh-keygen -t ed25519 -C "github-actions" -f deploy_key -N ""
```

- Add public key to server's `~/.ssh/authorized_keys`
- Add private key content to `DEPLOY_SSH_KEY` secret

### Step 3: Configure SonarCloud (optional)

1. Go to [SonarCloud](https://sonarcloud.io)
2. Create account and link GitHub repo
3. Add `SONARCLOUD_TOKEN` secret
4. Create `sonar-project.properties` in root:

```properties
sonar.projectKey=your-org_project-name
sonar.organization=your-org
sonar.sources=client/src,server
sonar.exclusions=**/*.test.ts,**/*.spec.ts,**/node_modules/**
```

### Step 4: Update CODEOWNERS

Edit [`.github/CODEOWNERS`](.github/CODEOWNERS) to add your GitHub username.

---

## Workflow Triggers

| Workflow      | Push | PR  | Tags | Manual |
| ------------- | ---- | --- | ---- | ------ |
| CI            | ✓    | ✓   | -    | -      |
| Docker Build  | ✓    | -   | ✓    | ✓      |
| Deploy        | ✓    | -   | ✓    | ✓      |
| Lint & Format | ✓    | ✓   | -    | -      |
| Code Quality  | ✓    | ✓   | -    | -      |

---

## Docker Image Naming

Images are pushed to GitHub Container Registry with format:

```
ghcr.io/your-org/your-repo-client:tag
ghcr.io/your-org/your-repo-server:tag
```

Example tags:

- `main` - Latest from main branch
- `develop` - Latest from develop branch
- `v1.0.0` - Semantic version
- `sha-abc1234` - Git commit SHA

---

## Health Check Configuration

The deploy workflow includes a health check. Ensure your server has:

```
GET /api/health
Response: 200 OK
```

---

## Local Testing

To test workflows locally, use [act](https://github.com/nektos/act):

```bash
# Install act
brew install act

# Run workflows
act push

# Run specific workflow
act -j client-ci
```

---

## Monitoring & Troubleshooting

1. **View workflow runs**: Settings → Actions → All workflows
2. **Check job logs**: Click workflow run → Click job → View logs
3. **Check secrets**: Settings → Secrets and variables → Actions
4. **Re-run failed jobs**: Click workflow run → "Re-run jobs"

---

## Environment Configuration

### Production Environment

Create an environment in GitHub (Settings → Environments):

1. Go to **Settings → Environments**
2. Create `production` environment
3. Add deployment branches (e.g., `main`)
4. Add reviewers for manual approval (optional)
5. Add secrets specific to production

---

## Best Practices

✅ Use branch protection rules requiring CI to pass
✅ Keep secrets secure - never commit them
✅ Use environment-specific secrets for different deployments
✅ Review workflow logs regularly
✅ Update actions to latest versions
✅ Use semantic versioning for releases
✅ Monitor Docker image sizes
✅ Set up Slack/email notifications

---

## Useful GitHub Actions

- `actions/checkout` - Check out code
- `actions/setup-node` - Setup Node.js
- `docker/build-push-action` - Build & push Docker
- `aquasecurity/trivy-action` - Security scanning
- `SonarSource/sonarcloud-github-action` - Code quality
- `appleboy/ssh-action` - SSH deployment

---

## Related Documentation

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Docker Build Push Action](https://github.com/docker/build-push-action)
- [Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Environment Protection Rules](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)

---

## Next Steps

1. ✅ Add required secrets to GitHub
2. ✅ Configure SSH key for deployment
3. ✅ Test workflows with a push/PR
4. ✅ Monitor Action runs
5. ✅ Set up branch protection rules
6. ✅ Configure Slack notifications (optional)