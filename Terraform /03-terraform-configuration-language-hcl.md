# Module 3: Terraform Configuration Language (HCL)

## Completed Topics – Revision Notes

## 1. Introduction to HCL

### What is HCL?

HCL stands for **HashiCorp Configuration Language**.

- HCL is a declarative configuration language developed by HashiCorp.
- Terraform uses HCL to define and manage infrastructure.
- It is human-readable and easy to understand.
- We use HCL to describe the desired state of our infrastructure.

### Example

```hcl
resource "aws_instance" "my_server" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}
```

In this example:
- `resource` defines the type of block.
- `aws_instance` specifies the resource type.
- `my_server` is the local resource name.
- `ami` specifies the Amazon Machine Image.
- `instance_type` specifies the EC2 instance type.

### Declarative vs Imperative

**Declarative approach:**
- We define what we want.
- Terraform determines how to achieve it.
- Terraform compares the desired configuration with the current infrastructure state.

**Imperative approach:**
- We define step-by-step instructions for how to perform a task.

Terraform primarily follows a declarative approach.

### Why HCL instead of JSON?

- HCL is easier to read.
- It is easier to maintain.
- It supports variables, expressions, and blocks.
- It makes infrastructure configuration more understandable.

---

## 2. Terraform File Structure

Terraform configurations are generally organized into multiple `.tf` files.

### Common Terraform Files

| File | Purpose |
|---|---|
| `main.tf` | Commonly contains resource configurations |
| `variables.tf` | Declares input variables |
| `outputs.tf` | Defines output values |
| `providers.tf` | Commonly contains provider configuration |
| `terraform.tfstate` | Stores Terraform state information |

**Important:** These filenames are conventions, not mandatory filenames.

We can also create a file named `anurag.tf`.

### Example Project Structure

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
└── terraform.tfstate
```

### How does Terraform read files?

Terraform automatically loads all `.tf` files in the same working directory as one configuration.

For example, if a directory contains:

```text
main.tf
variables.tf
outputs.tf
```

Terraform reads all these files together.

We do not need to manually import one `.tf` file into another.

### What is Terraform State?

Terraform State is a file that stores information about infrastructure managed by Terraform.

Default filename:

```text
terraform.tfstate
```

### Responsibilities of Terraform State

1. Stores information about managed infrastructure.
2. Maps Terraform configuration resources to real-world infrastructure resources.
3. Helps Terraform determine what changes are required.
4. Helps Terraform identify resources it already manages.

**Important Interview Point:**

Terraform State does not continuously track infrastructure in real time. Terraform refreshes and reconciles its knowledge during operations such as planning and applying changes.

---

## 3. Terraform Blocks

### What is a Block?

A block is a container used to define a particular part of Terraform configuration.

### General Syntax

```hcl
block_type "label1" "label2" {
  argument1 = value1
  argument2 = value2
}
```

**Note:** The number of labels depends on the block type. Some blocks have no labels, some have one, and some have two.

### Important Terraform Blocks

#### 1. Terraform Block

Used to configure Terraform itself.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0"
}
```

It can also define required providers and their versions.

#### 2. Provider Block

Used to configure a cloud provider such as AWS, Azure, or GCP.

Example:

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

Here:
- `aws` specifies the provider.
- `region` specifies the AWS region.

#### 3. Resource Block

Used to create and manage infrastructure resources.

Example:

```hcl
resource "aws_instance" "my_server" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}
```

Here, Terraform manages an EC2 instance.

#### 4. Variable Block

Used to declare input variables.

Example:

```hcl
variable "instance_type" {
  type    = string
  default = "t2.micro"
}
```

We can reference this variable using:

```hcl
var.instance_type
```

Benefits:
- Avoids hardcoding values.
- Makes configurations reusable.
- Makes configuration easier to maintain.

Variables can be referenced throughout the relevant Terraform module configuration, not just in `main.tf`.

#### 5. Output Block

Used to expose useful information from Terraform configuration.

Example:

```hcl
output "server_type" {
  value = var.instance_type
}
```

We can also expose resource information:

```hcl
output "server_public_ip" {
  value = aws_instance.server.public_ip
}
```

Common output values include:
- Resource IDs
- Public IP addresses
- Private IP addresses
- Resource names

Outputs can also be used by other Terraform modules.

#### 6. Data Block

