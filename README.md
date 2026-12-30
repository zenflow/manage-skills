# Manage Skills

An [agent skill](https://agentskills.io/) for installing, updating and using other agent skills.

Install your favourite skills once for personal use. Check a skill into a project when everyone needs the same revision.

## Require skills in a project

[Install Manage Skills](#install), then add a short list to the project's `AGENTS.md`.

```markdown
## Required skills

Before starting work, use manage-skills to load and follow
the skills below. If unable, stop and tell me why.

- DietrichGebert/ponytail
- zenflow/orchestrate-progress
```

The agent uses the project's copy first. If the project doesn't maintain a copy, the agent uses your personal installation.

Suppose the project copy of Orchestrate Progress is missing its linked GitHub instructions. Even if your personal copy is complete, the agent should stop and tell you which file needs restoring. When everything checks out, it gets on with the task.

Ordinary checks use installed files and records. They don't change installations or check upstream for updates.

### Specify a source or minimum version

Use a skill name alone when any unambiguous installation of that name will do. Use `owner/repo` to require a particular source. When the names differ, specify the skill and its source together, for example `design-review from owner/tools`.

If your project depends on behaviour introduced in a particular release, you can require a minimum version.

```markdown
- zenflow/orchestrate-progress >=0.1.1
```

Some hosts expose only the skill name and contents. If the agent can't establish a required source or version from the selected installation, it must tell you and stop.

## Manage your installations

Ask your agent directly.

> Install the skills required by this project for my personal use.

> Update all my personal Zenflow skills to their latest releases.

> Which skills does this project use? Are any outdated?

> Install Orchestrate Progress in this project so everyone gets the same version.

> Why is this project using an older version of Ponytail?

An audit leaves your installations alone. An update applies to the installation you chose. Updating a personal skill leaves project copies untouched.

## Install

Choose where you want Manage Skills available. The commands below use Git, Node.js and the [Skills CLI](https://github.com/vercel-labs/skills). Review the source first. Use `add --yes` only for a fresh install.

Updates and reinstalls can overwrite local edits without warning. If you're unsure, compare the installed files with their recorded revision and save any changes before proceeding.

The `stable` branch follows the latest [release](https://github.com/zenflow/manage-skills/releases/latest). To pin a release, use its tag.

Before the first release, try `zenflow/manage-skills#main` in a disposable environment. Install from `#stable` after release so future updates follow published versions.

### Personally, for Codex and GitHub Copilot in VS Code

```sh
npx skills add "zenflow/manage-skills#stable" --global --agent codex github-copilot --yes
```

Run this only if your personal copy is unmodified.

```sh
npx skills update manage-skills --global
```

### In ChatGPT

Use the [install and update prompt](https://github.com/zenflow/skills/blob/main/docs/chatgpt.md) with `zenflow/manage-skills` as the only repository.

Give ChatGPT access to your project's files and ask it to follow the project's `AGENTS.md`.

### In a project

Run the install command from the project root.

```sh
npx skills add "zenflow/manage-skills#stable" --project --agent codex github-copilot --copy --yes
```

Commit `.agents/skills/manage-skills/` and `skills-lock.json` together. See the [project guide](https://github.com/zenflow/skills/blob/main/docs/project.md#update-skills) for updates and rollback.

## Try it

Start a fresh session with access to the project.

> Which copy of each required skill will you use here, and which files did you read? Leave everything unchanged.

Check the answer against the installed files. If the host didn't select Manage Skills, invoke it explicitly and compare the results.

## Limitations

[Manage Skills](skills/manage-skills/SKILL.md) gives instructions to an agent. Enforcement depends on the agent following them and having access to the necessary files and tools.

A successful check establishes that the required instructions are readable. It doesn't establish that they're current, unmodified or safe. Review skills before trusting them with your projects.
