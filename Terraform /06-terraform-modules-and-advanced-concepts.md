# 06-terraform-modules-and-advanced-concepts.md

# Module 6: Terraform Modules

## 1. What are Terraform Modules?
Terraform Modules are collections of Terraform configuration files used to organize and reuse infrastructure code.

## 2. Root Module vs Child Module
- **Root Module:** Main module from which Terraform execution starts.
- **Child Module:** Module called by another module.

## 3. Why Use Modules?
- Code reusability.
- Better organization.
- Maintainability.
- Consistency.

## 4. Creating Custom Modules
Creating reusable Terraform configurations inside separate directories.

## 5. Calling Modules
We use a `module` block to call another module.

## 6. Passing Variables to Modules
Input variables allow us to pass values from the parent module to the child module.

## 7. Module Outputs
Outputs allow modules to expose information to their calling module.

## 8. Module Versioning
Module versioning helps maintain consistency and control module updates.

## 9. Public vs Private Modules
- **Public Modules:** Available publicly.
- **Private Modules:** Accessible only to authorized users or organizations.

## 10. Terraform Registry
A platform where we can find and use Terraform providers and modules.

---

# Module 7: Advanced Terraform Concepts

## 1. Resource Dependencies
Define the relationship between resources and determine their creation order.

## 2. depends_on
Used to explicitly define dependencies between resources or modules.

## 3. count Meta-Argument
Used to create multiple instances of a resource based on a numerical value.

## 4. for_each Meta-Argument
Used to create multiple resource instances using a map or set.

## 5. lifecycle Meta-Argument
Controls resource lifecycle behavior.

## 6. dynamic Blocks
Used to dynamically generate repeated nested configuration blocks.

## 7. Conditional Expressions
Used to make decisions based on conditions.

Syntax: `condition ? true_value : false_value`

## 8. for Expressions
Used to transform and filter lists, maps, and other collections.

## 9. Provisioners
Used to execute scripts or commands during resource creation or destruction. Generally considered a last resort.

## 10. Null Resource and terraform_data
- **null_resource:** Provides a resource-like object without managing real infrastructure.
- **terraform_data:** Built-in resource used for Terraform lifecycle-related operations and storing values.

## 11. Workspaces
Allow us to manage multiple separate state instances using the same Terraform configuration.

## 12. terraform refresh and Refresh-only Planning
- **terraform refresh:** Updates Terraform state to reflect real infrastructure.
- **Refresh-only planning:** Allows us to review and apply state updates without changing infrastructure.

---

## Quick Revision

| Concept | Purpose |
|---|---|
| Modules | Code reusability |
| Root Module | Main module |
| Child Module | Reusable module |
| depends_on | Explicit dependency |
| count | Multiple resources using numbers |
| for_each | Multiple resources using collections |
| lifecycle | Resource lifecycle control |
| dynamic | Dynamic nested blocks |
| Provisioners | Execute scripts |
| Workspaces | Separate state instances |
| Refresh-only | Update state without infrastructure changes |

**Note:** These are short revision notes. Detailed explanations, practical examples, and interview preparation will be covered later.
