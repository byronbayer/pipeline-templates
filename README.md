# Colx Platform Engineering — Pipeline Templates

Reusable Azure DevOps YAML templates for Terraform deployments across the Colx platform. Consuming pipelines reference this repository as a resource and compose the provided stage and step templates rather than duplicating pipeline logic.

## Repository layout

```text
common/
  constants/global.yaml          — global variables: subscription IDs, service connection names, backend storage, agent pool
  gitversion/mainline-gitversion.yml — GitVersion configuration for mainline branching strategy
terraform/
  stages/
    ci.yaml                      — validation stage: resolves variables and runs terraform init + plan for each environment
    cd.yaml                      — delivery stage: plan then approval-gated apply for each environment
  steps/
    init.yaml                    — terraform init with backend variable validation
    plan.yaml                    — terraform plan with optional lock-breaking and destroy support
    apply.yaml                   — terraform apply using the plan artefact from the plan stage
```

## Referencing these templates

Add this repository as a resource in your pipeline and prefix template paths with `@templates`:

```yaml
resources:
  repositories:
    - repository: templates
      type: git
      name: Platform-Engineering/pipeline-templates
      ref: refs/heads/main

stages:
  - template: terraform/stages/ci.yaml@templates
    parameters:
      applicationName: my-stack
      environments:
        - environmentName: prd
          subscriptionEnvironment: management
```

## Stage templates

### `terraform/stages/ci.yaml` — Validation (CI)

Runs `terraform init` and `terraform plan` on pull requests and feature branches. Does not apply changes.

| Parameter | Type | Default | Description |
| --------- | ---- | ------- | ----------- |
| `applicationName` | string | `""` | Name used in stage display names and plan file names |
| `environments` | object | `[]` | List of environment objects; each requires `environmentName` and optional `dependsOn` |
| `terraformRoot` | string | `terraform` | Path to the Terraform working directory relative to the repository root |
| `org` | string | `colx` | Organisation prefix; controls service connection and backend variable resolution |
| `serviceConnectionUsage` | string | `terraform` | Service connection scope: `terraform` for subscription-scoped, `global` for management-group-scoped |
| `requiredAgent` | string | `linux` | Agent OS: `linux` (ubuntu-22.04) or `windows` (windows-2022) |
| `terraformLockID` | string | `none` | State lock ID to force-unlock before planning |
| `checkout` | object | `[]` | Additional repository checkouts required by the Terraform configuration |

### `terraform/stages/cd.yaml` — Delivery (CD)

Runs `terraform plan`, publishes plan artefacts, then runs `terraform apply` in an approval-gated deployment job.

| Parameter | Type | Default | Description |
| --------- | ---- | ------- | ----------- |
| `applicationName` | string | `""` | Name used in stage display names, plan file names, and artefact names |
| `environments` | object | `[]` | List of environment objects; each requires `environmentName`, `subscriptionEnvironment`, and optional `azdoEnvironmentName` and `dependsOn` |
| `terraformRoot` | string | `terraform` | Path to the Terraform working directory |
| `terraform_action` | string | `apply` | `apply` or `destroy`; destroy is blocked on `prd` environments |
| `org` | string | `colx` | Organisation prefix |
| `serviceConnectionUsage` | string | `terraform` | Service connection scope: `terraform` or `global` |
| `requiredAgent` | string | `linux` | Agent OS: `linux` or `windows` |
| `terraformLockID` | string | `none` | State lock ID to force-unlock before planning |
| `checkout` | object | `[]` | Additional repository checkouts |

The apply stage downloads the plan artefact from the plan stage and applies it using `terraform apply -auto-approve <planfile>`. The apply job runs as a deployment job against the Azure DevOps environment named by `azdoEnvironmentName` (or `subscriptionEnvironment` if not set), so environment approval checks apply.

## Step templates

Step templates are composed internally by the stage templates. Reference them directly only for custom stage layouts.

### `terraform/steps/init.yaml`

Installs Terraform, validates that all backend variables are non-empty, then runs `terraform init` with `-backend-config` flags. Supports both service principal and OIDC/WIF authentication from the Azure DevOps service connection.

| Parameter | Description |
| --------- | ----------- |
| `serviceConnection` | Azure DevOps service connection name |
| `workingDirectory` | Terraform root directory |
| `terraformVersion` | Terraform version to install (default: `latest`) |

### `terraform/steps/plan.yaml`

Runs `terraform plan -out=<planFileName>`. Applies var-file from `env-vars/<environmentName>.tfvars` if the directory exists. Supports optional lock-breaking via `terraformLockID`.

| Parameter | Description |
| --------- | ----------- |
| `serviceConnection` | Azure DevOps service connection name |
| `workingDirectory` | Terraform root directory |
| `environmentName` | Environment name injected as `TF_VAR_ENVIRONMENT` |
| `planFileName` | Output plan file name |
| `terraform_action` | `apply` (default) or `destroy` |
| `stateLockRequired` | Whether to pass `-lock=true` (default `true`) |
| `terraformLockID` | Lock ID to force-unlock before planning |

### `terraform/steps/apply.yaml`

Runs `terraform apply -auto-approve <planFileName>`.

| Parameter | Description |
| --------- | ----------- |
| `serviceConnection` | Azure DevOps service connection name |
| `workingDirectory` | Directory containing the downloaded plan artefact |
| `environmentName` | Environment name used to locate the plan file |
| `terraform_action` | `apply` (default) or `destroy` |

## Global constants (`common/constants/global.yaml`)

Resolves pipeline variables based on `org`, `environmentName`, and `serviceConnectionUsage`:

| Variable | `serviceConnectionUsage: terraform` | `serviceConnectionUsage: global` |
| -------- | ----------------------------------- | -------------------------------- |
| `serviceConnectionName` | `{org}-{env}-terraform-sub-azdo` | `{org}-platform-global-mg-azdo` |
| `backendAzureResourceGroupName` | _(set per consuming pipeline)_ | `colx-platform-mgmt-tfstate-rg` |
| `backendAzureStorageAccountName` | _(set per consuming pipeline)_ | `colxpltmgmttfstatest` |
| `backendAzureStorageAccountContainerName` | _(set per consuming pipeline)_ | `alz-platform-tfstate` |

Subscription IDs for reference:

| Scope | Subscription ID |
| ----- | --------------- |
| `management` | `0670f2cd-0099-4940-8cb6-aa4cddae10b8` |
| `connectivity` | `0cd599d8-4a2d-4133-85e2-2faedc785ef5` |
| `identity` | `5c6319cd-a6fc-4c48-a9c5-ff84ca7bb967` |
| `security` | `22bd115a-3406-4a69-bfe2-87c57769bfda` |

## Authentication

Both service principal (client secret) and OIDC/Workload Identity Federation are supported. The step templates detect which is active from the `idToken` environment variable injected by `addSpnToEnvironment: true` and set ARM environment variables accordingly. `ARM_USE_AZUREAD = true` is always set to enable Entra ID backend authentication.

## Agent pools

Templates currently default to Microsoft-hosted agents (`ubuntu-22.04` / `windows-2022`). A comment in `global.yaml` marks the switch point to the Colx Managed DevOps Pool (`colx-pool`) once it is provisioned.

## Contributing

- Keep template changes backwards compatible; consuming pipelines pin to `refs/heads/main`.
- Use British English in display names and comments.
- Test changes against a non-production stack before merging.
