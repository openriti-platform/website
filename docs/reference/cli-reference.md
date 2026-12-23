---
title: CLI Reference
description: Command-line reference for the riti tool to manage OpenRiti resources
---

# CLI Reference

The `riti` (OpenRiti CLI) is a command-line interface tool for interacting with OpenRiti. It provides commands to manage namespaces, projects, components, deployments, and other OpenRiti resources.

## CLI Management

### completion

Generate shell completion scripts for `riti`. The generated script provides auto-completion for commands, subcommands, flags, and resource names.

**Usage:**

```bash
riti completion <shell>
```

**Supported shells:** `bash`, `zsh`, `fish`

**Examples:**

```bash
# Generate bash completion script
riti completion bash

# Generate zsh completion script
riti completion zsh

# Generate fish completion script
riti completion fish

# Load bash completions in the current session
source <(riti completion bash)

# Load zsh completions in the current session
source <(riti completion zsh)
```

---

### config

Manage CLI configuration including contexts, control planes, and credentials.

**Usage:**

```bash
riti config <subcommand> [flags]
```

The CLI stores its configuration in `~/.openriti/config`. The configuration is made up of three concepts:

- **Control planes**: API server endpoints that the CLI connects to (see [`config controlplane`](#config-controlplane))
- **Credentials**: Authentication tokens for connecting to control planes (see [`config credentials`](#config-credentials))
- **Contexts**: Named sets of defaults (namespace, project, etc.) that reference a control plane and credentials (see [`config context`](#config-context))

A typical setup flow is: add a control plane, add credentials, then create a context that ties them together.

**Configuration file structure:**

```yaml
currentContext: my-context
controlplanes:
  - name: production
    url: https://api.openriti.example.com
credentials:
  - name: my-creds
    clientId: <client-id>
    clientSecret: <client-secret>
    token: <access-token>
    refreshToken: <refresh-token>
    authMethod: pkce # or "client_credentials"
contexts:
  - name: my-context
    controlplane: production
    credentials: my-creds
    namespace: acme-corp
    project: online-store
    component: product-catalog
    mode: api-server # or "file-system"
    rootDirectoryPath: /path/to/resources # for file-system mode
```

**Modes:**

The CLI supports two modes:

1. **API Server Mode** (`api-server`): Connects to an OpenRiti API server to manage resources remotely. This is the default mode.
2. **File System Mode** (`file-system`): Works with resources stored as YAML files in a directory structure. Useful for GitOps workflows and local development.

#### config controlplane

Manage control plane configurations that define OpenRiti API server endpoints. A control plane must be configured before it can be referenced in a context.

##### config controlplane add

Add a new control plane configuration.

**Usage:**

```bash
riti config controlplane add <name> [flags]
```

**Flags:**

- `--url` - OpenRiti API server endpoint URL (required)

**Examples:**

```bash
# Add a remote control plane
riti config controlplane add production --url https://api.openriti.example.com

# Add a local control plane (for development)
riti config controlplane add local --url http://api.openriti.localhost:8080
```

##### config controlplane list

List all control plane configurations.

**Usage:**

```bash
riti config controlplane list
```

**Examples:**

```bash
# Show all control planes
riti config controlplane list
```

##### config controlplane update

Update a control plane configuration.

**Usage:**

```bash
riti config controlplane update <name> [flags]
```

**Flags:**

- `--url` - OpenRiti API server endpoint URL

**Examples:**

```bash
# Update control plane URL
riti config controlplane update production --url https://new-api.openriti.example.com
```

##### config controlplane delete

Delete a control plane configuration.

**Usage:**

```bash
riti config controlplane delete <name>
```

**Examples:**

```bash
# Delete a control plane
riti config controlplane delete old-prod
```

#### config credentials

Manage authentication credentials for connecting to control planes. Credentials must be configured before they can be referenced in a context.

##### config credentials add

Add new authentication credentials.

**Usage:**

```bash
riti config credentials add <name>
```

**Examples:**

```bash
# Add new credentials (prompts for login)
riti config credentials add my-creds
```

##### config credentials list

List all saved credentials.

**Usage:**

```bash
riti config credentials list
```

**Examples:**

```bash
# Show all credentials
riti config credentials list
```

##### config credentials delete

Delete saved credentials.

**Usage:**

```bash
riti config credentials delete <name>
```

**Examples:**

```bash
# Delete credentials
riti config credentials delete old-creds
```

#### config context

Manage configuration contexts that store default values (e.g., namespace, project, component) for riti commands. A context references a [control plane](#config-controlplane) and [credentials](#config-credentials), which must be configured first.

##### config context add

Create a new configuration context.

**Usage:**

```bash
riti config context add <context-name> [flags]
```

**Flags:**

- `--controlplane` - Control plane name (required, see [`config controlplane add`](#config-controlplane-add))
- `--credentials` - Credentials name (required, see [`config credentials add`](#config-credentials-add))
- `-n, --namespace` - Namespace name stored in this configuration context
- `-p, --project` - Project name stored in this configuration context
- `-c, --component` - Component name stored in this configuration context

**Examples:**

```bash
# Create a new context with control plane and credentials
riti config context add acme-corp-context --controlplane production \
  --credentials my-creds --namespace acme-corp --project online-store

# Create a minimal context
riti config context add dev-context --controlplane local --credentials dev-creds
```

##### config context list

List all available configuration contexts.

**Usage:**

```bash
riti config context list
```

**Examples:**

```bash
# Show all configuration contexts
riti config context list
```

##### config context update

Update an existing configuration context.

**Usage:**

```bash
riti config context update <context-name> [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name stored in this configuration context
- `-p, --project` - Project name stored in this configuration context
- `-c, --component` - Component name stored in this configuration context
- `--controlplane` - Control plane name
- `--credentials` - Credentials name

**Examples:**

```bash
# Update namespace and project
riti config context update acme-corp-context --namespace acme-corp --project online-store

# Update control plane
riti config context update acme-corp-context --controlplane production
```

##### config context use

Switch to a specified configuration context.

**Usage:**

```bash
riti config context use <context-name>
```

**Examples:**

```bash
# Switch to the configuration context named acme-corp-context
riti config context use acme-corp-context
```

##### config context delete

Delete a configuration context.

**Usage:**

```bash
riti config context delete <context-name>
```

**Examples:**

```bash
# Delete a context
riti config context delete old-context
```

---

### login

Login to OpenRiti CLI.

**Usage:**

```bash
riti login [flags]
```

**Flags:**

- `--client-credentials` - Use OAuth2 client credentials flow for authentication
- `--client-id` - OAuth2 client ID for service account authentication
- `--client-secret` - OAuth2 client secret for service account authentication
- `--credential` - Name to save the credential as in config

**Examples:**

```bash
# Interactive login (default PKCE flow)
riti login

# Service account login with client credentials
riti login --client-credentials --client-id <client-id> --client-secret <client-secret>
```

---

### logout

Logout from OpenRiti CLI.

**Usage:**

```bash
riti logout
```

**Examples:**

```bash
riti logout
```

---

### version

Print version information for both the CLI client and the OpenRiti server.

**Usage:**

```bash
riti version
```

**Examples:**

```bash
riti version
```

---

## Dependency Tunnelling

### remote

Tunnel one or more workloads' dependencies to your machine for local development. Resolves each workload's declared endpoint and resource dependencies for an environment, opens a local TCP listener for each one, and starts a subshell whose environment points at those listeners. See [Local Development](../developer-guide/local-development.md).

**Usage:**

```bash
riti remote <workload.yaml> [<workload.yaml>...] [flags]
```

**Flags:**

- `--env` - Target environment to resolve dependencies for (required)
- `-n, --namespace` - Namespace of the consuming component. Falls back to each workload file's `metadata.namespace`
- `--print-env` - Print the resolved env bindings and hold the tunnels open instead of spawning a subshell. Values read from the data plane are redacted, and on an interactive terminal `riti` asks once whether to print them in full
- `--show-secrets` - With `--print-env`, print those values in full with no prompt. Required to get real values out of a non-interactive `--print-env`, since a pipe cannot answer the prompt. Mutually exclusive with `--no-secrets`
- `--no-secrets` - Do not fetch Secret- or ConfigMap-backed dependency values. They are reported as unresolved instead, so no credential enters the local process
- `--local` - Wire a cross-linked dependency's provider component to a local `host:port` instead of tunnelling it (`component=host:port`, or `component@line=host:port` for a [release line](../developer-guide/deploying-applications/release-lines.md), repeatable)

**Examples:**

```bash
# Tunnel a workload's dependencies and drop into a subshell
riti remote my-service/workload.yaml --namespace default --env development

# Print bindings for use with direnv or an IDE run config, without a subshell
riti remote my-service/workload.yaml --env development --print-env

# Same, but print fetched Secret/ConfigMap values in full with no prompt
riti remote my-service/workload.yaml --env development --print-env --show-secrets

# Run two components locally, wiring one's dependency to the other's local port
riti remote comp1/workload.yaml comp2/workload.yaml \
  --local comp2=127.0.0.1:9091 --env development
```

:::note
`riti remote` requires the remote-connect feature to be enabled on the control plane and a remote-agent router on each data plane. See [Enabling Local Development](../platform-engineer-guide/local-development-setup.mdx).

Your role must grant `component:connect` for each endpoint dependency and `resource:connect` for each resource dependency, plus `resource:read-secrets` to resolve Secret-backed values.
:::

---

## Auditing

### auditlogs

Query the audit trail: who did what, from where, and whether it was allowed. The Observer that serves the trail is discovered from the control plane, so there is no plane to name. See [Audit Logging](../platform-engineer-guide/observability/audit-logging.mdx).

**Usage:**

```bash
riti auditlogs [flags]
```

**Aliases:** `audit-logs`, `auditlog`

Multi-value flags take comma-separated values. Values within one flag are OR-ed, and different flags must all match.

**Flags:**

_Time window and output_

- `--since` - Only return records newer than a relative duration like `30m`, `24h` or `7d` (default `24h`). Mutually exclusive with `--start`
- `--start` - Inclusive start of the window, in RFC 3339 (e.g. `2026-08-01T00:00:00Z`)
- `--end` - Exclusive end of the window, in RFC 3339 (default now)
- `--limit` - Maximum number of records to return, `1`-`1000` (default `100`)
- `--sort` - Order by event time: `desc` or `asc` (default `desc`)
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=event_time,result` (default `text`)
- `--search` - Only return records containing this text

_Actor_

- `--actor` - Actor IDs, the token claim set by `audit.actor.idClaim` (`sub` by default)
- `--actor-type` - Kinds of subject, e.g. `user`, `service_account`, `anonymous`
- `--issuer` - Token issuers. Pair with `--actor` where more than one identity provider is configured
- `--session-id` - Identity provider session IDs, joining the actions of one login
- `--entitlement` - Entitlement values such as group names

_Operation_

- `--action` - Semantic action names, e.g. `create_project`
- `--category` - Event categories: `management`, `authorization`, `access`
- `--result` - Outcomes: `success`, `failure`, `denied`
- `--surface` - API surfaces the call arrived through: `rest`, `mcp`
- `--producer` - Emitting services, e.g. `openriti-api`
- `--operation-id` - Canonical operation identifiers, e.g. `CreateProject`
- `--request-id` - Request correlation IDs
- `--event-id` - Audit record IDs
- `--source-ip` - Client addresses, matched exactly
- `--user-agent` - Client identifications, matched exactly. `--search` suits partial matches

_Target resource_

- `--resource-type` - Kinds of the target resource, e.g. `project`
- `--resource-name` - Names of the target resource
- `-n, --namespace` - OpenRiti namespaces
- `-p, --project` - Projects
- `-c, --component` - Components
- `--release-line` - [Release lines](../developer-guide/deploying-applications/release-lines.md) of the components
- `--resource` - Resources, the hierarchy level beside components
- `--env` - Environments as `<namespace>/<name>`. A bare name is qualified with `--namespace` when exactly one is given

A window may span at most 366 days. When it holds more records than `--limit`, the command says so on stderr and prints the `--start`/`--end` that fetch the next page.

**Examples:**

```bash
# Everything in the last 24 hours
riti auditlogs

# Denied requests in the last 7 days
riti auditlogs --since 7d --result denied

# What one user changed in a namespace, as JSON
riti auditlogs --actor alice@example.com --namespace acme-corp --category management -o json

# Activity in one environment over an absolute window
riti auditlogs --env acme-corp/production --start 2026-08-01T00:00:00Z --end 2026-09-01T00:00:00Z

# Changes to one release line of a component
riti auditlogs --component hello --release-line next

# The audit record for a request seen in an access log
riti auditlogs --since 30d --request-id 4f8c2e1a-...

# Select audit JSON fields
# Use . to select nested fields such as actor.id
riti auditlogs -o custom-columns=event_time,result,actor.id
```

:::note
Reading the trail requires the cluster-scoped `auditlogs:view` permission. The `--namespace`, `--project`, `--component`, `--resource` and `--env` filters narrow the result; they do not widen what you are authorized to read.
:::

---

## Resource Management

### apply

Apply a configuration file, directory, or standard input (`stdin`) stream to create or update OpenRiti resources.

**Usage:**

```bash
riti apply -f <file|dir|-> [flags]
```

**Flags:**

- `-f, --file` - Path to a YAML/JSON file, a directory containing resource definitions, or `-` to read from `stdin`
- `--dry-run` - Preview the resources that would be created or updated without modifying cluster state (performs basic metadata and existence checks only; does not submit the spec for full server-side validation)

**Examples:**

```bash
# Apply a namespace configuration
riti apply -f namespace.yaml

# Apply a component configuration
riti apply -f my-component.yaml

# Apply resources from the current directory and its subdirectories
riti apply -f .

# Stream a manifest from standard input
cat namespace.yaml | riti apply -f -

# Preview changes without mutating cluster state (basic metadata and existence checks only)
riti apply -f my-component.yaml --dry-run

# Pipe generated manifests into a dry-run preview (useful in CI/CD)
riti workload create --descriptor workload.yaml \
  -n acme-corp -p online-store -c product-catalog \
  --image ghcr.io/acme/product-catalog:v1.2.0 \
  | riti apply -f - --dry-run
```

:::note

- **`--dry-run` scope:** Performs an operation preview with basic metadata and existence checks without mutating cluster state. It does not submit the spec for full server-side validation against the control plane, so a passing dry run does not guarantee the manifest will be accepted on apply.

- **Create-only resources:** If a resource already exists and does not support updates (for example, `WorkflowRun`), `riti apply` emits a warning (`<kind>/<name>: resource already exists and cannot be updated (create-only resource)`) and skips updating it. This warning is also reported in `--dry-run` mode.
- **Empty `stdin`:** Passing `-f -` with empty standard input fails with `standard input is empty`.
- **ReleaseLine updates:** A `ReleaseLine` is sent to the component named in its `spec.owner`, and is created or updated as a whole.
  :::

---

### authzrole

Manage authorization roles in OpenRiti.

**Usage:**

```bash
riti authzrole <subcommand> [flags]
```

**Aliases:** `authzroles`, `ar`

#### authzrole list

List all authorization roles in a namespace.

**Usage:**

```bash
riti authzrole list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all authz roles in a namespace
riti authzrole list --namespace acme-corp
```

#### authzrole get

Get details of a specific authorization role.

**Usage:**

```bash
riti authzrole get [NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific authz role
riti authzrole get developer --namespace acme-corp
```

#### authzrole delete

Delete an authorization role.

**Usage:**

```bash
riti authzrole delete [NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete an authz role
riti authzrole delete developer --namespace acme-corp
```

---

### authzrolebinding

Manage authorization role bindings in OpenRiti.

**Usage:**

```bash
riti authzrolebinding <subcommand> [flags]
```

**Aliases:** `authzrolebindings`, `arb`

#### authzrolebinding list

List all authorization role bindings in a namespace.

**Usage:**

```bash
riti authzrolebinding list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all authz role bindings in a namespace
riti authzrolebinding list --namespace acme-corp
```

#### authzrolebinding get

Get details of a specific authorization role binding.

**Usage:**

```bash
riti authzrolebinding get [NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific authz role binding
riti authzrolebinding get dev-binding --namespace acme-corp
```

#### authzrolebinding delete

Delete an authorization role binding.

**Usage:**

```bash
riti authzrolebinding delete [NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete an authz role binding
riti authzrolebinding delete dev-binding --namespace acme-corp
```

---

### clusterauthzrole

Manage authorization cluster roles in OpenRiti.

**Usage:**

```bash
riti clusterauthzrole <subcommand> [flags]
```

**Aliases:** `clusterauthzroles`, `car`

#### clusterauthzrole list

List all authorization cluster roles.

**Usage:**

```bash
riti clusterauthzrole list
```

**Examples:**

```bash
# List all authz cluster roles
riti clusterauthzrole list
```

#### clusterauthzrole get

Get details of a specific authorization cluster role.

**Usage:**

```bash
riti clusterauthzrole get [NAME]
```

**Examples:**

```bash
# Get a specific authz cluster role
riti clusterauthzrole get platform-admin
```

#### clusterauthzrole delete

Delete an authorization cluster role.

**Usage:**

```bash
riti clusterauthzrole delete [NAME]
```

**Examples:**

```bash
# Delete an authz cluster role
riti clusterauthzrole delete platform-admin
```

---

### clusterauthzrolebinding

Manage authorization cluster role bindings in OpenRiti.

**Usage:**

```bash
riti clusterauthzrolebinding <subcommand> [flags]
```

**Aliases:** `clusterauthzrolebindings`, `carb`

#### clusterauthzrolebinding list

List all authorization cluster role bindings.

**Usage:**

```bash
riti clusterauthzrolebinding list
```

**Examples:**

```bash
# List all authz cluster role bindings
riti clusterauthzrolebinding list
```

#### clusterauthzrolebinding get

Get details of a specific authorization cluster role binding.

**Usage:**

```bash
riti clusterauthzrolebinding get [NAME]
```

**Examples:**

```bash
# Get a specific authz cluster role binding
riti clusterauthzrolebinding get admin-binding
```

#### clusterauthzrolebinding delete

Delete an authorization cluster role binding.

**Usage:**

```bash
riti clusterauthzrolebinding delete [NAME]
```

**Examples:**

```bash
# Delete an authz cluster role binding
riti clusterauthzrolebinding delete admin-binding
```

---

### clustercomponenttype

Manage cluster-scoped component types in OpenRiti.

**Usage:**

```bash
riti clustercomponenttype <subcommand> [flags]
```

**Aliases:** `cct`, `clustercomponenttypes`

#### clustercomponenttype list

List all cluster component types.

**Usage:**

```bash
riti clustercomponenttype list
```

**Examples:**

```bash
# List all cluster component types
riti clustercomponenttype list
```

#### clustercomponenttype get

Get details of a specific cluster component type.

**Usage:**

```bash
riti clustercomponenttype get [CLUSTER_COMPONENT_TYPE_NAME]
```

**Examples:**

```bash
# Get a specific cluster component type
riti clustercomponenttype get web-app
```

#### clustercomponenttype delete

Delete a cluster component type.

**Usage:**

```bash
riti clustercomponenttype delete [CLUSTER_COMPONENT_TYPE_NAME]
```

**Examples:**

```bash
# Delete a cluster component type
riti clustercomponenttype delete web-app
```

---

### clusterdataplane

Manage cluster-scoped data planes in OpenRiti.

**Usage:**

```bash
riti clusterdataplane <subcommand>
```

**Aliases:** `clusterdataplanes`, `cdp`

#### clusterdataplane list

List all cluster data planes.

**Usage:**

```bash
riti clusterdataplane list
```

**Examples:**

```bash
# List all cluster data planes
riti clusterdataplane list
```

#### clusterdataplane get

Get details of a specific cluster data plane.

**Usage:**

```bash
riti clusterdataplane get [CLUSTER_DATA_PLANE_NAME]
```

**Examples:**

```bash
# Get a specific cluster data plane
riti clusterdataplane get default
```

#### clusterdataplane delete

Delete a cluster data plane.

**Usage:**

```bash
riti clusterdataplane delete [CLUSTER_DATA_PLANE_NAME]
```

**Examples:**

```bash
# Delete a cluster data plane
riti clusterdataplane delete default
```

---

### clusterobservabilityplane

Manage cluster-scoped observability planes in OpenRiti.

**Usage:**

```bash
riti clusterobservabilityplane <subcommand>
```

**Aliases:** `clusterobservabilityplanes`, `cop`

#### clusterobservabilityplane list

List all cluster observability planes.

**Usage:**

```bash
riti clusterobservabilityplane list
```

**Examples:**

```bash
# List all cluster observability planes
riti clusterobservabilityplane list
```

#### clusterobservabilityplane get

Get details of a specific cluster observability plane.

**Usage:**

```bash
riti clusterobservabilityplane get [CLUSTER_OBSERVABILITY_PLANE_NAME]
```

**Examples:**

```bash
# Get a specific cluster observability plane
riti clusterobservabilityplane get default
```

#### clusterobservabilityplane delete

Delete a cluster observability plane.

**Usage:**

```bash
riti clusterobservabilityplane delete [CLUSTER_OBSERVABILITY_PLANE_NAME]
```

**Examples:**

```bash
# Delete a cluster observability plane
riti clusterobservabilityplane delete default
```

#### clusterobservabilityplane logs

Query [platform logs](../platform-engineer-guide/observability/platform-logs.mdx) collected by a cluster observability plane: OpenRiti's own components, the third-party infrastructure deployed alongside them, and the workloads running on the planes it watches. Entries are returned with no ownership check, so the command requires the cluster-scoped `platformlogs:view` permission.

**Usage:**

```bash
riti clusterobservabilityplane logs [CLUSTER_OBSERVABILITY_PLANE_NAME] [flags]
```

**Flags:**

- `--cluster` - Clusters the entries were collected from, as named on each cluster's logs collector (comma-separated)
- `--pod-namespace` - Kubernetes namespaces of the pods, e.g. `openriti-control-plane` (comma-separated)
- `--pod` - Pod names (comma-separated)
- `--container` - Container names within the pods (comma-separated)
- `-l, --selector` - Label selector over the pod labels, e.g. `openriti.dev/plane=controlplane`. Commas mean AND; equality-based selectors only
- `--level` - Log levels to include: `DEBUG`, `INFO`, `WARN`, `ERROR` (comma-separated)
- `--search` - Only return entries whose message contains this text
- `--since` - Only return logs newer than a relative duration (e.g., 5m, 1h, 24h). Default: 1h, maximum 30 days
- `--tail` - Number of lines to show from the end of the window
- `-f, --follow` - Follow the logs in real-time
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=timestamp,log` (default `text`)

**Examples:**

```bash
# Control plane components over the last 10 minutes
riti clusterobservabilityplane logs default --selector openriti.dev/plane=controlplane --since 10m

# A single container, followed
riti cop logs default --pod-namespace openriti-control-plane --container manager -f

# Errors from two clusters, as JSON
riti cop logs default --cluster cluster-a,cluster-b --level ERROR -o json

# One data plane instance
riti cop logs default -l openriti.dev/plane=dataplane,openriti.dev/plane-id=eu-1

# Print selected platform log attributes
riti clusterobservabilityplane logs default -o custom-columns=timestamp,level,podName,log

# Escape a literal period with \. and quote the argument so the shell keeps the backslash
riti clusterobservabilityplane logs default -o "custom-columns=labels.openriti\.dev/plane,log"
```

---

### clustertrait

Manage cluster-scoped traits in OpenRiti.

**Usage:**

```bash
riti clustertrait <subcommand> [flags]
```

**Aliases:** `clustertraits`

#### clustertrait list

List all cluster traits.

**Usage:**

```bash
riti clustertrait list
```

**Examples:**

```bash
# List all cluster traits
riti clustertrait list
```

#### clustertrait get

Get details of a specific cluster trait.

**Usage:**

```bash
riti clustertrait get [CLUSTER_TRAIT_NAME]
```

**Examples:**

```bash
# Get a specific cluster trait
riti clustertrait get ingress
```

#### clustertrait delete

Delete a cluster trait.

**Usage:**

```bash
riti clustertrait delete [CLUSTER_TRAIT_NAME]
```

**Examples:**

```bash
# Delete a cluster trait
riti clustertrait delete ingress
```

---

### clusterworkflow

Manage cluster-scoped workflows in OpenRiti.

**Usage:**

```bash
riti clusterworkflow <subcommand> [flags]
```

**Aliases:** `clusterworkflows`

#### clusterworkflow list

List all cluster workflows.

**Usage:**

```bash
riti clusterworkflow list
```

**Examples:**

```bash
# List all cluster workflows
riti clusterworkflow list
```

#### clusterworkflow get

Get details of a specific cluster workflow.

**Usage:**

```bash
riti clusterworkflow get [CLUSTER_WORKFLOW_NAME]
```

**Examples:**

```bash
# Get a specific cluster workflow
riti clusterworkflow get build-go
```

#### clusterworkflow delete

Delete a cluster workflow.

**Usage:**

```bash
riti clusterworkflow delete [CLUSTER_WORKFLOW_NAME]
```

**Examples:**

```bash
# Delete a cluster workflow
riti clusterworkflow delete build-go
```

#### clusterworkflow run

Run a cluster workflow with optional parameters. Requires `--namespace` to specify where the workflow run will be created.

**Usage:**

```bash
riti clusterworkflow run CLUSTER_WORKFLOW_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace where the workflow run will be created (required)
- `--set` - Workflow parameters (can be used multiple times)

**Examples:**

```bash
# Run a cluster workflow
riti clusterworkflow run dockerfile-builder --namespace acme-corp

# Run with parameters
riti clusterworkflow run dockerfile-builder --namespace acme-corp \
  --set spec.workflow.parameters.repository.url=https://github.com/example/repo
```

#### clusterworkflow logs

Get logs for a cluster workflow.

**Usage:**

```bash
riti clusterworkflow logs CLUSTER_WORKFLOW_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace where the workflow run exists (required)
- `-f, --follow` - Follow the logs in real-time
- `--since` - Only return logs newer than a relative duration (e.g., 5m, 1h, 24h)
- `--workflowrun` - Workflow run name (defaults to latest run)
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=timestamp,log` (default `text`)

**Examples:**

```bash
# Get logs for a cluster workflow
riti clusterworkflow logs dockerfile-builder --namespace acme-corp

# Follow logs in real-time
riti clusterworkflow logs dockerfile-builder --namespace acme-corp -f

# Get logs for a specific workflow run
riti clusterworkflow logs dockerfile-builder --namespace acme-corp --workflowrun build-run-1

# Print each entry as JSON
riti clusterworkflow logs dockerfile-builder --namespace acme-corp -o json

# Print selected workflow log attributes
riti clusterworkflow logs dockerfile-builder --namespace acme-corp -o custom-columns=timestamp,log
```

---

### clusterworkflowplane

Manage cluster-scoped workflow planes in OpenRiti.

**Usage:**

```bash
riti clusterworkflowplane <subcommand>
```

**Aliases:** `clusterworkflowplanes`, `cwp`

#### clusterworkflowplane list

List all cluster workflow planes.

**Usage:**

```bash
riti clusterworkflowplane list
```

**Examples:**

```bash
# List all cluster workflow planes
riti clusterworkflowplane list
```

#### clusterworkflowplane get

Get details of a specific cluster workflow plane.

**Usage:**

```bash
riti clusterworkflowplane get [CLUSTER_WORKFLOW_PLANE_NAME]
```

**Examples:**

```bash
# Get a specific cluster workflow plane
riti clusterworkflowplane get default
```

#### clusterworkflowplane delete

Delete a cluster workflow plane.

**Usage:**

```bash
riti clusterworkflowplane delete [CLUSTER_WORKFLOW_PLANE_NAME]
```

**Examples:**

```bash
# Delete a cluster workflow plane
riti clusterworkflowplane delete default
```

---

### component

Manage components in OpenRiti.

**Usage:**

```bash
riti component <subcommand> [flags]
```

**Aliases:** `comp`, `components`

#### component list

List all components in a project.

**Usage:**

```bash
riti component list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-p, --project` - Project name

**Examples:**

```bash
# List all components in a project
riti component list --namespace acme-corp --project online-store
```

#### component get

Get details of a specific component.

**Usage:**

```bash
riti component get [COMPONENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific component
riti component get product-catalog --namespace acme-corp
```

#### component delete

Delete a component.

**Usage:**

```bash
riti component delete [COMPONENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a component
riti component delete product-catalog --namespace acme-corp
```

#### component scaffold

Scaffold a Component YAML from ComponentType and Traits.

Use `--componenttype`/`--traits`/`--workflow` for namespace-scoped resources, or `--clustercomponenttype`/`--clustertraits`/`--clusterworkflow` for cluster-scoped resources. Each pair is mutually exclusive.

**Usage:**

```bash
riti component scaffold COMPONENT_NAME [flags]
```

**Flags:**

- `--componenttype` - Namespace-scoped component type in format `workloadType/componentTypeName` (e.g., `deployment/web-app`)
- `--clustercomponenttype` - Cluster-scoped component type in format `workloadType/componentTypeName`
- `--traits` - Comma-separated list of namespace-scoped Trait names to include
- `--clustertraits` - Comma-separated list of cluster-scoped ClusterTrait names to include
- `--workflow` - Namespace-scoped Workflow name
- `--clusterworkflow` - Cluster-scoped ClusterWorkflow name
- `-n, --namespace` - Namespace name (can be omitted if set in context)
- `-p, --project` - Project name (can be omitted if set in context)
- `-o, --output-file` - Write output to specified file instead of stdout
- `--skip-comments` - Skip section headers and field description comments for minimal output
- `--skip-optional` - Skip optional fields without defaults (show only required fields)

**Examples:**

```bash
# Scaffold using a cluster-scoped ClusterComponentType
riti component scaffold my-app --clustercomponenttype deployment/web-app

# Scaffold using a namespace-scoped ComponentType
riti component scaffold my-app --componenttype deployment/web-app

# Scaffold with cluster-scoped traits
riti component scaffold my-app --clustercomponenttype deployment/web-app --clustertraits storage,ingress

# Scaffold with cluster-scoped workflow
riti component scaffold my-app --clustercomponenttype deployment/web-app --clusterworkflow docker-build

# Output to file
riti component scaffold my-app --clustercomponenttype deployment/web-app -o my-app.yaml

# Minimal output without comments
riti component scaffold my-app --clustercomponenttype deployment/web-app --skip-comments --skip-optional
```

#### component deploy

Deploy or promote a component to an environment.

**Usage:**

```bash
riti component deploy [COMPONENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-p, --project` - Project name
- `--release` - Component release to deploy. With `--to`, binds this release instead of promoting the source environment's release
- `--to` - Target environment to promote to
- `--release-line` - Release line of the component. Defaults to its main line
- `--set` - Override values (can be used multiple times)
- `-o, --output` - Output format

**Examples:**

```bash
# Deploy latest release to root environment
riti component deploy api-service --namespace acme-corp --project online-store

# Deploy specific release
riti component deploy api-service --release api-service-20260126-143022-1

# Promote to next environment
riti component deploy api-service --to staging

# Deploy with overrides
riti component deploy api-service --set spec.componentTypeEnvironmentConfigs.replicas=3

# Promote a release line of the component
riti component deploy api-service --release-line next --to staging

# Roll a release line back in staging to an earlier release that it runs in the previous environment
riti component deploy api-service --release-line next --to staging --release api-service-next-89391e40-7978978bc9
```

#### component logs

Retrieve and display logs for a component from a specific environment.

**Usage:**

```bash
riti component logs COMPONENT_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-p, --project` - Project name
- `--env` - Environment where the component is deployed (e.g., dev, staging, production). If not specified, uses the lowest environment from the deployment pipeline
- `--container` - Container name to fetch logs from. Defaults to all containers
- `-f, --follow` - Follow the logs in real-time (streams new logs as they appear)
- `--since` - Only return logs newer than a relative duration (e.g., 5m, 1h, 24h). Default: 1h
- `--tail` - Number of lines to show from the end of logs (0 means no limit)
- `--release-line` - Release line of the component, or `main` for its main line. Without it, the main line's logs are shown
- `--all-release-lines` - Show the logs of every line of the component. Can't be combined with `--release-line`
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=timestamp,log` (default `text`)

**Examples:**

```bash
# Get logs for a component (auto-detects lowest environment)
riti component logs my-app --namespace acme-corp --project online-store

# Get logs from a specific environment
riti component logs my-app --env dev

# Get logs from the last 30 minutes
riti component logs my-app --env dev --since 30m

# Follow logs in real-time
riti component logs my-app --env dev -f

# Follow logs with custom since duration
riti component logs my-app --env dev -f --since 5m

# Get the last 100 lines of logs
riti component logs my-app --env dev --tail 100

# Get logs of one release line of a component
riti component logs my-app --release-line next

# Get logs of every line of a component
riti component logs my-app --all-release-lines

# Print each log entry as JSON, including metadata
riti component logs my-app -o json

# Print selected fields
# Use . to select nested fields such as metadata.podName
riti component logs my-app -o custom-columns=timestamp,level,metadata.podName,log

# Print logs from all release lines with the release line name
riti component logs my-app --all-release-lines -o custom-columns=timestamp,metadata.releaseLineName,log
```

#### component workflow

Manage workflows for a specific component.

##### component workflow run

Run a component's workflow.

**Usage:**

```bash
riti component workflow run [COMPONENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-p, --project` - Project name
- `--set` - Build parameters (can be used multiple times). Cannot be combined with a `--release-line` other than `main`
- `--release-line` - Release line to build. Defaults to the component's main line. The line's `workflow.parameters` are merged onto the component's workflow parameters

**Examples:**

```bash
# Run a component workflow
riti component workflow run api-service --namespace acme-corp --project online-store

# Run with parameters
riti component workflow run api-service --set spec.workflow.parameters.source.org=openriti

# Run the workflow for a release line of a component
riti component workflow run api-service --release-line next --namespace acme-corp
```

##### component workflow logs

Get logs for a component's workflow.

**Usage:**

```bash
riti component workflow logs [COMPONENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-f, --follow` - Follow the logs in real-time
- `--since` - Only return logs newer than a relative duration (e.g., 5m, 1h, 24h)
- `--workflowrun` - Workflow run name (defaults to latest run)
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=timestamp,log` (default `text`)

**Examples:**

```bash
# Get workflow logs for a component
riti component workflow logs api-service --namespace acme-corp

# Follow workflow logs
riti component workflow logs api-service -f

# Print each entry as JSON
riti component workflow logs api-service --namespace acme-corp -o json

# Print selected workflow log attributes
riti component workflow logs api-service --namespace acme-corp -o custom-columns=timestamp,log
```

#### component workflowrun

Manage workflow runs for a specific component.

##### component workflowrun list

List workflow runs for a component.

**Usage:**

```bash
riti component workflowrun list [COMPONENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all workflow runs for a component
riti component workflowrun list api-service --namespace acme-corp
```

##### component workflowrun logs

Get logs for a component's workflow run.

**Usage:**

```bash
riti component workflowrun logs [COMPONENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-f, --follow` - Follow the logs in real-time
- `--since` - Only return logs newer than a relative duration (e.g., 5m, 1h, 24h)
- `--workflowrun` - Workflow run name (defaults to latest run)
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=timestamp,log` (default `text`)

**Examples:**

```bash
# Get latest workflow run logs for a component
riti component workflowrun logs api-service --namespace acme-corp

# Get logs for a specific workflow run
riti component workflowrun logs api-service --workflowrun api-service-build-abc123

# Follow workflow run logs
riti component workflowrun logs api-service -f

# Print each entry as JSON
riti component workflowrun logs api-service --namespace acme-corp -o json

# Print selected workflow run log attributes
riti component workflowrun logs api-service --namespace acme-corp -o custom-columns=timestamp,log
```

#### component releaseline

Manage the [release lines](../developer-guide/deploying-applications/release-lines.md) of a component. Create or change lines by applying ReleaseLine resources with [`riti apply`](#apply). An update replaces the line's whole spec.

**Aliases:** `releaselines`, `rl`

##### component releaseline list

List the lines of a component, `main` first, with one row per line and environment, the bound release, and whether the binding is ready.

**Usage:**

```bash
riti component releaseline list COMPONENT_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List release lines for a component
riti component releaseline list my-component --namespace acme-corp

# Create or update release lines from a file
riti apply -f release-lines.yaml
```

##### component releaseline get

Get a release line of a component and display its details, including its status per environment, in YAML format.

**Usage:**

```bash
riti component releaseline get COMPONENT_NAME RELEASE_LINE_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
riti component releaseline get my-component next --namespace acme-corp
```

##### component releaseline delete

Delete a release line of a component. The line is undeployed from every environment, and its releases, Workload, and WorkflowRuns are removed. The component's other lines keep running.

**Usage:**

```bash
riti component releaseline delete COMPONENT_NAME RELEASE_LINE_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
riti component releaseline delete my-component next --namespace acme-corp
```

#### component exec

Open an interactive exec session to a component's running pod.

**Usage:**

```bash
riti component exec COMPONENT_NAME [-- COMMAND [args...]] [flags]
```

If no command is specified after `--`, defaults to `/bin/sh`. If `--env` is not specified, uses the lowest environment from the deployment pipeline.

**Flags:**

- `-n, --namespace` - Namespace name
- `-p, --project` - Project name
- `--env` - Environment name (e.g., dev, staging, production)
- `-c, --container` - Container name (defaults to first container)
- `-i, --stdin` - Pass stdin to the container
- `-t, --tty` - Allocate a pseudo-TTY
- `--release-line` - Release line of the component. Defaults to its main line

**Examples:**

```bash
# Interactive shell in a component's pod
riti component exec my-service -n acme-corp -p online-store -it

# Run a specific command
riti component exec my-service -n acme-corp -p online-store -- ls /app

# Specify environment and container
riti component exec my-service -n acme-corp -p online-store --env dev --container app -- curl localhost:8080/health

# Shell into a pod of one release line of a component
riti component exec my-service --release-line next -it
```

:::info Prerequisites
The `riti component exec` command requires WebSocket support on the control plane gateway. The OpenRiti control-plane Helm chart enables this by default (an `HTTPListenerPolicy` on the default gateway), so no manual setup is needed.

The user must also have the `component:exec` permission in their authorization role.
:::

---

### componentrelease

Manage component releases in OpenRiti.

**Usage:**

```bash
riti componentrelease <subcommand> [flags]
```

**Aliases:** `componentreleases`, `cr`

#### componentrelease generate

:::note
This subcommand only works in file-system mode. Set your context mode to `file-system` before using this command.
:::

Generate ComponentRelease resources from Component, Workload, ComponentType, and Trait definitions.

**Usage:**

```bash
riti componentrelease generate [flags]
```

**Flags:**

- `--all` - Process all resources
- `-p, --project` - Project name
- `-c, --component` - Component name (requires `--project`)
- `--release-line` - One [release line](../developer-guide/deploying-applications/release-lines.md) of `--component`, or `main` for its main line. Without it, `--component` covers its main line. `--all` and `--project` cover every line of each component
- `--output-path` - Custom output directory path
- `--dry-run` - Preview changes without writing files

**Examples:**

```bash
# Generate releases for all components
riti componentrelease generate --all

# Generate releases for all components in a specific project
riti componentrelease generate --project demo-project

# Generate release for a specific component (requires --project)
riti componentrelease generate --project demo-project --component greeter-service

# Dry run (preview without writing)
riti componentrelease generate --all --dry-run

# Custom output path
riti componentrelease generate --all --output-path /custom/path
```

#### componentrelease list

List all component releases for a specific component.

**Usage:**

```bash
riti componentrelease list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-p, --project` - Project name
- `-c, --component` - Component name

**Examples:**

```bash
# List all component releases for a component
riti componentrelease list --namespace acme-corp --project online-store --component product-catalog
```

#### componentrelease get

Get details of a specific component release.

**Usage:**

```bash
riti componentrelease get [COMPONENT_RELEASE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific component release
riti componentrelease get product-catalog-20260126-143022-1 --namespace acme-corp
```

#### componentrelease delete

Delete a component release.

**Usage:**

```bash
riti componentrelease delete [COMPONENT_RELEASE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a component release
riti componentrelease delete product-catalog-20260126-143022-1 --namespace acme-corp
```

---

### componenttype

Manage component types in OpenRiti.

**Usage:**

```bash
riti componenttype <subcommand> [flags]
```

**Aliases:** `ct`, `componenttypes`

#### componenttype list

List all component types available in a namespace.

**Usage:**

```bash
riti componenttype list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all component types in a namespace
riti componenttype list --namespace acme-corp
```

#### componenttype get

Get details of a specific component type.

**Usage:**

```bash
riti componenttype get [COMPONENT_TYPE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific component type
riti componenttype get web-app --namespace acme-corp
```

#### componenttype delete

Delete a component type.

**Usage:**

```bash
riti componenttype delete [COMPONENT_TYPE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a component type
riti componenttype delete web-app --namespace acme-corp
```

---

### dataplane

Manage data planes in OpenRiti.

**Usage:**

```bash
riti dataplane <subcommand> [flags]
```

**Aliases:** `dp`, `dataplanes`

#### dataplane list

List all data planes in a namespace.

**Usage:**

```bash
riti dataplane list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all data planes in a namespace
riti dataplane list --namespace acme-corp
```

#### dataplane get

Get details of a specific data plane.

**Usage:**

```bash
riti dataplane get [DATAPLANE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific data plane
riti dataplane get us-west-1 --namespace acme-corp
```

#### dataplane delete

Delete a data plane.

**Usage:**

```bash
riti dataplane delete [DATAPLANE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a data plane
riti dataplane delete us-west-1 --namespace acme-corp
```

---

### deploymentpipeline

Manage deployment pipelines in OpenRiti.

**Usage:**

```bash
riti deploymentpipeline <subcommand> [flags]
```

**Aliases:** `deppipe`, `deploymentpipelines`

#### deploymentpipeline list

List all deployment pipelines in a namespace.

**Usage:**

```bash
riti deploymentpipeline list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all deployment pipelines in a namespace
riti deploymentpipeline list --namespace acme-corp
```

#### deploymentpipeline get

Get details of a specific deployment pipeline.

**Usage:**

```bash
riti deploymentpipeline get [DEPLOYMENT_PIPELINE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific deployment pipeline
riti deploymentpipeline get default-pipeline --namespace acme-corp
```

#### deploymentpipeline delete

Delete a deployment pipeline.

**Usage:**

```bash
riti deploymentpipeline delete [DEPLOYMENT_PIPELINE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a deployment pipeline
riti deploymentpipeline delete default-pipeline --namespace acme-corp
```

---

### environment

Manage environments in OpenRiti.

**Usage:**

```bash
riti environment <subcommand> [flags]
```

**Aliases:** `env`, `environments`, `envs`

#### environment list

List all environments in a namespace.

**Usage:**

```bash
riti environment list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all environments in a namespace
riti environment list --namespace acme-corp
```

#### environment get

Get details of a specific environment.

**Usage:**

```bash
riti environment get [ENVIRONMENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific environment
riti environment get dev --namespace acme-corp
```

#### environment delete

Delete an environment.

**Usage:**

```bash
riti environment delete [ENVIRONMENT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete an environment
riti environment delete dev --namespace acme-corp
```

---

### namespace

Manage namespaces in OpenRiti.

**Usage:**

```bash
riti namespace <subcommand> [flags]
```

**Aliases:** `ns`, `namespaces`

#### namespace list

List all namespaces.

**Usage:**

```bash
riti namespace list
```

**Examples:**

```bash
# List all namespaces
riti namespace list
```

#### namespace get

Get details of a specific namespace.

**Usage:**

```bash
riti namespace get [NAMESPACE_NAME]
```

**Examples:**

```bash
# Get a specific namespace
riti namespace get acme-corp
```

#### namespace delete

Delete a namespace.

**Usage:**

```bash
riti namespace delete [NAMESPACE_NAME]
```

**Examples:**

```bash
# Delete a namespace
riti namespace delete acme-corp
```

---

### observabilityalertsnotificationchannel

Manage observability alerts notification channels in OpenRiti.

A channel references its secret values, such as SMTP credentials and webhook header values, by the name of a SecretReference and one of its keys. Create them in the secret store of the channel's observability plane with [`riti secret create`](#secret-create) and `--target-plane ClusterObservabilityPlane/<name>` (or `ObservabilityPlane/<name>` for a namespaced plane). Referencing a Kubernetes Secret by name still works but is deprecated.

**Usage:**

```bash
riti observabilityalertsnotificationchannel <subcommand> [flags]
```

**Aliases:** `oanc`, `obsnotificationchannel`, `observabilityalertsnotificationchannels`

#### observabilityalertsnotificationchannel list

List all observability alerts notification channels in a namespace, with each channel's type, environment, `Ready` reason (`STATUS`), and `SecretsReady` reason (`SECRETS`). Channels that still reference Kubernetes Secrets show `DeprecatedKubernetesSecret` in the `SECRETS` column.

**Usage:**

```bash
riti observabilityalertsnotificationchannel list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all notification channels in a namespace
riti observabilityalertsnotificationchannel list --namespace acme-corp
```

#### observabilityalertsnotificationchannel get

Get details of a specific notification channel.

**Usage:**

```bash
riti observabilityalertsnotificationchannel get [CHANNEL_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific notification channel
riti observabilityalertsnotificationchannel get slack-alerts --namespace acme-corp
```

#### observabilityalertsnotificationchannel delete

Delete a notification channel.

**Usage:**

```bash
riti observabilityalertsnotificationchannel delete [CHANNEL_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a notification channel
riti observabilityalertsnotificationchannel delete slack-alerts --namespace acme-corp
```

---

### observabilityplane

Manage observability planes in OpenRiti.

**Usage:**

```bash
riti observabilityplane <subcommand> [flags]
```

**Aliases:** `op`, `observabilityplanes`

#### observabilityplane list

List all observability planes in a namespace.

**Usage:**

```bash
riti observabilityplane list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all observability planes in a namespace
riti observabilityplane list --namespace acme-corp
```

#### observabilityplane get

Get details of a specific observability plane.

**Usage:**

```bash
riti observabilityplane get [OBSERVABILITYPLANE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific observability plane
riti observabilityplane get default --namespace acme-corp
```

#### observabilityplane delete

Delete an observability plane.

**Usage:**

```bash
riti observabilityplane delete [OBSERVABILITYPLANE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete an observability plane
riti observabilityplane delete default --namespace acme-corp
```

#### observabilityplane logs

Query [platform logs](../platform-engineer-guide/observability/platform-logs.mdx) collected by a namespace-scoped observability plane. Takes the same flags as [clusterobservabilityplane logs](#clusterobservabilityplane-logs), plus `-n, --namespace` for the OpenRiti namespace that holds the plane resource (not the pods' namespace, which is `--pod-namespace`). Requires the cluster-scoped `platformlogs:view` permission.

**Usage:**

```bash
riti observabilityplane logs [OBSERVABILITYPLANE_NAME] -n <namespace> [flags]
```

**Examples:**

```bash
# Control plane components over the last 10 minutes
riti observabilityplane logs primary-observabilityplane --namespace acme-corp \
  --selector openriti.dev/plane=controlplane --since 10m

# Errors from one pod, followed
riti op logs primary-observabilityplane -n acme-corp --pod controller-manager-7f58b689b5-pwsb5 --level ERROR -f

# Print each entry as JSON
riti observabilityplane logs primary-observabilityplane --namespace acme-corp -o json

# Print selected platform log attributes
riti observabilityplane logs primary-observabilityplane --namespace acme-corp -o custom-columns=timestamp,level,podName,log

# Escape a literal period with \. and quote the argument so the shell keeps the backslash
riti observabilityplane logs primary-observabilityplane --namespace acme-corp -o "custom-columns=labels.openriti\.dev/plane,log"
```

---

### project

Manage projects in OpenRiti.

**Usage:**

```bash
riti project <subcommand> [flags]
```

**Aliases:** `proj`, `projects`

#### project list

List all projects in a namespace.

**Usage:**

```bash
riti project list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all projects in a namespace
riti project list --namespace acme-corp
```

#### project get

Get details of a specific project.

**Usage:**

```bash
riti project get [PROJECT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific project
riti project get online-store --namespace acme-corp
```

#### project delete

Delete a project.

**Usage:**

```bash
riti project delete [PROJECT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a project
riti project delete online-store --namespace acme-corp
```

---

### releasebinding

Manage release bindings in OpenRiti.

**Usage:**

```bash
riti releasebinding <subcommand> [flags]
```

**Aliases:** `releasebindings`, `rb`

#### releasebinding generate

:::note
This subcommand only works in file-system mode. Set your context mode to `file-system` before using this command.
:::

Generate ReleaseBinding resources that bind component releases to environments.

**Usage:**

```bash
riti releasebinding generate [flags]
```

**Flags:**

- `-e, --target-env` - Target environment for the release binding (required)
- `--use-pipeline` - Deployment pipeline name for environment validation (required)
- `--all` - Process all resources
- `-p, --project` - Project name
- `-c, --component` - Component name (requires `--project`)
- `--component-release` - Explicit component release name (only valid with `--project` and `--component`)
- `--release-line` - One [release line](../developer-guide/deploying-applications/release-lines.md) of `--component`, or `main` for its main line. Without it, `--component` covers its main line. `--all` and `--project` cover every line of each component
- `--output-path` - Custom output directory path
- `--dry-run` - Preview changes without writing files

**Examples:**

```bash
# Generate bindings for all components in development environment
riti releasebinding generate --target-env development --use-pipeline default-pipeline --all

# Generate bindings for all components in a specific project
riti releasebinding generate --target-env staging --use-pipeline default-pipeline \
  --project demo-project

# Generate binding for a specific component
riti releasebinding generate --target-env production --use-pipeline default-pipeline \
  --project demo-project --component greeter-service

# Generate binding with explicit component release
riti releasebinding generate --target-env production --use-pipeline default-pipeline \
  --project demo-project --component greeter-service \
  --component-release greeter-service-20251222-3

# Dry run (preview without writing)
riti releasebinding generate --target-env development --use-pipeline default-pipeline \
  --all --dry-run

# Custom output path
riti releasebinding generate --target-env development --use-pipeline default-pipeline \
  --all --output-path /custom/path
```

#### releasebinding list

List all release bindings for a specific component.

**Usage:**

```bash
riti releasebinding list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-p, --project` - Project name
- `-c, --component` - Component name

**Examples:**

```bash
# List all release bindings for a component
riti releasebinding list --namespace acme-corp --project online-store --component product-catalog
```

#### releasebinding get

Get details of a specific release binding.

**Usage:**

```bash
riti releasebinding get [RELEASE_BINDING_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific release binding
riti releasebinding get product-catalog-dev-binding --namespace acme-corp
```

#### releasebinding delete

Delete a release binding.

**Usage:**

```bash
riti releasebinding delete [RELEASE_BINDING_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a release binding
riti releasebinding delete product-catalog-dev-binding --namespace acme-corp
```

---

### secret

Manage secrets that are pushed to a target plane's external secret store.

**Usage:**

```bash
riti secret <subcommand> [flags]
```

**Aliases:** `secrets`

The read paths (`list`, `get`) surface only secrets that target a plane. The write paths (`create`, `update`, `delete`) call the secret API which provisions, mutates, or removes the secret on the target plane's external secret store.

#### secret list

List secrets in a namespace.

**Usage:**

```bash
riti secret list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all secrets in a namespace
riti secret list --namespace acme-corp
```

#### secret get

Get a secret and display its details in YAML format.

**Usage:**

```bash
riti secret get [SECRET_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a secret
riti secret get my-secret --namespace acme-corp
```

#### secret create

Create a secret of the specified type on a target plane. The create command groups three subcommands that share common flags:

- `-n, --namespace` - Namespace name
- `--target-plane` - Target plane in `Kind/Name` form (e.g. `DataPlane/dp-prod`). Kind is one of `DataPlane`, `ClusterDataPlane`, `WorkflowPlane`, `ClusterWorkflowPlane`, `ObservabilityPlane`, or `ClusterObservabilityPlane`
- `--category` - Secret category: `generic` (default) or `git-credentials`
- `--from-literal` - `key=value` literal (repeatable)
- `--from-file` - `key=path` or `path` (repeatable). Key defaults to the filename.
- `--from-env-file` - Path to a `KEY=VALUE` env file (repeatable)

##### secret create generic

Create an Opaque secret from literals, files, or env files. Use `--type` to create a typed Kubernetes secret (e.g. `kubernetes.io/basic-auth`, `kubernetes.io/ssh-auth`) while still sourcing data the same way.

**Usage:**

```bash
riti secret create generic [SECRET_NAME] [flags]
```

**Flags:**

- Common create flags listed above
- `--type` - Kubernetes secret type override (e.g. `kubernetes.io/basic-auth`)

**Examples:**

```bash
# Create an Opaque secret from literal values
riti secret create generic db-creds \
  --namespace acme-corp \
  --target-plane DataPlane/dp-prod \
  --from-literal=username=admin \
  --from-literal=password=s3cret

# Create a basic-auth secret
riti secret create generic basic --type=kubernetes.io/basic-auth \
  --namespace acme-corp --target-plane DataPlane/dp-prod \
  --from-literal=username=admin --from-literal=password=s3cret

# Create SMTP credentials for a notification channel in the observability plane's secret store
riti secret create generic smtp-auth \
  --namespace acme-corp --target-plane ClusterObservabilityPlane/default \
  --from-literal=username=alerts --from-literal=password=s3cret

# Create a git-credentials category secret
riti secret create generic github-pat \
  --namespace acme-corp --target-plane DataPlane/dp-prod \
  --category git-credentials \
  --from-literal=username=git --from-literal=password=ghp_xxx
```

##### secret create docker-registry

Create a `kubernetes.io/dockerconfigjson` secret from registry credentials.

**Usage:**

```bash
riti secret create docker-registry [SECRET_NAME] [flags]
```

**Flags:**

- Common create flags listed above
- `--docker-server` - Docker registry server URL
- `--docker-username` - Docker registry username
- `--docker-password` - Docker registry password
- `--docker-email` - Docker registry email (optional)

**Examples:**

```bash
# Create a Docker registry secret
riti secret create docker-registry regcred \
  --namespace acme-corp --target-plane DataPlane/dp-prod \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=jdoe --docker-password=hunter2 \
  --docker-email=jdoe@example.com
```

##### secret create tls

Create a `kubernetes.io/tls` secret from a certificate and key pair.

**Usage:**

```bash
riti secret create tls [SECRET_NAME] [flags]
```

**Flags:**

- Common create flags listed above
- `--cert` - Path to PEM-encoded certificate file
- `--key` - Path to PEM-encoded private key file

**Examples:**

```bash
# Create a TLS secret
riti secret create tls my-tls \
  --namespace acme-corp --target-plane DataPlane/dp-prod \
  --cert=./tls.crt --key=./tls.key
```

#### secret update

Update the data of an existing secret.

By default the update merges: keys passed via `--from-literal`, `--from-file`, or `--from-env-file` are set or added, and every other existing key is left unchanged. Use `--replace` to set the data to exactly what the `--from-*` flags specify, pruning any keys not listed.

The secret type, target plane, and category cannot be changed. To change them, delete the secret with `riti secret delete` and recreate it with `riti secret create`.

**Usage:**

```bash
riti secret update [SECRET_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `--from-literal` - `key=value` literal to set (repeatable)
- `--from-file` - `key=path` or `path` to set (repeatable). Key defaults to the filename.
- `--from-env-file` - Path to a `KEY=VALUE` env file (repeatable)
- `--replace` - Replace the secret data with exactly the `--from-*` keys, pruning all others

**Examples:**

```bash
# Rotate one key, keep the rest
riti secret update db-creds --namespace acme-corp \
  --from-literal=password=n3ws3cret

# Add a key from a file
riti secret update db-creds --namespace acme-corp \
  --from-file=ca.crt=./ca.crt

# Replace the data with exactly these keys
riti secret update db-creds --namespace acme-corp --replace \
  --from-literal=username=admin --from-literal=password=n3ws3cret
```

#### secret delete

Delete a secret from the external secret store.

**Usage:**

```bash
riti secret delete [SECRET_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a secret
riti secret delete my-secret --namespace acme-corp
```

---

### secretreference

Manage secret references in OpenRiti.

**Usage:**

```bash
riti secretreference <subcommand> [flags]
```

**Aliases:** `sr`, `secretreferences`, `secretref`

#### secretreference list

List all secret references in a namespace.

**Usage:**

```bash
riti secretreference list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all secret references in a namespace
riti secretreference list --namespace acme-corp
```

#### secretreference get

Get details of a specific secret reference.

**Usage:**

```bash
riti secretreference get [SECRET_REFERENCE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific secret reference
riti secretreference get db-credentials --namespace acme-corp
```

#### secretreference delete

Delete a secret reference.

**Usage:**

```bash
riti secretreference delete [SECRET_REFERENCE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a secret reference
riti secretreference delete db-credentials --namespace acme-corp
```

---

### trait

Manage traits in OpenRiti.

**Usage:**

```bash
riti trait <subcommand> [flags]
```

**Aliases:** `traits`

#### trait list

List all traits available in a namespace.

**Usage:**

```bash
riti trait list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all traits in a namespace
riti trait list --namespace acme-corp
```

#### trait get

Get details of a specific trait.

**Usage:**

```bash
riti trait get [TRAIT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific trait
riti trait get ingress --namespace acme-corp
```

#### trait delete

Delete a trait.

**Usage:**

```bash
riti trait delete [TRAIT_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a trait
riti trait delete ingress --namespace acme-corp
```

---

### workflow

Manage workflows in OpenRiti.

**Usage:**

```bash
riti workflow <subcommand> [flags]
```

**Aliases:** `wf`, `workflows`

#### workflow list

List all workflows available in a namespace.

**Usage:**

```bash
riti workflow list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all workflows in a namespace
riti workflow list --namespace acme-corp
```

#### workflow get

Get details of a specific workflow.

**Usage:**

```bash
riti workflow get [WORKFLOW_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific workflow
riti workflow get database-migration --namespace acme-corp
```

#### workflow run

Run a workflow with optional parameters.

**Usage:**

```bash
riti workflow run WORKFLOW_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `--set` - Workflow parameters (can be used multiple times)

**Examples:**

```bash
# Run a workflow
riti workflow run database-migration --namespace acme-corp

# Run with parameters
riti workflow run github-stats-report --namespace acme-corp --set spec.workflow.parameters.source.org=openriti --set spec.workflow.parameters.output.format=json
```

#### workflow logs

Get logs for a workflow.

**Usage:**

```bash
riti workflow logs WORKFLOW_NAME [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-f, --follow` - Follow the logs in real-time
- `--since` - Only return logs newer than a relative duration (e.g., 5m, 1h, 24h)
- `--workflowrun` - Workflow run name (defaults to latest run)
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=timestamp,log` (default `text`)

**Examples:**

```bash
# Get logs for a workflow
riti workflow logs database-migration --namespace acme-corp

# Follow logs in real-time
riti workflow logs database-migration --namespace acme-corp -f

# Get logs for a specific workflow run
riti workflow logs database-migration --workflowrun migration-run-1

# Print each entry as JSON
riti workflow logs database-migration --namespace acme-corp -o json

# Print selected workflow log attributes
riti workflow logs database-migration --namespace acme-corp -o custom-columns=timestamp,log
```

#### workflow delete

Delete a workflow.

**Usage:**

```bash
riti workflow delete [WORKFLOW_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a workflow
riti workflow delete database-migration --namespace acme-corp
```

---

### workflowplane

Manage workflow planes in OpenRiti.

**Usage:**

```bash
riti workflowplane <subcommand> [flags]
```

**Aliases:** `wp`, `workflowplanes`

#### workflowplane list

List all workflow planes in a namespace.

**Usage:**

```bash
riti workflowplane list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all workflow planes in a namespace
riti workflowplane list --namespace acme-corp
```

#### workflowplane get

Get details of a specific workflow plane.

**Usage:**

```bash
riti workflowplane get [WORKFLOWPLANE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific workflow plane
riti workflowplane get default --namespace acme-corp
```

#### workflowplane delete

Delete a workflow plane.

**Usage:**

```bash
riti workflowplane delete [WORKFLOWPLANE_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a workflow plane
riti workflowplane delete default --namespace acme-corp
```

---

### workflowrun

Manage workflow runs in OpenRiti.

**Usage:**

```bash
riti workflowrun <subcommand> [flags]
```

**Aliases:** `wr`, `workflowruns`

#### workflowrun list

List all workflow runs in a namespace.

**Usage:**

```bash
riti workflowrun list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# List all workflow runs in a namespace
riti workflowrun list --namespace acme-corp
```

#### workflowrun get

Get details of a specific workflow run.

**Usage:**

```bash
riti workflowrun get [WORKFLOW_RUN_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific workflow run
riti workflowrun get migration-run-1 --namespace acme-corp
```

#### workflowrun logs

Get logs for a workflow run.

**Usage:**

```bash
riti workflowrun logs [WORKFLOW_RUN_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name
- `-f, --follow` - Follow the logs in real-time
- `--since` - Only return logs newer than a relative duration (e.g., 5m, 1h, 24h)
- `-o, --output` - [Output format](#log-output-formats): `text`, `json` (one object per line), or `custom-columns=FIELD,...`. e.g. `custom-columns=timestamp,log` (default `text`)

**Examples:**

```bash
# Get logs for a workflow run
riti workflowrun logs migration-run-1 --namespace acme-corp

# Follow logs in real-time
riti workflowrun logs migration-run-1 --namespace acme-corp -f

# Print each entry as JSON
riti workflowrun logs migration-run-1 --namespace acme-corp -o json

# Print selected workflow run log attributes
riti workflowrun logs migration-run-1 --namespace acme-corp -o custom-columns=timestamp,log
```

---

### workload

Manage workloads in OpenRiti.

**Usage:**

```bash
riti workload <subcommand> [flags]
```

**Aliases:** `wl`, `workloads`

#### workload create

Create a workload from a descriptor file.

**Usage:**

```bash
riti workload create [flags]
```

**Flags:**

- `--name` - Name of the workload
- `-n, --namespace` - Namespace name
- `-p, --project` - Project name
- `-c, --component` - Component name
- `--release-line` - [Release line](../developer-guide/deploying-applications/release-lines.md) of the component the workload belongs to. Defaults to its main line
- `--image` - Docker image name (e.g., `product-catalog:latest`)
- `--descriptor` - Path to the workload descriptor file
- `-o, --output` - Output format (`yaml`)
- `--dry-run` - Preview changes without writing files
- `--mode` - Operational mode: `api-server` (default) or `file-system`
- `--root-dir` - Root directory path for file-system mode (defaults to current directory)

**Examples:**

```bash
# Create a workload from a descriptor
riti workload create --name my-workload --namespace acme-corp --project online-store \
  --component product-catalog --descriptor workload.yaml

# Create a workload from an image
riti workload create --name my-workload --namespace acme-corp --project online-store \
  --component product-catalog --image product-catalog:latest

# Dry run to preview
riti workload create --name my-workload --namespace acme-corp --project online-store \
  --component product-catalog --descriptor workload.yaml --dry-run
```

#### workload list

List all workloads in a namespace.

**Usage:**

```bash
riti workload list [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

:::note
The `workload list` command does not currently support `--project` or `--component` filtering flags. It returns all workloads in the namespace.
:::

**Examples:**

```bash
# List all workloads in a namespace
riti workload list --namespace acme-corp
```

#### workload get

Get details of a specific workload.

**Usage:**

```bash
riti workload get [WORKLOAD_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Get a specific workload
riti workload get my-workload --namespace acme-corp
```

#### workload delete

Delete a workload.

**Usage:**

```bash
riti workload delete [WORKLOAD_NAME] [flags]
```

**Flags:**

- `-n, --namespace` - Namespace name

**Examples:**

```bash
# Delete a workload
riti workload delete my-workload --namespace acme-corp
```

## Log output formats

Log commands support `-o text` (default), `-o json` (one object per line), and `-o custom-columns=FIELD,...` to select a comma-separated list of fields.

Workflow log entries have `timestamp` and `log`. Archived entries also have `level` when the logs adapter provides one.

For custom columns:

- Field names are case-sensitive and match the keys in the command's `-o json` output.
- Use `.` to select nested fields, such as `metadata.podName`, and `\.` for literal periods in keys. Quote the argument to preserve the backslash, e.g. `-o "custom-columns=labels.openriti\.dev/plane,log"` for platform logs.
- Missing or null fields print `-`.
- Values are printed in the requested order, separated by tabs, with no header row.
- Named columns (`NAME:path`) are not supported.
