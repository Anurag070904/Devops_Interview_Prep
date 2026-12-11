# 01 -- Terraform Fundamentals

> **Module 1 revision notes**\
> Goal: Understand Terraform fundamentals well enough to explain them
> clearly in a DevOps interview.

------------------------------------------------------------------------

## 1. What is Terraform?

Terraform is an **open-source Infrastructure as Code (IaC) tool**
developed by HashiCorp. It is used to define, provision, and manage
infrastructure through configuration files, rather than creating and
configuring every resource manually through a cloud provider's web
console.

Terraform can work with many platforms through providers, including AWS,
Azure, Google Cloud, Kubernetes, and other services.

### Interview answer

"Terraform is an open-source Infrastructure as Code tool developed by
HashiCorp. It is used to provision and manage infrastructure using
configuration files written in HCL. It helps automate infrastructure
provisioning, reduce manual effort, maintain consistency, and reuse
infrastructure configurations across environments."

------------------------------------------------------------------------

## 2. What is Infrastructure as Code (IaC)?

**Infrastructure as Code** means defining and managing infrastructure
using machine-readable configuration files instead of configuring
everything manually.

### Example

Suppose a team needs: - 2 virtual machines - 1 virtual network - 2
subnets - 1 security group

**Without IaC:** An engineer creates and configures each resource
manually in the cloud console.

**With IaC:** The engineer writes configuration files describing the
required resources, then uses an IaC tool such as Terraform to provision
them.

### Benefits of IaC

1.  **Automation:** Reduces repetitive manual work.
2.  **Consistency:** Helps create similar environments using the same
    configuration.
3.  **Reusability:** Configuration and modules can be reused across
    development, testing, and production.
4.  **Version control:** Infrastructure changes can be tracked in Git.
5.  **Scalability:** Makes it easier to provision many resources.
6.  **Recovery:** Infrastructure can often be recreated from code,
    provided required data and dependencies are available.

------------------------------------------------------------------------

## 3. Declarative vs. Imperative approach

These are two ways of describing how a task should be completed.

  -----------------------------------------------------------------------
  Declarative                         Imperative
  ----------------------------------- -----------------------------------
  Describes **what** the desired end  Describes **how** to reach the
  state should be.                    desired result, step by step.

  The tool works out the actions      The user or script specifies the
  needed to reach the desired state.  sequence of instructions.

  Terraform is primarily declarative. Shell scripts and command sequences
                                      are common imperative examples.
  -----------------------------------------------------------------------

### Example: Create an EC2 instance

**Declarative (Terraform):** Describe the desired EC2 instance---such as
its image, instance type, and networking. Terraform determines the
required actions.

**Imperative (commands/script):** Write the sequence of commands that
creates and configures the required resources.

> **Important correction:** Imperative does not mean "using a web
> console." A web console can be used for manual work, but imperative
> describes the step-by-step instruction style. Commands and scripts can
> be imperative too.

### Interview answer

"In the declarative approach, we define the desired end state, and the
tool determines the actions needed to achieve it. Terraform follows this
approach. In the imperative approach, we specify the sequence of
commands or instructions that should be executed to achieve the result."

**Memory trick:** Declarative = WHAT you want. Imperative = HOW to do
it.

------------------------------------------------------------------------

## 4. Terraform vs. Ansible

Both tools are used in DevOps, and they can complement each other.

### What is Ansible?

Ansible is an open-source IT automation tool commonly used for
configuration management, application deployment, and repetitive
operational tasks.

### Main difference

  -----------------------------------------------------------------------
  Feature                 Terraform               Ansible
  ----------------------- ----------------------- -----------------------
  Common primary use      Infrastructure          Configuration
                          provisioning            management and IT
                                                  automation

  Language                HCL                     YAML playbooks

  State                   Maintains a state file  Does not use a
                                                  Terraform-style state
                                                  file

  Managed systems         Uses providers and APIs Agentless by default;
                                                  commonly connects over
                                                  SSH or WinRM

  Example                 Create EC2 instances,   Install Java, configure
                          VPCs, and subnets       Nginx, and deploy
                                                  applications
  -----------------------------------------------------------------------

### Real-world example

A company needs five EC2 instances and Java installed on all five.

