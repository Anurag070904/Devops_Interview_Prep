# Module 3: Terraform Configuration Language (HCL) – Part 2

## Topics Covered

05. Terraform Data Types  
06. Input Variables  
07. Output Values  
08. Local Values  
09. Expressions  
10. Terraform Functions  
11. Conditional Expressions  
12. Dynamic Blocks  
13. Practical Project  

---

# 05. Terraform Data Types

Data types define what kind of values Terraform variables can store.

Terraform supports primitive, collection, and structural types.

## A. Primitive Data Types

### 1. String

Used to store text values.

```hcl
variable "region" {
  type    = string
  default = "ap-south-1"
}
```

### 2. Number

Used to store numeric values, including integers and decimals.

```hcl
variable "instance_count" {
  type    = number
  default = 2
}
```

### 3. Bool

Used to store Boolean values: `true` or `false`.

```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}
```

## B. Collection Types

### 1. List

- Stores multiple values of the same type.
- Maintains order.
- Allows duplicate values.
- Uses index positions starting from 0.

```hcl
variable "availability_zones" {
  type    = list(string)
  default = ["ap-south-1a", "ap-south-1b"]
}
```

Access an element:

```hcl
var.availability_zones[0]
```

### 2. Set

- Stores unique values of the same type.
- Does not guarantee positional order.
- Does not allow duplicate values.

```hcl
variable "allowed_ports" {
  type    = set(number)
  default = [80, 443, 8080]
}
```

### 3. Map

- Stores values in key-value pairs.
- All values in `map(string)` must be strings.

```hcl
variable "tags" {
  type = map(string)

  default = {
    Environment = "dev"
    Project     = "terraform"
  }
}
```

Access a value:

```hcl
var.tags["Environment"]
```

## C. Structural Types

### 1. Tuple

- Stores multiple values.
- Each position can have a different type.
- The number of elements and their types are defined in the type constraint.

```hcl
variable "server_details" {
  type = tuple([string, number, bool])

  default = ["web-server", 2, true]
}
```

### 2. Object

- Stores multiple named attributes.
- Each attribute can have a different type.
- The attribute names and types are defined in the object type constraint.

```hcl
variable "server" {
  type = object({
    name          = string
    instance_type = string
    monitoring    = bool
  })

  default = {
    name          = "web-server"
    instance_type = "t2.micro"
    monitoring    = true
  }
}
```

Access values:

```hcl
var.server.name
var.server.instance_type
var.server.monitoring
```

## Data Types Quick Comparison

| Type | Purpose |
|---|---|
| string | Text |
| number | Numeric values |
| bool | True/False |
| list | Ordered collection |
| set | Collection of unique values |
| map | Key-value pairs |
| tuple | Fixed positions with potentially different types |
| object | Named attributes with potentially different types |

---

# 06. Terraform Input Variables

## What are Input Variables?

Input variables allow us to pass values into Terraform configurations without hardcoding them.

Benefits:

- Avoid hardcoding.
- Make configurations reusable.
- Make configurations easier to maintain.
- Allow different values for different environments.

## Variable Block Syntax

```hcl
variable "variable_name" {
  type        = string
  default     = "value"
  description = "Variable description"
}
```

### Example

**variables.tf**

```hcl
variable "instance_type" {
  type        = string
  default     = "t2.micro"
  description = "EC2 instance type"
}
```

**main.tf**

```hcl
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = var.instance_type
}
```

### Referencing Variables

Syntax:

```hcl
var.variable_name
```

Example:

```hcl
var.instance_type
```

## Ways to Pass Variable Values

### 1. Default Value

```hcl
variable "instance_type" {
  type    = string
  default = "t2.micro"
}
```

### 2. terraform.tfvars

Create a file named `terraform.tfvars`.

```hcl
instance_type = "t3.micro"
region        = "ap-south-1"
```

Terraform automatically loads the default `terraform.tfvars` file.

### 3. Command-Line Variable

```bash
terraform plan -var="instance_type=t3.small"
```

### 4. Environment Variable

Linux/macOS:

```bash
export TF_VAR_instance_type="t3.medium"
```

PowerShell:

```powershell
$env:TF_VAR_instance_type = "t3.medium"
```

Terraform recognizes environment variables with the `TF_VAR_` prefix.

## Required Variables

If a variable has no default value, Terraform expects a value from another input source.

```hcl
variable "instance_type" {
  type = string
}
```

This is a required variable.

## Variable Precedence

