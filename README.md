# Avant Media Skills

Private agent skills for [Avant Media Ltd](https://avantmedia.co.uk). Opinionated development standards and workflows used across our projects.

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
| [jira](skills/jira/)                                             | Manage Jira issues, custom fields, links, and versions from the command line                                                   |
| [power-stack](skills/power-stack/)                               | Bun / Elysia / React / MUI monorepo blueprint — tech stack, conventions, and wiring patterns                                   |
| [start-work](skills/start-work/)                                 | Assign a Jira issue to yourself and convert it into an OpenSpec proposal; hands off to the OPSX workflow                       |
| [typescript-react-standards](skills/typescript-react-standards/) | Opinionated TypeScript and React conventions, project structure, and testing approach                                          |
| [autopilot](skills/autopilot/)                                   | Autonomously pick up a Jira issue and complete it end-to-end — plan, implement, test, verify, archive, commit, push, verify CI |
| [bitbucket](skills/bitbucket/)                                   | Manage Bitbucket Cloud pull requests, comments, tasks, and pipelines from the command line                                     |
| [sonar](skills/sonar/)                                           | Inspect SonarQube quality gates, issues, and measures for a Bitbucket PR or main branch                                        |

## Environment setup

The four `af` CLI skills — [jira](skills/jira/), [confluence](skills/confluence/), [bitbucket](skills/bitbucket/), and [sonar](skills/sonar/) — authenticate with credentials supplied as environment variables. Each skill's **Setup** section documents these in a project `.env` file, which is the method the skills describe. The commands below show how to set the same variables as shell or OS-level environment variables on each platform.

| Variable               | Required | Skills            | Notes                                                                                                                  |
| ---------------------- | -------- | ----------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `ATLASSIAN_BASE_URL`   | Yes      | jira              | Atlassian instance URL, e.g. `https://company.atlassian.net`. Legacy alias `JIRA_BASE_URL` (the name Confluence uses). |
| `ATLASSIAN_EMAIL`      | Yes      | jira              | Atlassian account email. Legacy alias `JIRA_EMAIL`. Also the first fallback for `BITBUCKET_USERNAME`.                  |
| `ATLASSIAN_API_TOKEN`  | Yes      | jira              | Atlassian API token. Legacy alias `JIRA_API_TOKEN`.                                                                    |
| `JIRA_BASE_URL`        | Yes      | confluence        | Atlassian instance URL — the base-URL variable Confluence documents. Also the legacy fallback for `ATLASSIAN_BASE_URL`. |
| `JIRA_EMAIL`           | Yes      | confluence        | Atlassian account email — the email variable Confluence documents. Legacy fallback for `ATLASSIAN_EMAIL`; also the second fallback for `BITBUCKET_USERNAME`. |
| `JIRA_API_TOKEN`       | Yes      | confluence        | Atlassian API token — the token variable Confluence documents (same Atlassian credentials as Jira). Legacy fallback for `ATLASSIAN_API_TOKEN`. |
| `BITBUCKET_USERNAME`   | Optional | bitbucket, sonar  | Bitbucket username or workspace token label. Falls back to `ATLASSIAN_EMAIL`, then `JIRA_EMAIL`.                       |
| `BITBUCKET_API_TOKEN`  | Yes      | bitbucket, sonar  | Bitbucket Cloud workspace API token or app password. Legacy alias `BITBUCKET_APP_PASSWORD`.                            |
| `SONAR_TOKEN`          | Yes      | sonar             | SonarQube user bearer token.                                                                                           |
| `SONAR_BASE_URL`       | Optional | sonar             | Self-hosted SonarQube URL. Falls back to `sonar.host.url` in `sonar-project.properties`.                               |

**Atlassian naming:** Confluence is documented with the `JIRA_*` names, while Jira prefers the `ATLASSIAN_*` names and falls back to `JIRA_*` when those are unset — so setting the `JIRA_*` trio satisfies both skills.

**Bitbucket / Sonar are separate:** Bitbucket Cloud auth is **not** interchangeable with Jira/Confluence — a Jira-scoped Atlassian token returns `401`. SonarQube uses its own token as well.

**Generating tokens:** Atlassian API token → <https://id.atlassian.com/manage-profile/security/api-tokens>; Bitbucket workspace API token → `https://bitbucket.org/<workspace>/workspace/settings/api-tokens` (legacy app password → <https://bitbucket.org/account/settings/app-passwords/>); SonarQube user token → `<sonar>/account/security`.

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

This is a private repository. Skills reflect Avant Media's conventions and are not intended as universal best practices. If you're on the team, open a PR — the SKILL.md is the source of truth.

## Licence

MIT
