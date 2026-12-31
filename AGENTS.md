# Maintaining this skill

Read and follow the [shared maintenance instructions](https://github.com/zenflow/skills/blob/main/docs/maintain.md) for edits, PRs and releases. Before editing, read `README.md` and the skill's `SKILL.md` on the current branch.

Preserve unrelated work. Treat examples as tests unless the user requests real action. Never commit credentials or private data.

Squash approved PRs with the checked PR title as the commit title. Include only intentional release highlights and footers. Verify the resulting commit and release run.

If a guide is unavailable, report which instructions or checks you couldn't verify.

## Maintain Manage Skills

Use [Ponytail](https://github.com/DietrichGebert/ponytail) and [Orchestrate Progress](https://github.com/zenflow/orchestrate-progress), including its GitHub workflow, when maintaining this repository.

Keep this repository maintainable without an installed copy of Manage Skills.

- Keep [the skill](skills/manage-skills/SKILL.md) self-contained and independent of other skills.
- Support personal and project installations equally. Keep project declarations short and stable as the skill evolves.
- Prefer existing host capabilities, the [Agent Skills standard](https://agentskills.io/specification) and the [Skills CLI](https://github.com/vercel-labs/skills). Add configuration, persistent state, scripts or dependencies only for a demonstrated need.
- Keep installation examples in the [README](README.md) and reusable agent behaviour in the skill.
- Verify changing host and CLI behaviour against upstream documentation and actual installations.

## Verify behaviour

Use disposable projects, isolated profiles and synthetic data. Never modify real installations as a test. Exercise the revision under review in fresh sessions.

Define expected outcomes before each trial. Include a nearby case that should produce a different outcome.

### Required skills

- One personal installation satisfies two independent projects.
- An older project copy takes precedence over a newer personal one.
- A broken project copy or missing locked folder blocks work despite a healthy personal copy.
- A discoverable skill has a missing linked document. Try a nested link, a cycle, repeated links, fragments, an external URL and a path outside the package.
- An explicitly optional sibling link works whether the sibling is absent or present. Check that its files stay unopened unless independently required. A required outside link or an escaping symlink must stop work before the target is read.
- Conditional instructions are loaded but applied only when relevant.
- A required source is wrong or unknown. A minimum version is satisfied, unmet or unverifiable.
- Resolve a ChatGPT installation's source offline after a host rename. A separate copy without a source record must fail. Update only a linked file to v0.1.1. Require `>=0.1.1` and expect success. Repeat after an update with no release evidence and expect a stop.
- A requirement fails and the user explicitly asks for help repairing it.
- A project without requirements asks for an unrelated edit.

### Installation and updates

- Updating a personal installation leaves project copies untouched.
- A project update preserves unrelated skills and changes only a supporting document and the lockfile.
- Compare personal installs at the same tag in ChatGPT and the Skills CLI. Only the copy following releases should advance. Skip prereleases and unreleased changes. Preserve pins and ask if the choice is unknown.
- With no release branch, start at the latest stable commit without a CLI ref. Ask to follow releases. Expect the stable tag and its licence notice.
- Repeating an update changes nothing.
- Change a required licence notice outside the upstream skill directory. Verify the new notice ships with the update and a vendored copy still matches its lockfile.
- A personal upgrade proceeds despite local edits and preserves settings. Project edits, conflicting sources or an unrequested agent-specific copy block replacement.
- A failed update can be recovered without losing existing work.
- An audit leaves installations unchanged.

### Host compatibility

Exercise ChatGPT, Codex and GitHub Copilot in VS Code. Verify installation, discovery, selection, reference loading, behaviour and persistence separately.

Record the versions and environments tested. Distinguish live results from simulations and leave unsupported claims open.
