# Jenkinsfile Explanation - CI/CD Pipeline

## Pipeline Declaration
- **`pipeline`** - Declares that this is a Declarative Pipeline (as opposed to Scripted Pipeline), providing a simpler, more structured syntax.

## Agent Configuration
- **`agent any`** - Specifies that the pipeline can run on any available Jenkins agent (node) with no restrictions.

## Environment Variables
- **`environment`** - Defines environment variables available throughout the pipeline.
  - **`DOCKER_HUB_REPO = "dataguru97/studybuddy"`** - Docker Hub repository name where images will be pushed.
  - **`DOCKER_HUB_CREDENTIALS_ID = "dockerhub-token"`** - Jenkins credential ID for Docker Hub authentication (stored securely in Jenkins).
  - **`IMAGE_TAG = "v${BUILD_NUMBER}"`** - Dynamically generates the image tag using Jenkins' built-in BUILD_NUMBER variable (e.g., v1, v2, v3).

## Pipeline Stages

### Stage 1: Checkout Github
- **`stage('Checkout Github')`** - First stage: retrieves source code from GitHub.
  - **`steps`** - Contains the actions to execute.
    - **`echo 'Checking out code from GitHub...'`** - Prints status message to console.
    - **`checkout scmGit(...)`** - Clones the repository from GitHub.
      - **`branches: [[name: '*/main']]`** - Checks out the `main` branch.
      - **`credentialsId: 'github-token'`** - Uses stored GitHub credentials for authentication.
      - **`url: 'https://github.com/data-guru0/STUDY-BUDDY-AI.git'`** - The GitHub repository URL.

### Stage 2: Build Docker Image
- **`stage('Build Docker Image')`** - Second stage: builds the Docker image.
  - **`steps`** - Contains the actions to execute.
    - **`script`** - Allows using Scripted Pipeline syntax within Declarative Pipeline.
      - **`echo 'Building Docker image...'`** - Prints status message.
      - **`dockerImage = docker.build("${DOCKER_HUB_REPO}:${IMAGE_TAG}")`** - Builds the Docker image using the Dockerfile in the current directory, tagging it with repository name and build number (e.g., dataguru97/studybuddy:v17).

### Stage 3: Push Image to DockerHub
- **`stage('Push Image to DockerHub')`** - Third stage: uploads the built image to Docker Hub.
  - **`steps`** - Contains the actions to execute.
    - **`script`** - Scripted pipeline block.
      - **`echo 'Pushing Docker image to DockerHub...'`** - Prints status message.
      - **`docker.withRegistry('https://registry.hub.docker.com', "${DOCKER_HUB_CREDENTIALS_ID}")`** - Authenticates with Docker Hub using stored credentials.
        - **`dockerImage.push("${IMAGE_TAG}")`** - Pushes the image with the specific tag (e.g., v17).

### Stage 4: Update Deployment YAML with New Tag
- **`stage('Update Deployment YAML with New Tag')`** - Fourth stage: modifies the Kubernetes deployment manifest.
  - **`steps`** - Contains the actions to execute.
    - **`script`** - Scripted pipeline block.
      - **`sh """ ... """`** - Executes a shell command (triple quotes allow multi-line).
        - **`sed -i 's|image: dataguru97/studybuddy:.*|image: dataguru97/studybuddy:${IMAGE_TAG}|' manifests/deployment.yaml`** - Uses `sed` (stream editor) to:
          - Find the line containing `image: dataguru97/studybuddy:`
          - Replace the old tag with the new `IMAGE_TAG` (e.g., v17)
          - Update the file in-place (`-i` flag)

### Stage 5: Commit Updated YAML
- **`stage('Commit Updated YAML')`** - Fifth stage: commits and pushes the updated manifest back to GitHub.
  - **`steps`** - Contains the actions to execute.
    - **`script`** - Scripted pipeline block.
      - **`withCredentials([usernamePassword(credentialsId: 'github-token', ...)])`** - Safely injects GitHub credentials without exposing them in logs.
        - **`git config user.name "data-guru0"`** - Sets Git username for the commit.
        - **`git config user.email "gyrogodnon@gmail.com"`** - Sets Git email for the commit.
        - **`git add manifests/deployment.yaml`** - Stages the updated deployment file.
        - **`git commit -m "Update image tag to ${IMAGE_TAG}" || echo "No changes to commit"`** - Commits the change (or continues if no changes).
        - **`git push https://${GIT_USER}:${GIT_PASS}@github.com/...`** - Pushes the commit to the main branch.

### Stage 6: Install Kubectl & ArgoCD CLI Setup
- **`stage('Install Kubectl & ArgoCD CLI Setup')`** - Sixth stage: installs required command-line tools.
  - **`steps`** - Contains the actions to execute.
    - **`sh ''' ... '''`** - Multi-line shell script.
      - **`curl -LO "https://dl.k8s.io/release/.../kubectl"`** - Downloads kubectl (Kubernetes CLI) binary.
      - **`chmod +x kubectl`** - Makes kubectl executable.
      - **`mv kubectl /usr/local/bin/kubectl`** - Moves kubectl to system PATH.
      - **`curl -sSL -o /usr/local/bin/argocd https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64`** - Downloads ArgoCD CLI.
      - **`chmod +x /usr/local/bin/argocd`** - Makes argocd executable.

### Stage 7: Apply Kubernetes & Sync App with ArgoCD
- **`stage('Apply Kubernetes & Sync App with ArgoCD')`** - Seventh stage: deploys to Kubernetes using ArgoCD.
  - **`steps`** - Contains the actions to execute.
    - **`script`** - Scripted pipeline block.
      - **`kubeconfig(credentialsId: 'kubeconfig', serverUrl: 'https://192.168.49.2:8443')`** - Injects Kubernetes cluster credentials and configures kubectl to connect to the cluster.
        - **`argocd login 34.45.193.5:31704 ...`** - Logs into ArgoCD server.
          - **`--username admin`** - Uses admin user.
          - **`--password $(kubectl get secret ...)`** - Dynamically retrieves the initial admin password from Kubernetes secret.
            - **`kubectl get secret -n argocd argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d`** - Fetches and decodes the ArgoCD admin password.
          - **`--insecure`** - Skips TLS verification (for testing/internal environments).
        - **`argocd app sync study`** - Triggers ArgoCD to synchronize the "study" application, pulling the latest manifests from Git and applying them to the cluster.

## Pipeline Flow Summary

1. **Code Checkout** → Pulls latest code from GitHub
2. **Build Image** → Creates Docker image with version tag
3. **Push Image** → Uploads image to Docker Hub
4. **Update Manifests** → Updates deployment.yaml with new image tag
5. **Commit Changes** → Commits and pushes updated manifest back to GitHub
6. **Install Tools** → Sets up kubectl and ArgoCD CLI
7. **Deploy** → Uses ArgoCD to sync and deploy the application to Kubernetes

## Key Concepts

- **Declarative Pipeline** - Uses simplified syntax with clearly defined sections
- **Credentials Management** - Securely handles Docker Hub, GitHub, and Kubernetes credentials
- **Version Management** - Uses Jenkins BUILD_NUMBER for automatic versioning
- **GitOps Approach** - Updates manifests in Git, then ArgoCD deploys from Git
- **Tool Installation** - Dynamically installs required CLIs in the pipeline environment
- **ArgoCD Integration** - Leverages GitOps tool for Kubernetes deployments