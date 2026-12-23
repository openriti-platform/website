---
title: Running Workflows
description: How to trigger and monitor WorkflowRuns
---

# Running Workflows

WorkflowRuns are how you trigger and track workflow executions. This guide covers creating, monitoring, and managing WorkflowRuns.

## Creating a WorkflowRun

A WorkflowRun references a Workflow and provides parameter values:

```yaml
apiVersion: openriti.dev/v1alpha1
kind: WorkflowRun
metadata:
  name: my-workflow-run-01
  namespace: default
spec:
  workflow:
    kind: ClusterWorkflow
    name: github-stats-report
    parameters:
      source:
        org: "openriti"
        repo: "openriti"
```

Apply it:

```bash
riti apply -f workflowrun.yaml
```

:::note
`WorkflowRun` is a create-only resource. Re-applying an existing `WorkflowRun` with `riti apply` emits a warning (`workflowrun/<name>: resource already exists and cannot be updated (create-only resource)`) instead of modifying it. Use a distinct `metadata.name` for each run; you can also pass `--dry-run` (`riti apply -f workflowrun.yaml --dry-run`) to preview whether the resource would be created or already exists (note that `--dry-run` only checks basic metadata and existence and does not perform full server-side spec validation, so passing does not guarantee acceptance on apply).
:::

### Parameter Defaults

If a Workflow schema defines default values, you can omit those parameters in the WorkflowRun:

```yaml
spec:
  workflow:
    kind: ClusterWorkflow
    name: github-stats-report
    parameters:
      source:
        org: "myorg"
        # repo defaults to "openriti"
```

## Monitoring Execution

```bash
# List the WorkflowRuns in the namespace
riti workflowrun list

# View detailed status and conditions
riti workflowrun get my-workflow-run-01

# Follow the run's logs as it executes
riti workflowrun logs my-workflow-run-01 -f
```

### Conditions

WorkflowRuns track execution through conditions:

| Condition           | Description                             |
| ------------------- | --------------------------------------- |
| `WorkflowRunning`   | Argo Workflow is currently executing    |
| `WorkflowCompleted` | Workflow completed (success or failure) |
| `WorkflowSucceeded` | Workflow completed successfully         |
| `WorkflowFailed`    | Workflow failed or errored              |

### Task Status

The `status.tasks` field provides a vendor-neutral view of individual workflow steps:

```yaml
status:
  tasks:
    - name: checkout-source
      phase: Succeeded
      startedAt: "2024-01-15T10:28:00Z"
      completedAt: "2024-01-15T10:28:30Z"
    - name: build-image
      phase: Running
      startedAt: "2024-01-15T10:28:30Z"
```

Task phases: `Pending`, `Running`, `Succeeded`, `Failed`, `Skipped`, `Error`.

## Cleanup

### Manual Deletion

```bash
kubectl delete workflowrun my-workflow-run-01
```

This automatically cleans up all resources created in the workflow plane (Argo Workflow, ExternalSecrets, ConfigMaps, etc.).

### Automatic TTL-based Cleanup

If the Workflow defines `ttlAfterCompletion`, completed runs are automatically deleted after the specified duration. The TTL is copied from the Workflow to the WorkflowRun at creation time.

## See Also

- [Creating Workflows](./creating-workflows.mdx) — How to define Workflows
- [CI Governance](./ci-governance.md) — CI workflow labels, governance, and configuration
- [WorkflowRun API Reference](../../reference/api/application/workflowrun.md) — Full resource specification
