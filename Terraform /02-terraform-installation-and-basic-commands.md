# 02 -- Terraform Installation and Basic Commands

> Module 2 revision notes\
> Focus: Installing Terraform on Windows, using the Terraform CLI, and
> understanding Terraform State.

## 1. Installing Terraform on Windows

Terraform is distributed as a command-line executable. On Windows, the
executable is typically `terraform.exe`.

### Installation steps

1.  Download the Windows AMD64 ZIP package from the [official HashiCorp
    Terraform downloads
    page](https://developer.hashicorp.com/terraform/install).

2.  Extract the ZIP file into a permanent folder. In our practice setup,
    the folder is:

    ``` text
    D:\Terrform
    ```

3.  Confirm that the folder contains:

    ``` text
    D:\Terrform\
    ├── LICENSE
    └── terraform.exe
    ```

    Windows may hide known file extensions, so File Explorer might
    display the executable simply as `terraform`.

4.  Add the folder containing `terraform.exe` to the Windows `Path`
    environment variable:

    ``` text
    D:\Terrform
    ```

    Add the folder path, not the path to the executable itself.

5.  Close and reopen PowerShell so it loads the updated environment.

### Verify the installation

``` powershell
terraform version
```

Expected output includes a Terraform version and platform such as
`windows_amd64`.

To see available commands:

``` powershell
terraform -help
```

### If PowerShell cannot find `terraform`

Navigate to the folder and run the executable directly:

``` powershell
cd D:\Terrform
.\terraform.exe version
```

If this works but `terraform version` does not work from another
directory, check that `D:\Terrform` is included in `Path`, then open a
new terminal.

## 2. Useful Windows PowerShell commands

  Command                             Purpose
  ----------------------------------- ----------------------------------
  `mkdir foldername`                  Create a directory
  `cd foldername`                     Change directory
  `cd D:\Terrform`                    Navigate to the Terraform folder
  `dir`                               List files and folders
  `New-Item main.tf -ItemType File`   Create a file
  `notepad main.tf`                   Open or create a file in Notepad
  `Get-Content main.tf`               Display a file's contents
  `del main.tf`                       Delete a file

Example: create a project folder and a Terraform configuration file:

``` powershell
mkdir D:\Terraform-Projects\Module-2
cd D:\Terraform-Projects\Module-2
New-Item main.tf -ItemType File
notepad main.tf
```

## 3. Our first practice configuration

We used the Random provider so we could practise Terraform without cloud
credentials or creating cloud infrastructure.

Save this as `main.tf`:

``` hcl
terraform {
  required_providers {
    random = {
      source  = "hashicorp/random"
      version = "3.7.2"
    }
  }
}

resource "random_pet" "my_pet" {
  length = 2
}
```

### Understand the configuration

-   `terraform`: Terraform's configuration block.
-   `required_providers`: declares the providers the configuration
    needs.
-   `random`: the local name used for the Random provider in this
    configuration.
-   `source`: identifies the provider source, `hashicorp/random`.
-   `version`: specifies the provider version constraint used in this
    exercise.
-   `resource`: declares a resource Terraform should manage.
-   `random_pet`: the resource type.
-   `my_pet`: the local resource name in this configuration.
-   `length = 2`: asks the provider to generate a two-part pet name.

The Random provider is useful for learning and testing because this
example does not create a real cloud resource.

## 4. Core Terraform CLI commands

Run Terraform commands from the directory containing your `.tf`
configuration files.

### `terraform init`

**Purpose:** Initializes a Terraform working directory.

It prepares the directory for Terraform operations. Depending on the
configuration, initialization can: - Identify required providers. -
Download required provider plugins. - Initialize the configured
backend. - Download required modules. - Create or update the dependency
lock file.

``` powershell
terraform init
```

Common generated items include: - `.terraform/` --- local initialization
data, including downloaded provider plugins. - `.terraform.lock.hcl` ---
records selected provider versions and checksums.

### `terraform fmt`

**Purpose:** Formats Terraform configuration files using Terraform's
standard formatting style.

``` powershell
terraform fmt
```

For example, it fixes indentation and spacing:

Before:

``` hcl
resource "random_pet" "my_pet" {
length=2
}
```

After:

``` hcl
resource "random_pet" "my_pet" {
  length = 2
}
```

`fmt` formats code; it does not prove that the configuration will create
the infrastructure you intended.

### `terraform validate`

**Purpose:** Checks whether the configuration is syntactically valid and
internally consistent.

``` powershell
terraform validate
```

A successful validation displays a message similar to:

``` text
Success! The configuration is valid.
```

Validation does not guarantee that a real infrastructure operation will
succeed. For example, credentials, permissions, or remote API errors may
still cause problems later.

### `terraform plan`

**Purpose:** Creates and displays an execution plan showing the changes
Terraform proposes to make.

``` powershell
terraform plan
```

For the `random_pet` example, the plan should propose adding one
resource on its first run. A summary may look like:

``` text
Plan: 1 to add, 0 to change, 0 to destroy.
```

A plan previews proposed changes; it does not apply them.

### `terraform apply`

**Purpose:** Executes the proposed changes so Terraform can create,
update, or remove managed resources as required by the configuration.

``` powershell
terraform apply
```

Terraform normally displays a plan and asks for confirmation. Enter:

``` text
yes
```

Only confirm when you understand and approve the proposed changes.

### `terraform destroy`

**Purpose:** Destroys the resources managed by the current Terraform
state.

``` powershell
terraform destroy
```

Terraform displays a destruction plan and normally asks for
confirmation. Enter `yes` only after reviewing the plan.

Important: - `terraform destroy` targets managed infrastructure
resources. - It does **not** delete your `.tf` configuration files. - It
does not mean that every resource in an account or environment will be
deleted; it acts on resources tracked by the relevant Terraform state.

## 5. Typical Terraform workflow

A common basic workflow is:

``` text
Write configuration
       |
       v
terraform init
       |
       v
terraform fmt
       |
       v
terraform validate
       |
       v
terraform plan
       |
       v
Review the proposed changes
       |
       v
terraform apply
```

When you intentionally need to remove the resources managed by this
state, review and run:

``` powershell
terraform destroy
```

The commands serve different purposes:

  Command                Main purpose
  ---------------------- ------------------------------------------------
  `terraform init`       Prepare the working directory and dependencies
  `terraform fmt`        Format configuration
  `terraform validate`   Check configuration validity
  `terraform plan`       Preview proposed changes
  `terraform apply`      Apply changes
  `terraform destroy`    Destroy resources managed by the state

## 6. Terraform State

### What is Terraform State?

Terraform State is the record Terraform uses to track the infrastructure
it manages and to map configuration resources to real-world objects.

With the default local backend, the state is stored in a file named:

``` text
terraform.tfstate
```

A remote backend can store state remotely instead, so the state file is
not always stored in the project folder.

### Why does Terraform need State?

A `.tf` file describes the desired configuration. State helps Terraform
keep track of the resources it manages and the attributes it knows
about.

State helps Terraform: - Associate a Terraform resource address with a
real infrastructure object. - Remember resource identifiers and tracked
attributes. - Work out which managed objects correspond to the
configuration. - Calculate proposed changes during planning and
operations such as destruction.

### How State helps with destroy

Terraform uses state to identify the resources managed by that state and
determine which objects to destroy. This is why the state must be
handled carefully.

### State and manual changes (drift)

Suppose the configuration declares an EC2 instance as `t2.micro`, but
someone changes the real instance to `t2.large` outside Terraform.

The configuration still describes `t2.micro`. During a refresh-aware
plan, Terraform can compare the real object's observed attributes with
the desired configuration and propose a correction, where the provider
and resource support that behavior.

This is called **drift detection**: identifying differences between the
configuration/state view and the real infrastructure.

### Important state-file safety

State can contain sensitive values. Do not casually commit
`terraform.tfstate` or state backups to a public GitHub repository. Use
appropriate state storage, access controls, and secret-handling
practices. The `.terraform/` directory is also normally excluded from
version control.

## 7. Interview revision questions

Try answering these without looking at the notes:

1.  What is Terraform, and what is the purpose of its CLI?
2.  What is the purpose of the Windows `Path` environment variable?
3.  Why do we add the folder containing `terraform.exe` to `Path`?
4.  What does `terraform init` do?
5.  What is a Terraform provider?
6.  What is the purpose of `.terraform.lock.hcl`?
7.  What is the difference between `terraform fmt` and
    `terraform validate`?
8.  What is the difference between `terraform plan` and
    `terraform apply`?
9.  What does `terraform destroy` remove? Does it delete `main.tf`?
10. What is Terraform State, and why does Terraform need it?
11. How can Terraform identify changes made manually outside Terraform?

## 8. Quick answers to remember

-   **Provider:** A plugin Terraform uses to interact with a platform or
    service.
-   **`init`:** Initializes the working directory and obtains required
    dependencies.
-   **`fmt`:** Formats Terraform files.
-   **`validate`:** Checks configuration syntax and internal
    consistency.
-   **`plan`:** Shows proposed changes without applying them.
-   **`apply`:** Executes the approved changes.
-   **`destroy`:** Destroys resources managed by the current state.
-   **State:** Tracks managed resources and maps Terraform configuration
    to real-world objects.
-   **Drift:** A difference between the desired configuration and the
    actual infrastructure.

------------------------------------------------------------------------

## Module 2 practical completion checklist

-   [ ] Install Terraform on Windows.
-   [ ] Add the Terraform installation folder to `Path`.
-   [ ] Verify with `terraform version`.
-   [ ] Create a project folder and `main.tf`.
-   [ ] Configure the Random provider and `random_pet` resource.
-   [ ] Run `terraform init`.
-   [ ] Run `terraform fmt`.
-   [ ] Run `terraform validate`.
-   [ ] Run `terraform plan`.
-   [ ] Run `terraform apply` and review the result.
-   [ ] Understand `terraform destroy`.
-   [ ] Understand the purpose of Terraform State.

**Module 2 takeaway:** Know what each CLI command does, when to use it,
and how Terraform State helps Terraform track and manage infrastructure.
