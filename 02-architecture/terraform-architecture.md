# Terraform Architecture

## Overview

Terraform is an Infrastructure as Code (IaC) tool used to define, provision, and manage infrastructure using configuration files.

Terraform follows a declarative approach. We describe the desired state of infrastructure, and Terraform determines the actions required to reach that state.

## High-Level Architecture

```text
                    Terraform Configuration
                         (*.tf files)
                              |
                              v
                       Terraform CLI
                              |
                              v
                       Terraform Core
                              |
              +---------------+---------------+
              |                               |
              v                               v
         Provider Plugins                State
              |                               |
              v                               v
       Cloud / API / Service          terraform.tfstate
              |
              v
        Infrastructure
## Main Components

### 1. Terraform Configuration

Terraform configuration is written using HashiCorp Configuration Language (HCL).

Terraform configuration files normally use the `.tf` extension.

Common files include:

- `main.tf` - resource definitions
- `variables.tf` - input variables
- `outputs.tf` - output values
- `providers.tf` - provider configuration
- `terraform.tf` - Terraform and provider requirements

Example:

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "my-example-bucket"
}


# Terraform Architecture

## 1. Overview

Terraform is an **Infrastructure as Code (IaC)** tool used to define, provision, and manage infrastructure using configuration files.

Terraform follows a **declarative approach**. We describe the desired state of infrastructure, and Terraform determines the actions required to reach that state.

Instead of manually creating infrastructure through a cloud provider's console, we define infrastructure as code.

---

## 2. High-Level Architecture

```text
                    Terraform Configuration
                         (*.tf files)
                              |
                              v
                       Terraform CLI
                              |
                              v
                       Terraform Core
                              |
              +---------------+---------------+
              |                               |
              v                               v
         Provider Plugins                Terraform State
              |                               |
              v                               v
       Cloud / API / Service          terraform.tfstate
              |
              v
        Infrastructure
```

The major components are:

1. Terraform Configuration
2. Terraform CLI
3. Terraform Core
4. Provider Plugins
5. Resources
6. Terraform State
7. Backend
8. Dependency Graph
9. Infrastructure

---

# 3. Terraform Configuration

Terraform configuration is written using **HashiCorp Configuration Language (HCL)**.

Terraform configuration files normally use the `.tf` extension.

Common files include:

```text
main.tf
variables.tf
outputs.tf
providers.tf
terraform.tf
```

### Common purpose of files

| File           | Purpose                                     |
| -------------- | ------------------------------------------- |
| `main.tf`      | Defines resources and infrastructure        |
| `variables.tf` | Defines input variables                     |
| `outputs.tf`   | Defines output values                       |
| `providers.tf` | Configures providers                        |
| `terraform.tf` | Defines Terraform and provider requirements |

Example:

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "my-example-bucket"
}
```

The configuration describes **what we want**, not the step-by-step procedure for creating it.

---

# 4. Terraform CLI

Terraform CLI is the command-line interface used to interact with Terraform.

Common commands:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

### Typical workflow

```text
Write Configuration
        |
        v
terraform init
        |
        v
terraform validate
        |
        v
terraform plan
        |
        v
terraform apply
        |
        v
Infrastructure
```

The CLI is the interface through which users interact with Terraform Core.

---

# 5. Terraform Core

**Terraform Core** is the main engine responsible for processing Terraform configuration and determining what actions Terraform needs to perform.

Terraform Core is responsible for:

* Reading configuration
* Processing variables and expressions
* Loading Terraform state
* Building the dependency graph
* Comparing configuration with state
* Creating an execution plan
* Determining required changes
* Communicating with provider plugins

Terraform Core does **not** directly create AWS, Azure, or Google Cloud resources.

Instead, it communicates with provider plugins.

```text
Terraform CLI
      |
      v
Terraform Core
      |
      v
Provider Plugin
      |
      v
Cloud/API
      |
      v
Infrastructure
```

This separation is one of the fundamental concepts of Terraform architecture.

---

# 6. Providers

A **provider** is a plugin that allows Terraform to communicate with an external API.

Examples:

* AWS
* Azure
* Google Cloud
* Kubernetes
* GitHub

Example:

```hcl
provider "aws" {
  region = "us-east-1"
}
```

