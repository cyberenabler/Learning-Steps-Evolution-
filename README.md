LearningSteps Evolution: From Manual to Automated

About The Project
This project evolves the initial two-tier cloud architecture into a fully automated, self-healing ecosystem. We transition from manual setup to defining infrastructure as code, containerizing the application, and managing it through container orchestration.
Architecture Overview
 * Infrastructure: Provisioned via Terraform for consistent environment creation.
 * Packaging: Standardized with Docker to ensure consistency across environments.
 * Orchestration: Managed by Azure Kubernetes Service (AKS) for scaling and self-healing.
 * Security: Integrated DevSecOps pipeline scanning for vulnerabilities.
   
Getting Started
 * Clone the repository to your local machine.
 * Use Terraform to deploy baseline infrastructure.
 * Build and run the Docker container locally.
 * Deploy manifests to your AKS cluster.
   
Deployment Highlights
 * Continuous Deployment: Pushing updates triggers the CI/CD pipeline to update the live environment automatically.
 * Security Enforcement: Automated scans fail the build if security risks are detected.
 * Infrastructure Recovery: Terraform enables complete environment recreation from scratch.
   
Contributing
Contributions to refine infrastructure scripts or add monitoring dashboards are welcome. Create a pull request with a clear description of your changes.

[GitHub Actions CI/CD]
   │
   ├──> [Terraform]
   │     └──> [Azure Infrastructure]
   │
   └──> [Docker]
         └──> [Azure Container Registry]
               │
               └──> [Azure Kubernetes Service - AKS]
                     │
                     ├──> [App Deployment]
                     │
                     └──> [Prometheus & Grafana]
                           └──> [Live Monitoring]

Workflow Summary:
The GitHub Actions pipeline automates everything. It simultaneously triggers Terraform to provision your cloud infrastructure, and Docker to build and store your application image in Azure.
