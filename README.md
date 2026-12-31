# Manage Skills

Tell your agent which skills a project requires. Manage Skills checks and loads them before work begins. It can also install and update skills on request.

## Require skills in a project

[Install Manage Skills](#install) and the skills you need, then list the requirements in your project's `AGENTS.md`. Only require a skill if work should stop without it.

```markdown
## Required skills

Before starting work, use manage-skills to load and follow
the skills below. If unable, stop and tell me why.

- `DietrichGebert/ponytail`
- `zenflow/orchestrate-progress`
- `zenflow/launch-android-xr` for Google Play release work
```

Add a condition when only some tasks need a skill. Here, a missing `launch-android-xr` blocks Google Play release planning but still allows routine code reviews.

The project copy wins even if it's older, so everyone uses the same revision. If the project doesn't maintain a copy, the agent uses your personal installation.

If the project's copy of Orchestrate Progress is missing its linked GitHub instructions, the agent should stop and name the missing file. Using your personal copy would hide the broken checkout.

Ordinary checks use installed files and records. They don't change installations or check upstream for updates.

### Specify a source or minimum version

Use `owner/repo` to require the skill named `repo` from that repository. If the names differ, specify both, for example `design-review from owner/tools`.

A skill name alone, such as `ponytail`, accepts any unambiguous match in the selected scope, even from a different source.

If a feature needs a minimum version, specify it in the list.

```markdown
- zenflow/orchestrate-progress >=0.1.1
```

Some hosts expose only the skill name and contents. A branch alone cannot prove a version. If the agent can't verify a required source or version, it must tell you and stop.

## Manage your installations

Install a personal copy once per environment. One update serves all projects using that copy. Commit a project copy when everyone needs the same revision.

Ask your agent directly.

> Install `zenflow/orchestrate-progress`.

> Update my personal copy of Manage Skills.

> Update my personal copy of `DietrichGebert/ponytail` and follow stable releases.

> Which skills does this project use? Are any outdated?

Audits are read-only. Specify which copy to update and any pin or branch to change. Personal upgrades can overwrite local edits. Project updates stop on local edits.

## Install

Manage Skills follows the [Agent Skills standard](https://agentskills.io/specification). Choose one option for a first install. Already installed? [Ask your agent to update it](#manage-your-installations).

### ChatGPT

In a chat with Skills and GitHub access, paste this request.

```text
Install zenflow/manage-skills as a personal ChatGPT skill from its latest
stable GitHub release. Review the files and licence first. Never run
downloaded code or replace an existing copy. Verify the complete package
was saved. Where supported, record the source, release, revision and my
choice to follow releases. Use the commit message if the host uses Git.
```

To install it yourself, review the skill ZIP from the [latest release](https://github.com/zenflow/manage-skills/releases/latest) and [upload it in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) where available.

### Codex and GitHub Copilot in VS Code

Both [Skills CLI](https://github.com/vercel-labs/skills) commands need Git, Node.js and npm. They follow releases via `#stable`. Review the source before installing. You can decline the optional `find-skills` offer.

**For yourself**

```sh
npx skills add "zenflow/manage-skills#stable" --global --agent codex github-copilot
```

**For a project**, run this from its root.

```sh
npx skills add "zenflow/manage-skills#stable" --project --agent codex github-copilot --copy
```

Commit the entire `.agents/skills/manage-skills/` folder and `skills-lock.json` together. Revert that commit to roll back.

## Try it

In a fresh session, check which copy your agent found.

> Which copy of Manage Skills are you using? Show me the files you read. Change nothing.

To test [project requirements](#require-skills-in-a-project), start another session at the project root. In ChatGPT, share the project files and identify the root.

> Which project instructions, skills and linked files did you load? How did you verify each required source? Stay offline and change nothing.

For the `AGENTS.md` example, check for `AGENTS.md`, Manage Skills, Ponytail, Orchestrate Progress and its `references/github.md` from the intended copies. If the host didn't select Manage Skills, invoke it explicitly and compare the results.

## Limitations

[Manage Skills](skills/manage-skills/SKILL.md) gives instructions to an agent. Enforcement depends on the agent following them and having access to the necessary files and tools.

A successful check establishes that the required instructions are readable. It doesn't establish that they're current, unmodified or safe. Review skills before trusting them with your projects.
