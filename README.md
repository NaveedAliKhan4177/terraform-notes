# 🌍 Terraform Notes

> **A structured, practical, and continuously evolving guide to Terraform, Infrastructure as Code (IaC), and cloud infrastructure automation.**

This repository contains my **Terraform learning notes, architecture concepts, commands, examples, best practices, and real-world patterns**.

The goal is to build a strong understanding of Terraform from **fundamentals → architecture → production-ready infrastructure**.

---

## 🧭 Learning Roadmap

```text
Terraform
   │
   ├── 01. Fundamentals
   │      ├── What is Terraform?
   │      ├── Infrastructure as Code
   │      └── Terraform Workflow
   │
   ├── 02. Architecture
   │      ├── Terraform Core
   │      ├── Providers
   │      ├── Resources
   │      ├── State
   │      └── Dependency Graph
   │
   ├── 03. Configuration
   │      ├── Variables
   │      ├── Locals
   │      ├── Outputs
   │      └── Expressions
   │
   ├── 04. Modules
   │      ├── Module Basics
   │      ├── Reusable Modules
   │      └── Module Structure
   │
   ├── 05. State Management
   │      ├── Local State
   │      ├── Remote State
   │      └── State Locking
   │
   └── 06. Production
          ├── Best Practices
          ├── Environments
          └── CI/CD
```

---

## 📚 Repository Structure

```text
terraform-notes/
│
├── 📖 README.md
│
├── 01-fundamentals/
│   ├── what-is-terraform.md
│   ├── infrastructure-as-code.md
│   └── terraform-workflow.md
│
├── 🏗️ 02-architecture/
│   ├── terraform-architecture.md
│   ├── terraform-state.md
│   ├── providers.md
│   ├── resources.md
│   └── dependency-graph.md
│
├── ⚙️ 03-configuration/
│
├── 📦 04-modules/
│
├── 🔐 05-state-management/
│
├── 🚀 06-production/
│
├── 🧪 examples/
│
└── 📊 diagrams/
```

---

# 🏗️ What I Am Learning

### Infrastructure as Code

Understanding how infrastructure can be defined, versioned, reviewed, and managed using code instead of manual configuration.

### Terraform Architecture

Understanding how the following components work together:

```text
Configuration
      ↓
Terraform CLI
      ↓
Terraform Core
      ↓
Provider
      ↓
Cloud API
      ↓
Infrastructure
```

### Terraform State

Understanding how Terraform tracks infrastructure and why state management is critical for reliable deployments.

### Providers

Learning how Terraform communicates with platforms such as:

* ☁️ AWS
* ☁️ Azure
* ☁️ Google Cloud
* ☸️ Kubernetes
* 🔧 GitHub

### Modules

Learning how to create reusable and maintainable infrastructure components.

### Production Practices

Moving beyond basic Terraform commands toward:

* Remote state
* State locking
* Environment management
* Modular architecture
* Security
* CI/CD
* Infrastructure versioning
* Team collaboration

---

# 🔄 Terraform Workflow

The fundamental Terraform workflow:

```text
┌──────────────────────┐
│ Write Configuration  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│   terraform init     │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│  terraform validate  │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│    terraform plan    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│   terraform apply    │
└──────────┬───────────┘
           ↓
┌──────────────────────┐
│    Infrastructure    │
└──────────────────────┘
```

---

# 🧠 Core Concepts

| Concept              | Purpose                                   |
| -------------------- | ----------------------------------------- |
| **Configuration**    | Defines desired infrastructure            |
| **Terraform Core**   | Processes configuration and creates plans |
| **Provider**         | Communicates with external APIs           |
| **Resource**         | Represents infrastructure objects         |
| **State**            | Tracks Terraform's known infrastructure   |
| **Backend**          | Stores Terraform state                    |
| **Module**           | Provides reusable configuration           |
| **Dependency Graph** | Determines resource relationships         |
| **Plan**             | Shows proposed infrastructure changes     |
| **Apply**            | Executes the planned changes              |

---

# 💻 Essential Commands

```bash
# Initialize Terraform
terraform init

# Format configuration
terraform fmt

# Validate configuration
terraform validate

# Create an execution plan
terraform plan

# Apply infrastructure changes
terraform apply

# Destroy managed infrastructure
terraform destroy
```

---

# 🛡️ Important Git Practice

Terraform state can contain sensitive information.

State files should **not normally be committed to Git**.

Example `.gitignore`:

```gitignore
# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json

# Crash logs
crash.log
crash.*.log

# Terraform override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

> ⚠️ `.tfvars` files may contain secrets or sensitive values. If they contain credentials or secrets, never commit them to a public repository.

---

# 🎯 Learning Goals

By completing this repository, I aim to be able to:

* [ ] Understand Infrastructure as Code
* [ ] Explain Terraform architecture
* [ ] Understand Terraform Core and providers
* [ ] Write Terraform configuration
* [ ] Work with variables and outputs
* [ ] Create and use modules
* [ ] Understand Terraform state
* [ ] Configure remote state
* [ ] Understand state locking
* [ ] Troubleshoot Terraform errors
* [ ] Design reusable infrastructure
* [ ] Manage multiple environments
* [ ] Integrate Terraform with CI/CD
* [ ] Apply Terraform security best practices
* [ ] Design production-ready Terraform architectures

---

# 🧪 Examples

The `examples/` directory will contain practical Terraform examples.

Examples will progress from:

```text
Basic
  ↓
Intermediate
  ↓
Advanced
  ↓
Production Patterns
```

The focus is on **understanding why Terraform works**, not simply memorizing commands.

---

# 📊 Architecture Reference

The central Terraform architecture documented in this repository:

```text
                         USER
                          │
                          ▼
                   Terraform CLI
                          │
                          ▼
                  ┌───────────────┐
                  │ Terraform Core│
                  └───────┬───────┘
                          │
             ┌────────────┼────────────┐
             │            │            │
             ▼            ▼            ▼
       Configuration    State    Dependency Graph
          (*.tf)     terraform.tfstate
             │            │
             └─────┬──────┘
                   │
                   ▼
             Execution Plan
                   │
                   ▼
             Provider Plugin
                   │
                   ▼
              Cloud / API
                   │
                   ▼
             Infrastructure
```

---

# 🚀 Progress

This repository is a **living learning project**.

New concepts, diagrams, examples, and production patterns will be added progressively.

```text
Fundamentals       ██████████░░░░░░░░░░  In Progress
Architecture       ██████████░░░░░░░░░░  In Progress
Configuration      ░░░░░░░░░░░░░░░░░░░░  Planned
Modules            ░░░░░░░░░░░░░░░░░░░░  Planned
State Management   ░░░░░░░░░░░░░░░░░░░░  Planned
Production         ░░░░░░░░░░░░░░░░░░░░  Planned
```

---

## ⭐ Philosophy

> **Don't just learn Terraform commands. Understand the architecture behind them.**

The objective is to understand **how Terraform thinks, how Terraform manages state, how providers interact with infrastructure, and how to design infrastructure that remains maintainable as it grows.**

---

## 📌 Repository Status

**Status:** 🚧 Actively Learning & Building

**Focus:** Terraform • IaC • Cloud Infrastructure • DevOps • Automation
