# Deployment Setup Guide for AI Agents

This document provides exact template configurations for setting up a complete CI/CD deployment pipeline for React/TypeScript pnpm projects.

## Required Configuration Files

### 1. Example Jenkinsfile (Root Directory)

Create `Jenkinsfile` in project root with these placeholders:

```groovy
pipeline {
    agent any

    environment {
        REMOTE_USER = '${BUILD_USER}'              // PLACEHOLDER: SSH username for build server
        REMOTE_HOST = '${BUILD_SERVER_HOST}'       // PLACEHOLDER: Build server hostname/IP
        REMOTE_DIR = '/build/${PROJECT_NAME}'      // PLACEHOLDER: Build directory path
    }

    triggers {
        pollSCM('* * * * *')                       // Poll SCM every minute
    }

    stages {
        stage('Build') {
            steps {
                script {
                    try {
                        withCredentials([sshUserPrivateKey(credentialsId: '${SSH_CREDENTIAL_ID}', keyFileVariable: 'SSH_KEY')]) {
                            sh '''
                                export GIT_SSH_COMMAND="ssh -i $SSH_KEY"

                                ssh -i $SSH_KEY ${REMOTE_USER}@${REMOTE_HOST} "mkdir -p ${REMOTE_DIR}"

                                rsync -av -e "ssh -i $SSH_KEY" --delete . ${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_DIR}/

                                ssh -i $SSH_KEY ${REMOTE_USER}@${REMOTE_HOST} "cd ${REMOTE_DIR} && chmod +x docker-builder.sh && ./docker-builder.sh ${BUILD_NUMBER}"
                            '''
                        }
                    } catch (e) {
                        currentBuild.description = "❌ Build stage failed"
                        throw e
                    }
                }
            }
        }

        stage('Deploy Application') {
            steps {
                script {
                    try {
                        withCredentials([sshUserPrivateKey(credentialsId: '${SSH_CREDENTIAL_ID}', keyFileVariable: 'SSH_KEY')]) {
                            sh '''
                                export GIT_SSH_COMMAND="ssh -i $SSH_KEY"

                                ssh -i $SSH_KEY ${REMOTE_USER}@${REMOTE_HOST} "cd ${DEPLOYMENT_DIR} && ./start-docker.sh"
                            '''
                        }
                    } catch (e) {
                        currentBuild.description = "❌ Deploy stage failed"
                        throw e
                    }
                }
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
            script {
                currentBuild.description = "✅ Success"
            }
        }
        failure {
            echo '❌ Pipeline failed!'
        }
    }
}
```

**Jenkinsfile Placeholders to Replace:**
- `${BUILD_USER}` → SSH username (e.g., `ward`)
- `${BUILD_SERVER_HOST}` → Build server hostname (e.g., `compose-new`)
- `${PROJECT_NAME}` → Project directory name (e.g., `cultivation-ascension`)
- `${SSH_CREDENTIAL_ID}` → Jenkins SSH credential ID (e.g., `jenkins-ssh-key`)
- `${DEPLOYMENT_DIR}` → Deployment orchestration directory (e.g., `/build/main-app-pool`)

### 2. Example Dockerfile (Root Directory)

Create `Dockerfile` in project root:

```dockerfile
FROM node:20-slim AS base
ENV PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"
RUN corepack enable
COPY . /app
WORKDIR /app

# Install dependencies with unsafe-perm to allow build scripts
RUN pnpm install --frozen-lockfile --prod=false --unsafe-perm

FROM base AS prod-deps
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --prod --frozen-lockfile

FROM base AS build
ARG BUILD_NUMBER=dev
ENV BUILD_NUMBER=$BUILD_NUMBER
RUN --mount=type=cache,id=pnpm,target=/pnpm/store pnpm install --frozen-lockfile
RUN BUILD_NUMBER=$BUILD_NUMBER pnpm run build

# Production stage
FROM nginx:alpine

# Copy built assets from builder stage (assumes Vite builds to 'dist')
COPY --from=build /app/dist /usr/share/nginx/html

# Copy nginx configuration for SPA routing
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port 80
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

**Dockerfile Notes:**
- Uses `node:20-slim` base image
- Assumes project uses **pnpm** package manager
- Assumes build output goes to `dist/` directory (Vite default)
- Change `/app/dist` to `/app/build` if using Create React App

### 3. Example docker-builder.sh (Root Directory)

Create `docker-builder.sh` in project root:

```bash
#!/bin/bash
set -e  # Exit immediately if a command exits with a non-zero status
set -u  # Treat unset variables as an error when substituting

