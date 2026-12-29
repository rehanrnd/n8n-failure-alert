# Workflow failure alert (n8n)

An error workflow that emails which workflow failed, at which node, with the error message and a link to the run.

![flow](flow.png)

## Import

1. In n8n: Workflows, then Import from File, and pick the JSON.
2. Add your own Gmail credential to the Gmail node, and replace the example addresses. No credential is included.
3. Replace the example addresses and IDs with yours.
4. Test with sample data before you rely on it.

## Use it

Open each workflow you care about, then Settings, then Error Workflow, and pick this one. It runs for failed production executions, not for manual test runs.
