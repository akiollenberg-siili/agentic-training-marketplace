# Agentic Training Marketplace

Copilot plugins used in the **Agentic Tools for Non-Developers** training (Siili × DNA).
For training use only — not for real product work.

## Plugins

| Plugin | Agent | Skills | Use it to |
|--------|-------|--------|-----------|
| `spec-writing` | `requirements-analyst` | `process-meeting-notes`, `write-feature-spec`, `write-user-stories` | Turn notes and interviews into feature specs and user stories |
| `spec-review` | `spec-reviewer` | `review-spec`, `data-classification-check` | Review a spec and check data before a pull request |

## Add the marketplace in the GitHub Copilot app

1. Open **Customize** in the sidebar and select **Plugins**.
2. Click the icon next to the marketplace dropdown to add a marketplace.
3. Paste the address of this repository:
   `https://dnae.ghe.com/ORG/agentic-training-marketplace`
4. Find **spec-writing** and **spec-review** in the list and click **Install**.
5. Start a session in the training repository, type `/agent` and select
   `requirements-analyst`.

You need read access to this repository and must be signed in to `dnae.ghe.com` in the app.

## Add the marketplace in Copilot CLI

```shell
copilot plugin marketplace add https://dnae.ghe.com/ORG/agentic-training-marketplace
copilot plugin install spec-writing@agentic-training-marketplace
copilot plugin install spec-review@agentic-training-marketplace
```

## Structure

```
.github/plugin/marketplace.json   # the catalogue: lists the plugins
plugins/
├── spec-writing/
│   ├── plugin.json               # plugin manifest
│   ├── agents/requirements-analyst.agent.md
│   └── skills/
│       ├── process-meeting-notes/SKILL.md
│       ├── write-feature-spec/SKILL.md (+ template.md)
│       └── write-user-stories/SKILL.md
└── spec-review/
    ├── plugin.json
    ├── agents/spec-reviewer.agent.md
    └── skills/
        ├── review-spec/SKILL.md
        └── data-classification-check/SKILL.md
```

## Maintaining

When you change a plugin, raise its `version` both in its `plugin.json` and in
`.github/plugin/marketplace.json`, so that users see an update.