# Check if build number was provided as argument
if [ $# -gt 0 ] && [ -n "$1" ]; then
    BUILD_NUMBER="$1"
elif [ -n "${BUILD_NUMBER:-}" ]; then
    # Use the environment variable if set
    :
else
    # Fallback: generate timestamp-based build number
    BUILD_NUMBER="dev-$(date +%Y%m%d%H%M%S)"
    echo "No build number provided, using fallback: $BUILD_NUMBER"
fi

BUILD_VERSION="1.0.$BUILD_NUMBER"
echo "Building with build version: $BUILD_VERSION"

# PLACEHOLDER: Replace with your actual project name
PROJECT_NAME="${PROJECT_NAME_PLACEHOLDER}"

# PLACEHOLDER: Replace with your Docker registry URL
REGISTRY_URL="${DOCKER_REGISTRY_URL_PLACEHOLDER}"

# PLACEHOLDER: Replace with your registry repository path
REPO_PATH="${DOCKER_REPO_PATH_PLACEHOLDER}"

function run_build {
    local platform=$1
    echo "Starting build for platform: $platform"
    
    if docker buildx build \
        --build-arg BUILD_NUMBER=$BUILD_NUMBER \
        -t $REGISTRY_URL/$REPO_PATH/$PROJECT_NAME-$platform:latest \
        -t $REGISTRY_URL/$REPO_PATH/$PROJECT_NAME-$platform:v$BUILD_VERSION \
        --push \
        --progress=plain \
        --platform linux/$platform \
        . -f ./Dockerfile; then
        echo "Build successful for platform: $platform"
        return 0
    else
        echo "Build failed for platform: $platform" >&2
        return 1
    fi
}

# Run builds and capture exit codes
pids=()
exit_codes=()

# Start build for amd64 (add arm64 if needed)
(run_build "amd64"; echo $? > /tmp/build_amd64_$$.exit) &
pids+=($!)

# Uncomment for ARM64 builds:
# (run_build "arm64"; echo $? > /tmp/build_arm64_$$.exit) &
# pids+=($!)

# Wait for all background processes
for pid in "${pids[@]}"; do
    wait $pid
done

# Check exit codes
overall_exit=0
if [ -f /tmp/build_amd64_$$.exit ]; then
    amd64_exit=$(cat /tmp/build_amd64_$$.exit)
    rm -f /tmp/build_amd64_$$.exit
    if [ $amd64_exit -ne 0 ]; then
        echo "AMD64 build failed with exit code: $amd64_exit" >&2
        overall_exit=$amd64_exit
    fi
fi

# Uncomment for ARM64 exit code checking:
# if [ -f /tmp/build_arm64_$$.exit ]; then
#     arm64_exit=$(cat /tmp/build_arm64_$$.exit)
#     rm -f /tmp/build_arm64_$$.exit
#     if [ $arm64_exit -ne 0 ]; then
#         echo "ARM64 build failed with exit code: $arm64_exit" >&2
#         overall_exit=$arm64_exit
#     fi
# fi

exit $overall_exit
```

**docker-builder.sh Placeholders to Replace:**
- `${PROJECT_NAME_PLACEHOLDER}` → Your project name (e.g., `cultivation-ascension`)
- `${DOCKER_REGISTRY_URL_PLACEHOLDER}` → Registry URL (e.g., `nexus.wardyorgason.com`)
- `${DOCKER_REPO_PATH_PLACEHOLDER}` → Registry repository path (e.g., `self-docker`)

### 4. Example nginx.conf (Root Directory)

Create `nginx.conf` in project root:

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Enable gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied expired no-cache no-store private auth;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/xml+rss
        application/json;

    # Handle static assets with long-term caching
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        try_files $uri =404;
    }

    # SPA fallback - serve index.html for all routes
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    
    # Optional: Add custom headers
    # add_header X-Custom-Header "MyValue" always;
}
```

### 5. Example start-docker.sh (Deployment Server)

Create `/build/main-app-pool/start-docker.sh` on deployment server:

```bash
#!/bin/bash
set -e

# PLACEHOLDER: Replace with your configuration
PROJECT_NAME="${PROJECT_NAME_PLACEHOLDER}"
REGISTRY_URL="${DOCKER_REGISTRY_URL_PLACEHOLDER}"
REPO_PATH="${DOCKER_REPO_PATH_PLACEHOLDER}"
CONTAINER_NAME="${CONTAINER_NAME_PLACEHOLDER}"
HOST_PORT="${HOST_PORT_PLACEHOLDER}"

IMAGE_NAME="$REGISTRY_URL/$REPO_PATH/$PROJECT_NAME-amd64:latest"

echo "Pulling latest image: $IMAGE_NAME"
docker pull $IMAGE_NAME

echo "Stopping existing container: $CONTAINER_NAME"
docker stop $CONTAINER_NAME || true
docker rm $CONTAINER_NAME || true

echo "Starting new container: $CONTAINER_NAME"
docker run -d \
    --name $CONTAINER_NAME \
    -p $HOST_PORT:80 \
    --restart unless-stopped \
    $IMAGE_NAME

echo "Container started successfully"
docker ps | grep $CONTAINER_NAME
```

**start-docker.sh Placeholders to Replace:**
- `${PROJECT_NAME_PLACEHOLDER}` → Your project name (e.g., `cultivation-ascension`)
- `${DOCKER_REGISTRY_URL_PLACEHOLDER}` → Registry URL (e.g., `nexus.wardyorgason.com`)
- `${DOCKER_REPO_PATH_PLACEHOLDER}` → Registry repository path (e.g., `self-docker`)
- `${CONTAINER_NAME_PLACEHOLDER}` → Container name (e.g., `cultivation-ascension-web`)
- `${HOST_PORT_PLACEHOLDER}` → Host port to expose (e.g., `3000`)

## Setup Instructions for AI Agents

### Step 1: Infrastructure Prerequisites

1. **Jenkins Server Setup**:
   - Install Jenkins with Pipeline and SSH Agent plugins
   - Create SSH credential with ID matching `${SSH_CREDENTIAL_ID}`
   - Ensure Jenkins can access build server via SSH

2. **Build Server Setup**:
   - Install Docker and Docker Buildx
   - Configure Docker registry authentication
   - Create directories: `/build/${PROJECT_NAME}` and `${DEPLOYMENT_DIR}`

3. **Docker Registry**:
   - Set up Nexus or similar registry
   - Create repository at `${DOCKER_REGISTRY_URL}/${DOCKER_REPO_PATH}`
   - Configure push/pull permissions

### Step 2: File Creation

1. **In Project Root Directory**:
   ```bash
   # Create all template files with placeholders replaced
   touch Jenkinsfile Dockerfile docker-builder.sh nginx.conf
   chmod +x docker-builder.sh
   ```

2. **On Build Server**:
   ```bash
   # Create deployment script
   mkdir -p ${DEPLOYMENT_DIR}
   touch ${DEPLOYMENT_DIR}/start-docker.sh
   chmod +x ${DEPLOYMENT_DIR}/start-docker.sh
   ```

### Step 3: Template Customization

Replace all placeholders in the template files with your actual values:

**Global Replacements:**
- `${PROJECT_NAME_PLACEHOLDER}` → `your-project-name`
- `${DOCKER_REGISTRY_URL_PLACEHOLDER}` → `your-registry.com`
- `${DOCKER_REPO_PATH_PLACEHOLDER}` → `your-repo-path`

**Jenkins-specific:**
- `${BUILD_USER}` → SSH username for build server
- `${BUILD_SERVER_HOST}` → Build server hostname/IP
- `${SSH_CREDENTIAL_ID}` → Jenkins SSH credential ID
- `${DEPLOYMENT_DIR}` → Deployment script directory

**Deployment-specific:**
- `${CONTAINER_NAME_PLACEHOLDER}` → Docker container name
- `${HOST_PORT_PLACEHOLDER}` → Host port number

### Step 4: Project Requirements

Ensure your pnpm project has:

1. **package.json** with `build` script:
   ```json
   {
     "scripts": {
       "build": "vite build"
     }
   }
   ```

2. **Build output** goes to `dist/` directory (or modify Dockerfile)

3. **Dependencies** properly configured in package.json

### Step 5: Jenkins Pipeline Setup

1. Create new Pipeline job in Jenkins
2. Configure SCM polling: `* * * * *`
3. Set pipeline script to use `Jenkinsfile` from SCM
4. Add required SSH credentials
5. Test pipeline execution

## Deployment Flow

1. **Code Commit** → Git repository
2. **Jenkins SCM Polling** → Detects changes
3. **Build Stage**:
   - Syncs code to build server
   - Executes `docker-builder.sh` with build number
   - Builds and pushes Docker image
4. **Deploy Stage**:
   - Executes `start-docker.sh` on deployment server
   - Pulls new image and restarts container

## Troubleshooting

- **SSH Issues**: Verify credentials and connectivity
- **Build Failures**: Check pnpm dependencies and build scripts
- **Registry Issues**: Verify authentication and permissions
- **Container Issues**: Check Docker daemon and port conflicts