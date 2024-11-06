# Problem Statement
The objective is to automate the provisioning of cloud resources using Terraform through GitHub Actions This setup will streamline infrastructure deployment and ensure consistent configurations across environments.

# Solution Overview
In this documentation, we will outline the steps taken to achieve this automation, detailing each repository deployed as part of the setup. These repositories form the foundation of our automated infrastructure, enabling repeatable and scalable cloud resource management across multiple environments. The solution leverages Terraform for infrastructure as code (IaC) and GitHub Actions to automate deployment workflows.

# Detailed Design

## Impacted Systems and Services
1. **GitHub**: For version control and CI/CD workflows.
2. **Terraform**: For Infrastructure as Code (IaC) to provision cloud resources.
3. **Cloud Provider**: (e.g., AWS, Azure, GCP) for hosting the infrastructure.

## Cloud Provisioning Repo Structure:
```bash
Root
│─ infrastructure
│  └── noss-management-nonprod__mnoss-tools-dev-rg
│      └── main.tf
└─ .github
    ├── workflows
    │   ├── noss-management-nonprod__mnoss-tools-dev-rg_pr_workflow.yml
    │   └── cloud_landing_zone_workflow_dispacher.yml
    └── CODEOWNERS
```

- **Infrastructure Directory**: The `infrastructure` directory is organized into subdirectories following the naming convention `SubscriptionName__ResourceGroupName`. Each subdirectory contains a `main.tf` file that defines all the Terraform resources provisioned within the corresponding subscription or resource group.

- **.github/workflows**: The `workflows` directory within the `.github` folder contains two types of workflows: a Pull Request (PR) workflow and a Workflow Dispatcher. The PR workflow, named something like `noss-management-nonprod__mnoss-tools-dev-rg_pr_workflow.yml`, is specific to individual infrastructure directories and runs a Terraform plan whenever updates occur in that directory. The Workflow Dispatcher, defined in `cloud_landing_zone_workflow_dispatcher.yml`, is triggered on the main branch to deploy Terraform resources in the cloud and includes the Terraform apply process.

# Technical Architecture

## Context Diagram
For statefile management:
<br>
<img src="https://github.com/user-attachments/assets/49089fad-d4e1-4fed-b90c-cc4c141951a1" alt="context-diagram-commonstg" height="300" width="700"/>
<br><br>
For resources deployment:
<br>
<img src="https://github.com/user-attachments/assets/2dd94963-875a-4173-863d-59ac11db97fe" alt="context-diagram-RG" height="400" width="500"/>

# Repository Details

## LIGHTHOUSE
- **Resource Group :** `rgpazewnaeplighthouse`
- **Subscription :** Maersk LS DevOps NOSS Management Prod 01
- **Repository :** [nae-noss-management](https://github.com/Maersk-Global/nae-noss-management)
- **Environment :** `prod`

## MAESTRO
- **Resource Group (RG):** `rgpazewdcpfirewall`
- **Subscription (Sub):** Maersk LS DevOps Maestro Data Platform NonProd 01
- **Repository (Repo):** [nae-maestro-network](https://github.com/Maersk-Global/nae-maestro-network)
- **Environment (Env):** `nonprod`
<br>
<img src="https://github.com/user-attachments/assets/82944283-38e2-4fe9-bf83-c9557591e313" alt="image" height "300" width="500"/>



## SAP
- **Resource Group :** `rgpazewnaedsap`
- **Subscription :** Maersk LS DevOps NAE CNLZ Non Prod 01
- **Repository :** [cloud-network-landing-zone-terraform-deploy](https://github.com/Maersk-Global/cloud-network-landing-zone-terraform-deploy)](https://github.com/Maersk-Global/cloud-network-landing-zone-terraform-deploy)
- **Environment (Env):** `dev`



## SRE & TCO

### KPI Definition
- **Deployment Success Rate**: Percentage of successful deployments.
- **Provisioning Time**: Time taken to provision resources.
- **Incident Rate**: Number of incidents related to workflow execution and infrastructure provisioning.

### Total Cost of Ownership - TODO

## Non-Functional

### Volume
- **Number of Deployments**: Expected deployment frequency.
- **Number of Resources**: Volume of resources managed by Terraform.

### Migration
- **Workload Migrations**: Assess the need for migrating existing infrastructure.
- **Impacts of Migrations**: Possible downtimes or service disruptions during migration.

### Process Requirements
- **Process Changes**: Introduction of CI/CD and workflow automation practices.
- **Details and Agreements**: Define roles, responsibilities, access controls, and approval workflows.

## Design Decisions
- Admiral to manage actual Resource Group creation.
- Selection of cloud provider and Terraform modules.
- Specific Airflow deployment configurations, Separate Dryrun and Commit Dags.

## Risks
- Potential for misconfigurations leading to security issues.
- Risk of service outages during migration or automation failures.
- Partial deployed resources by terraform apply.

## Dependencies - TODO
- Dependence on cloud provider services and GitHub Actions availability.
- Dependence on Airflow for automated workflow execution.

## Review Comments & Decisions - TODO

## References
- **Public References**: Any public documentation or resources used as references.

## Acronyms & Abbreviations
- **IaC**: Infrastructure as Code
- **CI/CD**: Continuous Integration/Continuous Deployment
- **PR**: Pull Request