For the common variable sources, from lower to higher precedence:

1. Default values
2. Environment variables (`TF_VAR_`)
3. `terraform.tfvars` and `*.auto.tfvars` files
4. Command-line `-var` and `-var-file` options

Higher-precedence values override lower-precedence values.

---

# 07. Terraform Output Values

## What are Output Values?

Output values expose useful information from Terraform configuration and resources.

Common examples:

- Resource IDs
- Public IP addresses
- Private IP addresses
- Resource names

## Output Block Syntax

```hcl
output "output_name" {
  value = expression
}
```

### Example

```hcl
output "instance_id" {
  value = aws_instance.web.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

## Terraform Output Command

Display all outputs:

```bash
terraform output
```

Display a specific output:

```bash
terraform output public_ip
```

## Important Points

- Output blocks expose useful values.
- Outputs can be used by other Terraform modules.
- Sensitive outputs can be marked using `sensitive = true`.

Example:

```hcl
output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

**Important:** Marking an output sensitive hides it in normal CLI output, but does not remove it from Terraform state.

---

# 08. Terraform Local Values (Locals)

## What are Local Values?

Local values allow us to define reusable expressions or calculated values inside Terraform configuration.

They help avoid repeating the same expressions multiple times.

## Syntax

```hcl
locals {
  local_name = value
}
```

### Example

```hcl
locals {
  project_name = "my-app"
  environment  = "dev"

  common_name = "${local.project_name}-${local.environment}"
}
```

Reference a local value:

```hcl
local.common_name
```

Use locals in resources:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"

  tags = {
    Name = local.common_name
  }
}
```

## Variables vs Locals

| Variables | Locals |
|---|---|
| Accept input values | Define reusable internal values |
| Declared using `variable` block | Declared using `locals` block |
| Referenced using `var.name` | Referenced using `local.name` |
| Can be supplied externally | Defined inside the configuration |

---

# 09. Terraform Expressions

## What are Expressions?

Expressions are used to calculate values, reference resources, and combine information in Terraform.

They can contain literals, references, operators, and function calls.

## Common Types of Expressions

### 1. Literal Expressions

Direct values:

```hcl
"terraform"
100
true
```

### 2. Variable References

```hcl
var.instance_type
```

### 3. Resource References

```hcl
aws_instance.web.id
```

### 4. Arithmetic Expressions

```hcl
2 + 3
10 * 5
```

### 5. String Interpolation

```hcl
locals {
  server_name = "web-${var.environment}"
}
```

### 6. Conditional Expressions

```hcl
var.environment == "prod" ? "t3.large" : "t2.micro"
```

**Important:** Expressions allow Terraform to dynamically determine configuration values.

---

# 10. Terraform Functions

## What are Terraform Functions?

Terraform functions perform operations on values such as strings, numbers, collections, and maps.

They help manipulate and transform data.

## Common Terraform Functions

### 1. upper()

Converts text to uppercase.

```hcl
upper("terraform")
```

Result:

```text
TERRAFORM
```

### 2. lower()

Converts text to lowercase.

```hcl
lower("TERRAFORM")
```

Result:

```text
terraform
```

### 3. length()

Returns the length of a string or collection.

```hcl
length("terraform")
```

Result:

```text
9
```

### 4. join()

Combines strings from a list using a separator.

```hcl
join("-", ["dev", "server"])
```

Result:

```text
dev-server
```

### 5. lookup()

Retrieves a value from a map using a key. A default can be supplied if the key is absent.

```hcl
lookup(
  { env = "dev" },
  "env",
  "default"
)
```

Result:

```text
dev
```

### 6. element()

Returns an element from a list using an index.

```hcl
element(["a", "b", "c"], 1)
```

Result:

```text
b
```

**Note:** Terraform has many built-in functions. These are some commonly used examples.

---

# 11. Conditional Expressions

## What are Conditional Expressions?

Conditional expressions allow Terraform to select a value based on a condition.

## Syntax

```hcl
condition ? true_value : false_value
```

### Example

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  instance_type = var.environment == "prod" ? "t3.large" : "t2.micro"
}
```

Explanation:

- If environment is `prod`, Terraform selects `t3.large`.
- Otherwise, Terraform selects `t2.micro`.

### Another Example

```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}

locals {
  monitoring_status = var.enable_monitoring ? "enabled" : "disabled"
}
```

**Interview Point:** Conditional expressions help configure resources differently based on conditions.

---

