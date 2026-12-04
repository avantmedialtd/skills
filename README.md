# Avant Media Skills

Agent skills for [Avant Media Ltd](https://avantmedia.co.uk). Opinionated development standards and workflows used across our projects.

## Installation

### Claude Code / skills.sh CLI

```bash
# Install all skills
npx skills add avantmedialtd/skills

# Install a specific skill
npx skills add avantmedialtd/skills --skill typescript-react-standards

# Install globally (available across all projects)
npx skills add avantmedialtd/skills -g
```

### Claude Desktop

Upload the `.skill` file from the `dist/` directory:

**Settings → Capabilities → Skills → Upload skill**

Or paste the contents of any `SKILL.md` into your project knowledge.

### Claude Code (manual)

```bash
# Project-level
cp -r skills/typescript-react-standards .claude/skills/

# User-level (all projects)
cp -r skills/typescript-react-standards ~/.claude/skills/
```

## Available Skills

| Skill                                                            | Description                                                                                                                    |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [commit-work](skills/commit-work/)                               | Commit all changes with the OpenSpec proposal title and ID as a git trailer; auto-archives first                               |
| [complete-work](skills/complete-work/)                           | Archive an OpenSpec change, commit with trailers, transition the Jira issue to Done, push, and verify CI                       |
| [confluence](skills/confluence/)                                 | Manage Confluence pages, spaces, comments, labels, attachments, and wiki search from the command line                          |
| [e2e-testing](skills/e2e-testing/)                               | E2E and visual regression testing with Playwright — test commands, patterns, and debugging tips                                |
| [jira](skills/jira/)                                             | Manage Jira issues, service desk requests, attachments, custom fields, links, and versions from the command line               |
| [power-stack](skills/power-stack/)                               | Bun / Elysia / React / MUI monorepo blueprint — tech stack, conventions, and wiring patterns                                   |
| [start-work](skills/start-work/)                                 | Assign a Jira issue to yourself and convert it into an OpenSpec proposal; hands off to the OPSX workflow                       |
| [typescript-react-standards](skills/typescript-react-standards/) | Opinionated TypeScript and React conventions, project structure, and testing approach                                          |
| [autopilot](skills/autopilot/)                                   | Autonomously pick up a Jira issue and complete it end-to-end — plan, implement, test, verify, archive, commit, push, verify CI |
| [bitbucket](skills/bitbucket/)                                   | Manage Bitbucket Cloud pull requests, comments, tasks, and pipelines from the command line                                     |
| [jenkins](skills/jenkins/)                                       | Read-only Jenkins build visibility — jobs, builds, console logs, pipeline stages, and the queue                                |
| [sonar](skills/sonar/)                                           | Inspect SonarQube quality gates, issues, and measures for a Bitbucket PR or main branch                                        |

## Environment setup

The `af` CLI skills — [jira](skills/jira/), [confluence](skills/confluence/), [bitbucket](skills/bitbucket/), [sonar](skills/sonar/), and [jenkins](skills/jenkins/) — authenticate with credentials supplied as environment variables. The workflow skills shell out to `af` too and need the same credentials: [start-work](skills/start-work/), [complete-work](skills/complete-work/), and [autopilot](skills/autopilot/) all run `af jira`, and complete-work and autopilot additionally run `af jenkins` to verify CI. (Only [commit-work](skills/commit-work/) needs no credentials — its single `af` call is `af changes`, which reads none.) Each skill's **Setup** section documents these in a project `.env` file, which is the method the skills describe. The commands below show how to set the same variables as shell or OS-level environment variables on each platform.

| Variable              | Required | Skills                                                 | Notes                                                                                                 |
| --------------------- | -------- | ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `ATLASSIAN_BASE_URL`  | Yes      | jira, confluence, start-work, complete-work, autopilot | Atlassian instance URL, e.g. `https://company.atlassian.net`. Legacy alias `JIRA_BASE_URL`.           |
| `ATLASSIAN_EMAIL`     | Yes      | jira, confluence, start-work, complete-work, autopilot | Atlassian account email. Legacy alias `JIRA_EMAIL`. Also the first fallback for `BITBUCKET_USERNAME`. |
| `ATLASSIAN_API_TOKEN` | Yes      | jira, confluence, start-work, complete-work, autopilot | Atlassian API token. Legacy alias `JIRA_API_TOKEN`.                                                   |
| `JENKINS_BASE_URL`    | Yes      | jenkins, complete-work, autopilot                      | Jenkins instance URL, e.g. `https://jenkins.example.com`. No alias, no fallback.                      |
| `JENKINS_USER`        | Yes      | jenkins, complete-work, autopilot                      | Jenkins username. No alias, no fallback.                                                              |
| `JENKINS_API_TOKEN`   | Yes      | jenkins, complete-work, autopilot                      | Jenkins API token. No alias, no fallback.                                                             |
| `BITBUCKET_USERNAME`  | Optional | bitbucket, sonar                                       | Bitbucket username or workspace token label. Falls back to `ATLASSIAN_EMAIL`, then `JIRA_EMAIL`.      |
| `BITBUCKET_API_TOKEN` | Yes (bitbucket) | bitbucket, sonar                                | Bitbucket Cloud workspace API token or app password. Legacy alias `BITBUCKET_APP_PASSWORD`. Optional for sonar — only needed to auto-detect the PR id for `af sonar pr` with no id; pass `af sonar pr <id>` explicitly and no Bitbucket credentials are required. |
| `SONAR_TOKEN`         | Yes      | sonar                                                  | SonarQube user bearer token. No fallback — secrets are never read from `sonar-project.properties`.    |
| `SONAR_BASE_URL`      | Optional | sonar                                                  | Self-hosted SonarQube URL. Falls back to `sonar.host.url` in `sonar-project.properties`.              |

**One Atlassian trio serves both Jira and Confluence:** Confluence has no variables of its own — `af` resolves Jira and Confluence credentials through the same code path, preferring `ATLASSIAN_BASE_URL` / `ATLASSIAN_EMAIL` / `ATLASSIAN_API_TOKEN` and falling back to `JIRA_BASE_URL` / `JIRA_EMAIL` / `JIRA_API_TOKEN` when the `ATLASSIAN_*` name is unset. The `JIRA_*` trio is a **legacy alias**, not a second credential set: set the `ATLASSIAN_*` trio and both skills are satisfied. When both are set, `ATLASSIAN_*` wins.

**Bitbucket / Sonar / Jenkins are separate:** Bitbucket Cloud auth is **not** interchangeable with Jira/Confluence — a Jira-scoped Atlassian token returns `401`. SonarQube and Jenkins use their own tokens as well. The `JENKINS_*` trio has no aliases and no fallbacks — all three must be set, or `af jenkins` fails with `<NAME> is not set`, taking the CI-verification phase of complete-work and autopilot down with it.

**Generating tokens:** Atlassian API token → <https://id.atlassian.com/manage-profile/security/api-tokens>; Bitbucket workspace API token → `https://bitbucket.org/<workspace>/workspace/settings/api-tokens` (legacy app password → <https://bitbucket.org/account/settings/app-passwords/>); SonarQube user token → `<sonar>/account/security`; Jenkins API token → your Jenkins user page → **Configure** → **API Token** → **Add new Token**.

### macOS / Linux

Session-only (current shell) — available until the shell closes:

```sh
export ATLASSIAN_API_TOKEN=your-token-here
```

Quote values that contain spaces or special characters (`$`, `*`, `"`):

```sh
export ATLASSIAN_API_TOKEN="your token with spaces"
```

Persistent — append the `export` line to your shell's startup file. macOS defaults to **zsh** (`~/.zshrc`); most Linux shells use **bash** (`~/.bashrc`):

```sh
echo 'export ATLASSIAN_API_TOKEN=your-token-here' >> ~/.zshrc   # bash: ~/.bashrc
source ~/.zshrc
```

> Check your shell with `echo $SHELL`; verify a value with `echo $ATLASSIAN_API_TOKEN`.

### Windows

PowerShell — current session only (lost when the window closes):

```powershell
$env:ATLASSIAN_API_TOKEN = "your-token-here"
```

PowerShell — persistent (user scope; applies to **future** sessions, not the current one):

```powershell
[System.Environment]::SetEnvironmentVariable("ATLASSIAN_API_TOKEN", "your-token-here", "User")
```

Command Prompt — current session (`set`) or persistent/future sessions (`setx`):

```cmd
set ATLASSIAN_API_TOKEN=your-token-here
setx ATLASSIAN_API_TOKEN "your-token-here"
```

> Persistent changes (`setx` / `SetEnvironmentVariable`) only affect **new** terminals — reopen your shell to pick them up. (`setx` also silently truncates values longer than 1024 characters, though API tokens are well under that limit.) Prefer a GUI? **Start → "Edit environment variables for your account" → New…** under **User variables**.

Each skill's own **Setup** section lists exactly which of these variables it needs.

### Per-project `af.json`

Credentials live in the environment; **per-project settings** live in an optional `af.json` at the repo root. `af` reads it from the working directory — no file, no problem, everything falls back to defaults.

```json
{
    "bitbucket": { "workspace": "myws", "repo": "myrepo" },
    "jira": {
        "customFields": {
            "storyPoints": { "id": "customfield_10016" },
            "sprint": { "id": "customfield_10020", "type": "sprint" }
        }
    },
    "stopHook": {
        "ignoredPaths": ["openspec/", "docs/"],
        "command": "npm run test:e2e"
    }
}
```

- **`jira.customFields`** — maps a friendly alias to a Jira custom field `id` (plus an optional `type`), so you can say `storyPoints` instead of `customfield_10016`. The [jira](skills/jira/) skill relies on these aliases; see its SKILL.md for the supported field types.
- **`bitbucket`** — default `workspace` / `repo` for the [bitbucket](skills/bitbucket/) skill. Resolution order: `--workspace` / `--repo` flags, then `af.json`, then the git `origin` remote when it points at `bitbucket.org`, `ssh.bitbucket.org`, or `altssh.bitbucket.org`. (Sonar deliberately has no `af.json` block.)
- **`stopHook`** — configures `af stop-hook`, the Claude Code Stop hook that inspects the git diff and skips the slow E2E run when only ignored paths changed. Defaults to `ignoredPaths: ["openspec/"]` and `command: "af e2e"`; an `ignoredPaths` you supply **replaces** the default list rather than extending it.

## Skill Format

Each skill follows the [Agent Skills specification](https://agentskills.io/):

```
skill-name/
├── SKILL.md           # Required — frontmatter + instructions
├── references/        # Optional — loaded on demand
└── scripts/           # Optional — executable helpers
```

Skills work with Claude Code, Cursor, Codex, and [35+ other agents](https://github.com/vercel-labs/skills#supported-agents).

## Building .skill packages for Claude Desktop

```bash
# Requires the skill-creator scripts (or manual zip)
python3 scripts/package_skill.py skills/typescript-react-standards dist/
```

## Contributing

Skills reflect Avant Media's conventions and are not intended as universal best practices. If you're on the team, open a PR — the SKILL.md is the source of truth.

## Licence

MIT
