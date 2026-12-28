# Salesforce Development for Codex in VS Code

Use this skill to plan, review, implement and test Lightning Web Components, Apex classes, triggers and Salesforce DX metadata. It also helps prepare deployments. It does not manage CRM records or sales reports.

## Quick start

Open your Salesforce DX project in VS Code and start a new Codex conversation. With the automatic rule below installed, try this prompt without naming the skill.

> Review the current file. Tell me which Salesforce development rules apply and flag any governor-limit risks. Leave the files unchanged.

You can also invoke the skill explicitly with `$salesforce-dev`.

| Goal | Example prompt |
| --- | --- |
| Gather requirements | I will describe the feature in stages. Summarize each stage and ask about missing details. |
| Review an approach | Explain how to display related Contacts on an Account page. Include the permission requirements. |
| Implement locally | Create a responsive LWC for the agreed Contact list and add Jest tests. |
| Fix a trigger | Update the existing Account handler to avoid duplicate processing. Add a test with 201 records. |
| Prepare for release | Review my changes and show the target sandbox, components, tests and deployment command. Stop before deploying. |

## Install in VS Code

Use Windows PowerShell 5.1 or PowerShell 7 on the machine running Codex. Install the Codex extension in VS Code first. For org operations, install Salesforce CLI (`sf`) and authenticate separately. The installer does not sign in, deploy, change execution policy or require administrator rights.

1. Extract the complete ZIP. Open a PowerShell terminal in the folder containing [Install.ps1](Install.ps1) and SKILL.md.
2. Review the script. Preview the destination and then install.

```powershell
.\Install.ps1 -WhatIf
.\Install.ps1
```

3. Start a new Codex chat in a project containing `sfdx-project.json` and try the quick-start prompt. Ask Codex which skill it loaded. Legacy projects with `package.xml` alongside Salesforce source are also recognized.

If Windows blocks the script, verify the source and follow your team's script signing policy. If activation is missing, check the active Codex profile and [instruction precedence](https://developers.openai.com/codex/guides/agents-md/). The rule applies to other Codex clients sharing this profile too.

### What changes

The script copies the skill under `$HOME\.codex\skills\salesforce-dev` or the corresponding `CODEX_HOME` location. It appends one marked section to the profile's UTF-8 `AGENTS.md`, using a nonempty `AGENTS.override.md` instead when present. It preserves existing instructions and recognizes the original manual rule. Keep the extracted installer for updates.

Run the installer again to update the bundled skill files. It backs up changed existing files under `backups/salesforce-dev` in the profile and prints the backup path. Review local customizations before updating. Existing activation rules are left intact.

To uninstall, remove only the block between the salesforce-dev start and end comments, including the comments, and remove the installed skill folder after saving any customizations. If you used the older manual setup, remove its Salesforce section instead. Restore previous files from the printed backup path if needed.

## What to expect

- **Discussion and review** stay in prose until you explicitly request code or implementation. Asking to see code alone leaves files unchanged.
- **Implementation** starts with existing metadata and exact API names. The skill favors native Salesforce components, responsive layouts, least privilege, bulk operations and tests.
- **Apex logging** depends on an existing `ExceptionHandlingQueableClass` with the expected constructor. The skill checks this dependency before using it. The ZIP contains no Apex logger.
- **Deployment** requires a separate approval after Codex presents the target org, scope, risks and test plan. Changed scope or target requires fresh approval. These are instructions for Codex, not an org-level permission control.

## Customize the skill

Edit the installed files to change future behavior. Update your distribution copy separately when sharing changes.

| File | What it controls |
| --- | --- |
| [SKILL.md](SKILL.md) | Shared workflow, code generation, validation and deployment approval |
| [references/lwc.md](references/lwc.md) | Component contracts, template expressions, brand colors, accessibility and Jest |
| [references/apex.md](references/apex.md) | Sharing, data access, trigger naming, recursion, logging and Apex tests |
| [agents/openai.yaml](agents/openai.yaml) | Display name, suggested prompt and implicit invocation |

To change which projects trigger the skill, edit the Salesforce section of your active global instructions file.

