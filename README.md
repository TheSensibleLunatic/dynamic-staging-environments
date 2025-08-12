# Dynamic On-Demand Staging Environment Provisioner

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/>
  <img src="https://img.shields.io/badge/Serverless-FD5750?style=for-the-badge&logo=serverless&logoColor=white" alt="Serverless"/>
</p>

An automated system to provision and destroy temporary, isolated testing environments on AWS using Infrastructure as Code.

---

## 💡 The Problem Statement

Before a new feature is released, it needs to be tested in a "staging" environment—a private copy of the live production website. The traditional approach is to have a few long-running, powerful staging servers that everyone on the team shares. This creates a huge bottleneck. If one developer is testing a big change, no one else can test their code. Furthermore, these powerful servers are expensive and often sit idle, wasting significant amounts of money.

## 🚀 The Solution: A Technical Deep-Dive

This project builds a system that allows developers to create **isolated, temporary staging environments on-demand**. This is achieved through a combination of a simple user interface and a powerful backend automation pipeline.

The architecture is built on the principles of **Infrastructure as Code (IaC)** and automation:

1.  **Request Trigger (API Gateway & Lambda):** A developer initiates a request via a simple web portal or a Slack command. This action hits an **API Gateway** endpoint, which triggers an **AWS Lambda function**. The request includes the Git branch name of the feature to be tested.

2.  **Infrastructure as Code (Terraform):** The core of the system is a set of **Terraform** configuration files that define the entire application stack—VPC, subnets, security groups, an EC2 instance for the web server, and an RDS instance for the database. The configuration is parameterized to create unique resources based on the Git branch name, ensuring each environment is completely isolated.

3.  **Provisioning Pipeline (CodePipeline/GitHub Actions):** The Lambda function triggers a CI/CD pipeline (like AWS CodePipeline or a GitHub Actions workflow). This pipeline performs the following steps:
    -   Checks out the specified Git branch.
    -   Runs `terraform init`, `terraform plan`, and `terraform apply` to build the AWS infrastructure.
    -   Deploys the application code from the Git branch to the newly created EC2 instance.
    -   Once complete, it posts the URL of the temporary environment back to the developer.

4.  **Automated Teardown:** Each environment is provisioned with a "time-to-live" (TTL) tag. A scheduled Lambda function runs periodically, checking for environments whose TTL has expired and automatically runs `terraform destroy` to tear down the entire stack, ensuring no resources are left running and stopping all costs.

## 🛠️ Tech Stack

- **Cloud Provider:** AWS
- **Core Services:** AWS Lambda, API Gateway, EC2, RDS, CodePipeline
- **Infrastructure as Code:** Terraform
- **Language:** Python (for Lambda functions)
- **Core Concepts:** DevOps, CI/CD, Infrastructure as Code (IaC), Cloud Automation

## ⚙️ Deployment

1.  Clone the repository.
2.  Navigate to the `terraform` directory.
3.  Run `terraform init` and then `terraform apply` to deploy the core infrastructure (API Gateway, Lambda, etc.).
4.  Configure the web portal or Slack command to trigger the newly created API Gateway endpoint.

## 📜 License

This project is licensed under the MIT License.