# 12. Terraform Dynamic Blocks

## What are Dynamic Blocks?

Dynamic blocks allow Terraform to generate repeated nested configuration blocks dynamically.

They are useful when we need multiple nested blocks based on a collection.

### Example: AWS Security Group

```hcl
variable "ingress_rules" {
  default = [
    {
      port = 80
    },
    {
      port = 443
    }
  ]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  }
}
```

### Understanding Dynamic Block Components

| Component | Purpose |
|---|---|
| `dynamic` | Defines a dynamic nested block |
| `"ingress"` | Name of the nested block to generate |
| `for_each` | Iterates over a collection |
| `content` | Defines the generated block's contents |
| `ingress.value` | Accesses the current item |

### Important Points

- Dynamic blocks reduce repetitive configuration.
- They are commonly used for nested blocks such as security group rules.
- They generate nested blocks, not independent resources.
- They use `for_each` to iterate over a collection.

---

# 13. Practical Project – Putting Everything Together

## Project: Create an AWS EC2 Instance Using Terraform

This project combines:

- Input Variables
- Local Values
- Resource Blocks
- Output Values
- Expressions
- Provider Configuration

### Project Structure

```text
terraform-project/
│
├── providers.tf
├── variables.tf
├── main.tf
├── outputs.tf
└── terraform.tfvars
```

## 1. providers.tf

Configure AWS provider.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.region
}
```

## 2. variables.tf

Declare input variables.

```hcl
variable "region" {
  type    = string
  default = "ap-south-1"
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "environment" {
  type    = string
  default = "dev"
}
```

## 3. terraform.tfvars

Provide variable values.

```hcl
region        = "ap-south-1"
instance_type = "t2.micro"
environment   = "dev"
```

## 4. main.tf

Create local values and EC2 resource.

```hcl
locals {
  server_name = "web-${var.environment}"
}

resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = var.instance_type

  tags = {
    Name        = local.server_name
    Environment = var.environment
  }
}
```

## 5. outputs.tf

Expose useful resource information.

```hcl
output "instance_id" {
  value = aws_instance.web.id
}

output "public_ip" {
  value = aws_instance.web.public_ip
}
```

**Note:** Replace the example AMI ID with a valid AMI for your selected AWS region. Configure valid AWS credentials before applying.

## Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Format configuration:

```bash
terraform fmt
```

Preview infrastructure changes:

```bash
terraform plan
```

Create or update infrastructure:

```bash
terraform apply
```

Display outputs:

```bash
terraform output
```

Destroy managed infrastructure:

```bash
terraform destroy
```

**Important:** Review the plan before applying. Never run `terraform destroy` on infrastructure you need to keep.

---

# Important Interview Questions – Module 3

### 1. What are Terraform data types?

Data types define the kind of values that Terraform variables can store.

### 2. Difference between List and Set?

A list is ordered and allows duplicates, whereas a set contains unique values and does not guarantee positional order.

### 3. What are Input Variables?

Input variables allow us to pass values into Terraform configuration without hardcoding them.

### 4. What are Output Values?

Output values expose useful information from Terraform resources and configuration.

### 5. Difference between Variables and Locals?

Variables accept input values, whereas locals define reusable internal values or expressions.

### 6. What are Terraform Expressions?

Expressions calculate values, reference resources, and combine information.

### 7. What are Terraform Functions?

Functions perform operations on values such as strings, numbers, lists, and maps.

### 8. What are Conditional Expressions?

Conditional expressions select a value based on whether a condition is true or false.

### 9. What are Dynamic Blocks?

Dynamic blocks generate repeated nested configuration blocks from collections.

### 10. What is the purpose of terraform.tfvars?

It provides values for input variables and is automatically loaded when named `terraform.tfvars`.

---

# Module 3 – Final Revision Checklist

- [x] 01. HCL Introduction
- [x] 02. Terraform File Structure
- [x] 03. Terraform Blocks
- [x] 04. Arguments and Attributes
- [x] 05. Terraform Data Types
- [x] 06. Input Variables
- [x] 07. Output Values
- [x] 08. Local Values
- [x] 09. Expressions
- [x] 10. Terraform Functions
- [x] 11. Conditional Expressions
- [x] 12. Dynamic Blocks
- [x] 13. Practical Project

**Module 3: Terraform Configuration Language (HCL)**

Status: First-pass topic coverage complete.

Next step: Practice the concepts, complete a hands-on project, and prepare for the Module 3 mock interview.
