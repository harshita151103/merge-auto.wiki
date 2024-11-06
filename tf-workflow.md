# Problem Statement
The objective is to automate the provisioning of cloud resources using Terraform through GitHub Actions and to enable the triggering of these workflows both manually from GitHub and automatically from ProviGenius via an Airflow DAG. This setup will streamline infrastructure deployment and ensure consistent configurations across environments.

# Solution Overview
The solution will leverage GitHub Actions for executing Terraform scripts and Airflow DAGs to automate the triggering of these workflows from ProviGenius. The setup will support both manual triggers from GitHub and automated triggers via ProviGenius, ensuring flexibility and control over the provisioning process.

# Detailed Design

## Impacted Systems and Services
1. **GitHub**: For version control and CI/CD workflows.
2. **Terraform**: For Infrastructure as Code (IaC) to provision cloud resources.
3. **Cloud Provider**: (e.g., AWS, Azure, GCP) for hosting the infrastructure.
4. **Airflow**: For workflow orchestration and scheduling.
5. **ProviGenius**: For initiating provisioning tasks and integrating with Airflow.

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

## API Specification
- **GitHub API**: For triggering workflows and managing secrets.
- **Airflow API**: For DAG management and execution.

# Technical Architecture

## Context Diagram

![image](https://github.com/user-attachments/assets/8f4a570a-0a2c-4add-be5b-547628e85488)

## Container Diagram

![image](https://github.com/user-attachments/assets/2c0eee43-8940-47f8-bc3e-afc602323b03)


## Component Diagram

![image](https://github.com/user-attachments/assets/b3a5b251-3121-4fb9-9f89-4e84712d8b47)


## HA Design
- **GitHub Actions**: Redundant runners for high availability.
- **Terraform State Management**: Remote state storage with versioning and locking.
- **Airflow**: High availability setup for Airflow components (e.g., multiple schedulers and workers).
- **Cloud Resources**: Ensure HA setup in Terraform configurations (e.g., multi-zone deployments, load balancers).

## Security
- **Secrets Management**: Use GitHub Secrets and Airflow Variables for secure storage of credentials.
- **IAM Policies**: Apply the principle of least privilege for access control.
- **Auditing and Logging**: Enable comprehensive logging and monitoring for GitHub Actions, Airflow, and infrastructure changes.

## Testing Requirements

### 1. **Unit Testing**
   - **Objective**: Ensure that individual components of ProviGenius function correctly in isolation.
   - **Tools**: `unittest`, `pytest`
   - **Scope**:
     - Test API endpoints for expected inputs and outputs.
     - Validate business logic in backend services.
     - Check error handling and edge cases.
   - **Execution**: Integrated into the build pipeline to run automatically with each commit.

### 2. **Integration Testing with Behavior-Driven Development (BDD) Testing**
   - **Objective**: Ensure that the system behaves as expected based on user stories and acceptance criteria.
   - **Tools**: `Behave`
   - **Scope**:
     - Define user scenarios and steps.
     - Automate tests to validate these scenarios.
   - **Execution**: Integrated into the CI/CD pipeline.

### 3. **Manual Testing**
   - **Objective**: Perform comprehensive tests that are difficult to automate, ensuring the system works as intended from the UI to the device configuration.
   - **Scope**:
     - Exploratory testing to uncover edge cases.
     - User acceptance testing (UAT) with real-world scenarios.
   - **Execution**: Conducted by QA engineers and stakeholders before major releases.

### 4. **End-to-End (E2E) Testing**
   - **Objective**: Validate the complete workflow from the frontend UI to device configuration via NSP.
   - **Tools**: `Selenium`
   - **Scope**:
     - Simulate user interactions on the frontend.
     - Verify API calls and responses.
     - Ensure correct configuration application on network devices.
     - Check error handling and system responses.
   - **Execution**: Conducted manually and automatically. Automated tests run in CI/CD pipeline; manual tests performed for major releases.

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


## E2E Artifacts
- Include all relevant artifacts, including Terraform scripts, GitHub Actions workflows, Airflow DAGs, and associated documentation.

## Acronyms & Abbreviations
- **IaC**: Infrastructure as Code
- **CI/CD**: Continuous Integration/Continuous Deployment
- **HA**: High Availability
- **TCO**: Total Cost of Ownership
- **KPI**: Key Performance Indicator
- **SRE**: Site Reliability Engineering
- **DAG**: Directed Acyclic Graph
- **PR**: Pull Request