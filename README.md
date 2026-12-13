# AWS Backend CI/CD Pipelines

A Bitbucket Pipelines configuration for building, securing, and deploying backend applications across development, UAT, demo, and production environments.

## What I Built

This project demonstrates an infrastructure and deployment workflow that:

- Uses Bitbucket Pipelines as the CI/CD orchestrator
- Authenticates to AWS without storing long-lived access keys by using OpenID Connect (OIDC)
- Deploys EC2-hosted applications through AWS Systems Manager (SSM)
- Builds and publishes production container images to Amazon ECR
- Deploys the production image to Amazon ECS
- Runs SonarQube analysis and quality gates
- Scans dependencies and source packages with Snyk
- Produces HTML vulnerability reports as pipeline artifacts
- Runs environment-specific deployment steps based on the Git branch


## Environment Deployments

| Branch | Checks | Deployment |
|---|---|---|
| `development` | SonarQube, quality gate, Snyk | Pulls and builds the app on the DEV EC2 instance through SSM |
| `uat` | Snyk | Pulls and builds the app on the UAT EC2 instance through SSM |
| `temp/demo` | Snyk | Deploys to the demo EC2 instance through SSM |
| `fix/synk-vulnerability-v2` | Snyk | Runs the security scan only |
| `prod` | SonarQube, quality gate, Snyk | Builds a Docker image, pushes it to ECR, and updates ECS |

## Key Implementation Details

### OIDC and AWS Role Assumption

The pipeline requests a short-lived identity token from Bitbucket and uses `sts assume-role-with-web-identity` or AWS Web Identity configuration to assume the configured AWS IAM role. This avoids embedding static AWS credentials in repository settings.

### EC2 Deployments with AWS SSM

For DEV, UAT, and demo deployments, the pipeline:

1. Sends a shell command to the target EC2 instance using `AWS-RunShellScript`.
2. Pulls the appropriate Git branch as `deployment_usr`.
3. Installs dependencies and builds the application.
4. Runs database migrations and seed commands where required.
5. Restarts the relevant PM2 process.
6. Reads the command output and fails the pipeline when the SSM command is unsuccessful.

### Production Container Deployment

The production workflow:

1. Builds a Docker image in a Docker-enabled pipeline step.
2. Authenticates to Amazon ECR.
3. Tags the image with both the Bitbucket commit SHA and `latest`.
4. Pushes the image to ECR.
5. Forces a new Amazon ECS service deployment.

### Security and Quality Gates

- **SonarQube** performs static code analysis for `development` and `prod` branches.
- **SonarQube Quality Gate** prevents pipeline progression when configured quality criteria fail.
- **Snyk** checks all projects for high-severity vulnerabilities and publishes an HTML report as an artifact.
- The Snyk step distinguishes clean scans, vulnerabilities, and scanner failures.

## Technologies Used

- Bitbucket Pipelines
- AWS STS and OIDC
- AWS Systems Manager (SSM)
- Amazon EC2
- Amazon ECR
- Amazon ECS
- Docker
- Node.js and npm
- PM2
- Bash
- jq
- SonarQube
- Snyk

## Configuration

The pipeline requires repository or deployment environment variables for AWS resources and integrations, including:

- `ROLE_ARN`
- `AWS_REGION`
- `DEV_INSTANCE_ID`
- `UAT_INSTANCE_ID`
- `DEMO_INSTANCE_ID`
- `DEV_SESSION_NAME`
- `UAT_SESSION_NAME`
- `DEMO_SESSION_NAME`
- `ECR_URI`
- `ECS_CLUSTER_NAME`
- `ECS_SERVICE_NAME`
- `PROJECT_KEY`
- `SONAR_HOST_URL`
- `SONAR_TOKEN`

The AWS IAM role must trust the Bitbucket OIDC identity and grant only the permissions needed for SSM, ECR, ECS, and STS operations.

## Skills Demonstrated

- Designing branch-based CI/CD workflows
- Implementing keyless AWS authentication
- Automating EC2 application releases through SSM
- Building and deploying containerized workloads
- Integrating static analysis and dependency security scans
- Creating fail-fast quality gates
- Producing deployment and security diagnostics from pipelines