Terraform Core does not need to understand every cloud platform's API.

Instead, the provider handles communication with the specific platform.

```text
Terraform Core
      |
      +---- AWS Provider ------> AWS API
      |
      +---- Azure Provider ----> Azure API
      |
      +---- Google Provider ---> Google Cloud API
      |
      +---- Kubernetes -------> Kubernetes API
```

### Important concept

**Terraform Core = orchestration**

**Provider = communication with external platform**

---

# 7. Resources

A **resource** represents an infrastructure object that Terraform manages.

Examples:

* EC2 instance
* S3 bucket
* VPC
* Subnet
* Security group
* Kubernetes deployment
* DNS record

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = "t3.micro"
}
```

The structure is:

```text
resource "RESOURCE_TYPE" "RESOURCE_NAME" {
    configuration
}
```

For example:

```text
aws_instance
     |
     v
AWS EC2 Instance
```

Resources are implemented by providers.

---

# 8. Terraform State

Terraform maintains a **state** that records Terraform's knowledge about infrastructure it manages.

The default local state file is:

```text
terraform.tfstate
```

Terraform uses state to track information such as:

* Resource IDs
* Resource attributes
* Resources managed by Terraform
* Relationships between resources
* Current known infrastructure information

Conceptually:

```text
Terraform Configuration
          |
          v
       Terraform
          |
     +----+----+
     |         |
     v         v
  State    Provider
              |
              v
        Infrastructure
```

Terraform compares the desired configuration with the information in state and determines what changes are required.

### Important

Terraform state can contain **sensitive information**.

Therefore, `terraform.tfstate` should generally **not be committed to Git**.

Add it to `.gitignore`:

```gitignore
*.tfstate
*.tfstate.*
.terraform/
```

---

# 9. Backend

A **backend** determines where Terraform stores its state.

The default backend is local storage.

For example:

```text
Local Machine
     |
     v
terraform.tfstate
```

In production, teams commonly use remote state storage.

Conceptually:

```text
Developer
    |
    v
Terraform
    |
    v
Remote Backend
    |
    v
Shared Terraform State
```

Remote state provides centralized state management and can support capabilities such as state locking, depending on the backend.

Examples of backend approaches include:

* Amazon S3
* Terraform Cloud
* HCP Terraform
* Other supported remote backends

---

# 10. Dependency Graph

Terraform creates a **dependency graph** to determine the order in which resources should be created, updated, or destroyed.

For example:

```text
VPC
 |
 +----> Subnet
          |
          +----> EC2 Instance
```

The EC2 instance depends on the subnet.

Terraform can determine many dependencies automatically from references between resources.

Example:

```hcl
resource "aws_subnet" "app" {
  vpc_id = aws_vpc.main.id
}
```

Here:

```text
aws_subnet.app
      |
      v
aws_vpc.main
```

Terraform understands that the VPC must exist before the subnet can be created.

This is called an **implicit dependency**.

---

# 11. Terraform Plan

When we run:

```bash
terraform plan
```

Terraform evaluates:

```text
Configuration
      +
State
      +
Provider Information
      |
      v
Execution Plan
```

The plan shows what Terraform intends to change.

Typical actions are:

```text
+ Create
~ Update
- Destroy
-/+ Replace
```

Example:

```text
+ aws_instance.web
```

means Terraform plans to create the resource.

---

# 12. Terraform Apply

When we run:

```bash
terraform apply
```

Terraform executes the proposed changes.

Conceptually:

```text
Configuration
      |
      v
Terraform Core
      |
      v
Dependency Graph
      |
      v
Execution Plan
      |
      v
Provider
      |
      v
Cloud API
      |
      v
Infrastructure
      |
      v
Updated State
```

After successful changes, Terraform updates its state to reflect the infrastructure it manages.

---

# 13. Terraform Destroy

The command:

```bash
terraform destroy
```

asks Terraform to remove infrastructure managed by the configuration and state.

Conceptually:

```text
Terraform
    |
    v
State
    |
    v
Resources
    |
    v
Destroy
```

Destroy should be used carefully, especially in production environments.

---

# 14. Terraform Modules

A **module** is a reusable collection of Terraform configuration.

Instead of putting everything into one large configuration, infrastructure can be organized into reusable modules.

Example:

```text
root module
    |
    +---- network module
    |
    +---- compute module
    |
    +---- database module