-   **Terraform:** Provision the five EC2 instances and supporting AWS
    infrastructure.
-   **Ansible:** Connect to the instances and install/configure Java on
    them.

### Interview answer

"I would use Terraform to provision the required infrastructure, such as
EC2 instances, VPCs, and security groups. Once the instances are
available, I would use Ansible to configure them by installing packages,
configuring services, and deploying applications. This separates
infrastructure provisioning from server configuration."

> **Note:** The tools overlap. Ansible can also provision some
> infrastructure, and Terraform can perform limited configuration tasks.
> The distinction above describes their common roles.

------------------------------------------------------------------------

## 5. Terraform vs. AWS CloudFormation

### What is AWS CloudFormation?

AWS CloudFormation is an AWS service for defining, provisioning, and
managing AWS infrastructure using templates written in YAML or JSON.

### Comparison

  -----------------------------------------------------------------------
  Feature                 Terraform               AWS CloudFormation
  ----------------------- ----------------------- -----------------------
  Developed/maintained by HashiCorp               AWS

  Configuration language  HCL                     YAML or JSON

  Cloud support           Multiple providers and  Primarily AWS
                          platforms               

  State/management        Terraform state and     AWS-managed stack state
                          configured backend      

  Common use              Multi-cloud or          AWS-native
                          cross-platform IaC      infrastructure
                                                  management
  -----------------------------------------------------------------------

### Example

If a company needs to manage resources across AWS and Azure, Terraform
is often a suitable option because it supports both through providers.

If a company manages only AWS resources and prefers an AWS-native
service, CloudFormation is also a valid choice.

### Interview answer

"Terraform and AWS CloudFormation are both Infrastructure as Code tools.
Terraform is developed by HashiCorp and supports multiple cloud
providers through its provider ecosystem. CloudFormation is an AWS
service primarily designed to manage AWS resources using YAML or JSON
templates. Terraform is often useful for multi-cloud environments, while
CloudFormation is useful for AWS-native infrastructure management."

> **Precision:** CloudFormation is primarily focused on AWS; avoid
> saying it is simply 'not compatible with anything else' without
> qualification.

------------------------------------------------------------------------

## 6. Terraform architecture: key components

The main concepts covered in the architecture discussion are:

### A. Terraform Core

Terraform Core is the main engine. It: - Reads and processes Terraform
configuration. - Builds the dependency graph. - Compares the desired
configuration with recorded and refreshed resource information. -
Creates an execution plan. - Coordinates operations with provider
plugins.

**Remember:** Terraform Core coordinates the process; it does not itself
call AWS to create an EC2 instance.

### B. Configuration files

Terraform configuration files usually have the `.tf` extension and
describe the desired infrastructure using HCL.

Example:

``` hcl
resource "aws_instance" "my_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}
```

-   `resource` declares a resource block.
-   `aws_instance` is the resource type.
-   `my_server` is the local name given to this resource in the
    configuration.
-   `ami` specifies the machine image.
-   `instance_type` specifies the EC2 instance type.

The AMI ID is illustrative; use a valid AMI for the selected region.

### C. Providers

A provider is a plugin that lets Terraform interact with an external
platform or service through its API.

Examples: - AWS provider - Azure provider - Google Cloud provider -
Kubernetes provider

For example, the AWS provider allows Terraform to manage AWS resources
such as EC2 instances, VPCs, and S3 buckets.

**Important distinction:** The provider is not the cloud platform
itself. It is the plugin Terraform uses to communicate with that
platform.

### D. State file

Terraform state records information about the infrastructure Terraform
manages and maps configuration resources to real-world objects.

The default local state filename is:

``` text
terraform.tfstate
```

Terraform uses state, configuration, and refreshed information from
providers to work out what changes are needed.

**Important:** The state file is not simply a copy of the `.tf`
configuration files. It records information about managed resources and
their attributes. State can contain sensitive information, so it must be
protected.

------------------------------------------------------------------------

## 7. What happens when `terraform apply` runs?

At a high level:

1.  Terraform loads and processes the configuration.
2.  Terraform uses the state and provider refresh information to
    understand the current infrastructure.
3.  Terraform calculates the changes and produces an execution plan.
4.  The plan is applied (after approval when using the normal
    interactive workflow).
