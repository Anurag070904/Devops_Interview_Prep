# 05 - Terraform State Management

## 1. What is Terraform State?

Terraform State is a file that stores information about the infrastructure managed by Terraform.

**Important Points:**
- Maps Terraform configuration resources to real-world infrastructure.
- Stores resource IDs and attributes.
- Helps Terraform track infrastructure.

## 2. Why Does Terraform Maintain a State File?

Terraform maintains a state file to track infrastructure and determine what changes are required.

**Important Points:**
- Tracks created infrastructure.
- Maps configuration to real-world resources.
- Identifies infrastructure changes.
- Helps Terraform prepare execution plans.

## 3. What is `terraform.tfstate`?

`terraform.tfstate` is the default local state file created and maintained by Terraform.

**Important Points:**
- Usually stored in the Terraform working directory.
- Contains resource information and attributes.
- Uses JSON format.
- May contain sensitive information.
- Should not be manually edited.

## 4. Local State vs Remote State

| Local State | Remote State |
|---|---|
| Stored on local machine. | Stored in remote storage. |
| Suitable for individual learning. | Suitable for team collaboration. |
| Difficult to share safely. | Shared access is possible. |
| Uses local storage. | Uses cloud or remote storage. |

**Examples:**
- Local: `terraform.tfstate`
- Remote: AWS S3, Terraform Cloud.

## 5. Remote Backend

A backend defines where Terraform stores its state file and how it accesses that storage.

**Important Points:**
- Stores state remotely.
- Supports team collaboration.
- Can support state locking.
- Examples: AWS S3 and Terraform Cloud.

## 6. State Locking

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

**Important Points:**
- Prevents concurrent state modifications.
- Helps avoid state corruption.
- Supported by certain backends.
- AWS S3 supports native locking using `use_lockfile`.
- DynamoDB-based S3 locking is deprecated.

## 7. State File Backup

Terraform can create backup copies of previous state information before updating local state.

**Important Points:**
- Default local backup filename: `terraform.tfstate.backup`.
- Helps recover previous state information.
- Backups should be protected because they may contain sensitive information.

## 8. `terraform state list`

Lists all resources tracked in the current Terraform state.

**Command:**

```bash
terraform state list
```

**Important:** Displays resource addresses, not complete resource details.

## 9. `terraform state show`

Displays detailed information about a particular resource stored in Terraform State.

**Command:**

```bash
terraform state show aws_instance.my_server
```

**Important:** Used to inspect resource attributes.

## 10. `terraform state mv`

Moves a resource address within Terraform State.

**Command:**

```bash
terraform state mv aws_instance.old aws_instance.new
```

**Important Points:**
- Useful when renaming resources.
- Helps reorganize resources.
- Does not recreate the actual infrastructure.

## 11. `terraform state rm`

Removes a resource from Terraform State without destroying the actual infrastructure.

**Command:**

```bash
terraform state rm aws_instance.my_server
```

**Important Points:**
- Removes the resource's tracking entry.
- Does not destroy the actual cloud resource.
- Terraform stops tracking that resource through the removed state entry.

## 12. Terraform Import

Terraform Import allows you to bring existing infrastructure under Terraform management.

**Important Points:**
- Useful when infrastructure already exists outside Terraform.
- Connects existing resources with Terraform State.
- Requires corresponding resource configuration for ongoing management.

**Two approaches:**
1. CLI command: `terraform import`
2. Declarative import: `import` block.

## 13. State Drift

State drift refers to differences between the infrastructure Terraform expects and the actual infrastructure.

**Example:**

Terraform configuration:

```hcl
instance_type = "t2.micro"
```

Someone manually changes the EC2 instance type on AWS to `t2.small`.

Now the actual infrastructure differs from the desired configuration.

This is called configuration drift.

**Important Points:**
- Can happen due to manual changes.
- Can happen due to external automation.
- Terraform can detect differences during planning and refresh.
- Can be resolved by updating configuration or correcting actual infrastructure.

---

## Quick Revision Table

| Topic | Remember This |
|---|---|
| Terraform State | Tracks infrastructure |
| Why State? | Mapping and change tracking |
| `terraform.tfstate` | Default local state file |
| Local vs Remote | Storage location |
| Remote Backend | Remote state storage |
| State Locking | Prevents concurrent modifications |
| Backup | Previous state copy |
| State List | Lists resources |
| State Show | Shows resource details |
| State MV | Moves resource address |
| State RM | Removes resource from state |
| Import | Brings existing infrastructure under management |
| State Drift | Difference between expected and actual infrastructure |

**Module 5: Terraform State Management — Definition-Level Revision Completed.**

*Note: These are simplified revision notes. Detailed practical examples, backend configuration, recovery procedures, and advanced state management will be covered separately.*