```

Example structure:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── modules/
    ├── network/
    ├── compute/
    └── database/
```

Modules improve:

* Reusability
* Organization
* Maintainability
* Standardization

---

# 15. Complete Terraform Architecture

Putting everything together:

```text
                       Terraform Configuration
                              (*.tf)
                                |
                                v
                         Terraform CLI
                                |
                                v
                         Terraform Core
                                |
                 +--------------+--------------+
                 |                             |
                 v                             v
          Dependency Graph              Terraform State
                 |                             |
                 v                             v
         Provider Plugins                  Backend
                 |                             |
                 v                             v
        External Cloud/API            Remote/Local State
                 |
                 v
          Infrastructure
```

A more detailed flow:

```text
                         User
                           |
                           v
                    Terraform CLI
                           |
                           v
                   Terraform Core
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
   Configuration      State          Dependency Graph
      (*.tf)       terraform.tfstate       |
          |                |                |
          +----------------+----------------+
                           |
                           v
                     Execution Plan
                           |
                           v
                    Provider Plugin
                           |
                           v
                     External API
                           |
                           v
                    Infrastructure
                           |
                           v
                  Updated Terraform State
```

---

# 16. Key Architectural Principles

### Principle 1: Declarative Configuration

Terraform describes the **desired state** rather than providing a procedural list of commands.

### Principle 2: Terraform Core Is Platform-Agnostic

Terraform Core does not directly manage individual cloud APIs.

Providers handle platform-specific communication.

### Principle 3: Providers Connect Terraform to APIs

Providers translate Terraform operations into API operations understood by external platforms.

### Principle 4: State Is Critical

Terraform uses state to track infrastructure and determine what changes are required.

### Principle 5: Terraform Builds a Dependency Graph

Terraform uses dependencies to determine the correct order of operations.

### Principle 6: Configuration and State Are Different

Configuration describes:

```text
What we want
```

State represents:

```text
What Terraform currently knows about managed infrastructure
```

They are not the same thing.

---

# 17. Configuration vs State

This distinction is extremely important.

```text
             Configuration
             "Desired State"
                   |
                   v
              Terraform
                   ^
                   |
             Terraform State
             "Known State"
                   |
                   v
             Infrastructure
             "Real World"
```

Terraform continuously uses these pieces of information to determine what actions are necessary.

A simplified mental model is:

```text
Desired State
      +
Known State
      +
Provider/Real Infrastructure Information
      |
      v
Required Changes
```

---

# 18. Mental Model

A simple way to remember Terraform architecture:

```text
Configuration
     ↓
Terraform Core
     ↓
Dependency Graph
     ↓
Plan
     ↓
Provider
     ↓
Cloud API
     ↓
Infrastructure
     ↓
State
```

### One-line summary

> **Terraform configuration defines the desired infrastructure, Terraform Core calculates the required changes, providers communicate with external APIs, and Terraform state records Terraform's knowledge of the managed infrastructure.**

---

# 19. Important Files

A typical Terraform project may look like:

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tf
├── terraform.tfvars
├── .gitignore
│
├── modules/
│   ├── network/
│   ├── compute/
│   └── database/
│
└── terraform.tfstate
```

Note: In a production setup using remote state, the state file may not be stored locally as the authoritative shared state.

---

# 20. Summary

Terraform architecture consists of several cooperating components:

| Component        | Responsibility                                        |
| ---------------- | ----------------------------------------------------- |
| Configuration    | Defines desired infrastructure                        |
| Terraform CLI    | User interface for Terraform                          |
| Terraform Core   | Processes configuration and creates plans             |
| Provider         | Communicates with external APIs                       |
| Resource         | Represents infrastructure objects                     |
| State            | Tracks Terraform's known infrastructure               |
| Backend          | Stores Terraform state                                |
| Dependency Graph | Determines resource relationships and operation order |
| Module           | Packages reusable Terraform configuration             |

The most important relationship to remember is:

```text
Terraform CLI
      ↓
Terraform Core
      ↓
Provider
      ↓
External API
      ↓
Infrastructure
```

And alongside this flow:

```text
Terraform Core
      ↕
Terraform State
      ↕
Backend
```