5.  The provider plugin communicates with the cloud platform's APIs to
    create, update, or delete resources.
6.  Terraform records the resulting resource information in state.

### Simple flow

``` text
Terraform configuration (.tf)
             |
             v
       Terraform Core
             |
             v
   State + refreshed information
             |
             v
      Execution plan
             |
             v
      Provider plugin
             |
             v
       Cloud API (AWS)
             |
             v
   Infrastructure changes
             |
             v
      Updated state
```

### Interview answer

"When we run `terraform apply`, Terraform processes the configuration
and uses state and refreshed provider information to determine the
required changes. It creates an execution plan and then applies the
approved changes. The provider communicates with the cloud APIs to
manage the resources, and Terraform updates the state with the resulting
information."

------------------------------------------------------------------------

## 8. Provider configuration: important clarification

A resource such as `aws_instance` requires the AWS provider plugin.

A typical configuration explicitly declares the provider source and
configures the region:

``` hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

The provider plugin is installed during initialization with:

``` bash
terraform init
```

### Does Terraform always require an explicit `provider` block?

Not necessarily. Terraform needs the required provider plugin, but an
explicit provider configuration block is not always required. A default
provider configuration may be used, with settings such as region and
credentials supplied through environment variables or the AWS shared
configuration.

For reliable, clear configurations, explicitly configure the provider
where appropriate and use secure credential mechanisms.

### Interview answer

"Terraform needs the appropriate provider plugin to manage a resource.
For AWS resources, we declare the HashiCorp AWS provider. The provider
communicates with AWS APIs. Provider configuration, such as the region
and authentication, can be supplied in the configuration or through
supported environment and shared credential settings."

------------------------------------------------------------------------

## 9. Quick revision: important terms

  Term                Meaning
  ------------------- --------------------------------------------------------
  Terraform           Infrastructure as Code tool
  IaC                 Infrastructure as Code
  HCL                 HashiCorp Configuration Language
  Declarative         Describe the desired end state
  Imperative          Specify step-by-step instructions
  Terraform Core      Main engine that coordinates Terraform operations
  Provider            Plugin that communicates with an external platform/API
  State file          Records information about managed infrastructure
  Ansible             IT automation and configuration management tool
  CloudFormation      AWS-native Infrastructure as Code service
  `terraform apply`   Applies planned infrastructure changes

------------------------------------------------------------------------

## 10. Module 1: interview questions for revision

Try answering these without looking at the notes.

1.  What is Terraform?
2.  What is Infrastructure as Code? What are its benefits?
3.  What is the difference between declarative and imperative
    approaches?
4.  What is the difference between Terraform and Ansible?
5.  What is the difference between Terraform and AWS CloudFormation?
6.  What is Terraform Core?
7.  What is a Terraform provider?
8.  What is a Terraform state file?
9.  Explain what happens internally when you execute `terraform apply`.
10. Can Terraform manage AWS resources without an explicit `provider`
    block? Explain the difference between a provider plugin and provider
    configuration.

------------------------------------------------------------------------

## 11. Key takeaways

-   Terraform is an open-source IaC tool developed by HashiCorp.
-   Terraform uses HCL to define infrastructure.
-   Terraform is primarily declarative: define what you want, and
    Terraform works out the changes.
-   Terraform and Ansible are commonly used together: Terraform
    provisions infrastructure; Ansible configures systems.
-   Terraform supports multiple providers; CloudFormation is primarily
    AWS-focused.
-   Terraform Core coordinates operations; providers communicate with
    external APIs.
-   State tracks infrastructure managed by Terraform.
-   `terraform apply` applies infrastructure changes and updates state.

------------------------------------------------------------------------

## What's next?

**Module 2 -- Terraform Installation, Project Structure & CLI Commands**

We'll cover: - Installing Terraform - Understanding `.tf` files and
project structure - `terraform init` - `terraform validate` -
`terraform fmt` - `terraform plan` - `terraform apply` -
`terraform destroy`

> **Revision tip:** Before starting Module 2, try answering the 10
> interview questions above without looking at the answers. If you can
> explain them in your own words, your Module 1 fundamentals are in good
> shape.
