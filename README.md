# Gist API EKS Deployment

This project deploys a simple HTTP API that fetches GitHub Gists for a user to AWS EKS.

## Architecture

- **API**: FastAPI app fetching Gists from GitHub API.
- **Container**: Docker image stored in ECR.
- **Infrastructure**: VPC, EKS cluster, node groups via Terraform.
- **Deployment**: Kubernetes with Kustomize overlays for dev/prod.
- **CI/CD**: Jenkins pipeline.
- **Logging**: Fluent Bit to Elasticsearch.

## Setup

1. **Terraform**:
   ```
   cd terraform
   cp terraform.tfvars.example terraform.tfvars
   terraform init
   terraform plan
   terraform apply
   ```

2. **Build and Push Image**:
   ```
   chmod +x scripts/build.sh
   ./scripts/build.sh
   ```

3. **Deploy**:
   ```
   chmod +x scripts/deploy.sh
   ./scripts/deploy.sh dev  # or prod
   ```

4. **Validate**:
   ```
   chmod +x scripts/validate.sh
   ./scripts/validate.sh dev
   ```

## API Usage

- GET `/{username}`: Returns list of user's public Gists.

Example: `curl http://service-ip:8080/octocat`