Used to read information about existing infrastructure or external data without managing that resource as a newly created resource.

Example:

```hcl
data "aws_ami" "example" {
  most_recent = true
  owners      = ["amazon"]
}
```

### Resource Block vs Data Block

| Resource Block | Data Block |
|---|---|
| Creates and manages resources | Reads existing information |
| Used to manage infrastructure lifecycle | Used to retrieve information |
| Example: Create an EC2 instance | Example: Find an existing AMI |

**Interview Tip:** Resource creates/manages infrastructure; data reads information.

---

## 4. Arguments and Attributes

Understanding the difference between arguments and attributes is important in Terraform.

### What are Arguments?

Arguments are values that we provide in Terraform configuration to configure a resource or block.

Example:

```hcl
resource "aws_instance" "server" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}
```

Here:
- `ami` is an argument.
- `instance_type` is an argument.

We provide these values to configure the EC2 instance.

### What are Attributes?

Attributes are values exposed by a resource or data source that we can reference to retrieve information.

Example:

```hcl
output "server_id" {
  value = aws_instance.server.id
}

output "server_public_ip" {
  value = aws_instance.server.public_ip
}
```

Here:
- `id` is an attribute.
- `public_ip` is an attribute.

Terraform exposes these values so we can reference them.

### Difference Between Arguments and Attributes

| Arguments | Attributes |
|---|---|
| Values we provide | Values exposed by resources or data sources |
| Used to configure resources | Used to retrieve information |
| Example: `ami` | Example: `id` |
| Example: `instance_type` | Example: `public_ip` |

**Remember:** This classification depends on the Terraform block and provider schema. A configured value may also be exposed as a readable attribute in some contexts.

### Understanding Resource References

Consider:

```hcl
aws_instance.web.id
```

Breaking it down:

| Part | Meaning |
|---|---|
| `aws_instance` | Resource type |
| `web` | Local resource name |
| `id` | Resource attribute |

Example:

```hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

This exposes the EC2 instance ID.

---

## 5. Important Interview Questions

### HCL

**Q1. What is HCL?**

HCL stands for HashiCorp Configuration Language. It is a declarative configuration language used by Terraform to define infrastructure.

**Q2. Is Terraform declarative or imperative?**

Terraform primarily follows a declarative approach because we define the desired infrastructure state, and Terraform determines the actions required to achieve it.

### File Structure

**Q3. Are `main.tf`, `variables.tf`, and `outputs.tf` mandatory filenames?**

No. They are conventions. Terraform automatically loads all `.tf` files in the working directory.

**Q4. What is Terraform State?**

Terraform State stores information about managed infrastructure and maps Terraform configuration resources to real-world resources.

### Blocks

**Q5. What is a Terraform block?**

A block is a container that defines a particular part of Terraform configuration.

**Q6. What is the difference between resource and data blocks?**

A resource block creates and manages infrastructure, whereas a data block reads information about existing infrastructure or external data.

**Q7. Which block is used to display an EC2 public IP?**

The `output` block.

### Arguments and Attributes

**Q8. What are arguments?**

Arguments are values we provide to configure a Terraform block or resource.

**Q9. What are attributes?**

Attributes are values exposed by resources or data sources that we can reference to retrieve information.

**Q10. What is the difference between `ami` and `id` in an EC2 resource?**

`ami` is an argument supplied to configure the EC2 instance, whereas `id` is an attribute exposed by the resource.

---

## 6. Quick Revision Checklist

- [x] HCL Introduction
- [x] Declarative vs Imperative
- [x] Terraform File Structure
- [x] Terraform State
- [x] Terraform Blocks
- [x] Terraform Block
- [x] Provider Block
- [x] Resource Block
- [x] Variable Block
- [x] Output Block
- [x] Data Block
- [x] Arguments and Attributes
- [ ] Terraform Data Types
- [ ] Input Variables in Detail
- [ ] Output Values in Detail
- [ ] Local Values
- [ ] Expressions
- [ ] Terraform Functions
- [ ] Conditional Expressions
- [ ] Dynamic Blocks
- [ ] Practical Project

---

## Module 3 Progress

**Completed:** 4 out of 13 topics.

**Next Topic:** Terraform Data Types.

Keep revising these notes before moving to the next module. Practical examples and hands-on Terraform commands will help strengthen your understanding.
