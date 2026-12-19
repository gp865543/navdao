# Triage Labels

Default five canonical labels:

| Label | Purpose |
|------|--------|
| `needs-triage` | New issue, needs initial categorization |
| `needs-info` | Waiting for more information from reporter |
| `ready-for-agent` | Ready for automated agent to handle |
| `ready-for-human` | Ready for human to handle |
| `wontfix` | Won't be fixed (duplicate, won't-do, etc.) |

To create these labels in GitHub:

```bash
gh label create needs-triage --description "New issue, needs initial categorization"
gh label create needs-info --description "Waiting for more information from reporter"
gh label create ready-for-agent --description "Ready for automated agent to handle"
gh label create ready-for-human --description "Ready for human to handle"
gh label create wontfix --description "Won't be fixed"
```

Update this file if your repo uses different label names.