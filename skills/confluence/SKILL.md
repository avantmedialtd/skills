---
name: confluence
description: Manage Confluence pages from the command line. Use when working with Confluence pages, spaces, comments, labels, attachments, or searching wiki content — including downloading a page's attachments or embedded images, and publishing or updating a page from a markdown file or stdin.
---

# Confluence CLI

Command-line tool for managing Confluence pages via `af confluence`.

## Setup

Add the following environment variables to your project's `.env` file (preferred names first; legacy `JIRA_*` names are still accepted and fall back to these when unset):

- `ATLASSIAN_BASE_URL` — Your Atlassian instance URL (e.g., `https://company.atlassian.net`)
- `ATLASSIAN_EMAIL` — Your Atlassian account email
- `ATLASSIAN_API_TOKEN` — API token from https://id.atlassian.com/manage-profile/security/api-tokens

Uses the same Atlassian credentials as the Jira skill.

## Project Defaults

If the project instructions specify a default Confluence space key (e.g., `Confluence space: TEAM`), use it as the default for `--space`, `list`, and CQL queries. Explicit user input always overrides the default.

## Quick Reference

Run bare `af confluence` (no subcommand) for the full command and flag reference. Note `af confluence --help` is intercepted by af's router and prints only a short stub.

`--limit N` is a global option (default: 50). Every result-listing subcommand honours it — `list`, `search`, `tree`, `comments`, `labels`, `attachments`, and `spaces`.

### Read Operations

- `af confluence get <page-id>` — Get page content and metadata (embedded images show as `media:` references)
- `af confluence list <space-key> [--limit N]` — List pages in a space
- `af confluence search "<cql>" [--limit N]` — Search with CQL
- `af confluence tree <page-id> [--limit N]` — Show page and its children (`--limit` caps the children listed)
- `af confluence comments <page-id> [--limit N]` — List comments on a page
- `af confluence labels <page-id> [--limit N]` — List labels on a page
- `af confluence attachments <page-id> [--limit N]` — List attachments on a page, with each one's ID (`att<digits>`)
- `af confluence download <page-id> | <attachment-id>... [--name '<pattern>'] [--out <dir|->] [--force]` — Download attachments (see "Download attachments")
- `af confluence spaces [--limit N]` — List all spaces
- `af confluence space <space-key>` — Get space details

### Write Operations

- `af confluence create --space <key> --title "<text>" [--body "<text>" | --body-file <path|->] [--parent <page-id>] [--status draft|current]`
- `af confluence update <page-id> [--title "<text>"] [--body "<text>" | --body-file <path|->] [--status draft|current] [--message "<text>"]`
- `af confluence delete <page-id>`
- `af confluence comment <page-id> --body "<text>" | --body-file <path|->` — `--add` is an alias of `--body`
- `af confluence label <page-id> --add "<name>[,<name>...]"` — Comma-separated list adds several labels in one call
- `af confluence label <page-id> --remove "<name>"` — One label at a time (not comma-split)
- `af confluence attach <page-id> <file>` — Upload an attachment

Page bodies and comments are **markdown**, converted to Confluence's ADF. `--body-file` takes a path, or `-` to read stdin; `--body` together with `--body-file` is an error. Inside quotes the shell never turns `\n` into a newline, so send multi-line text through `--body-file`:

```bash
af confluence comment 12345 --body-file - <<'AF_BODY'
Reviewed.

- Section 2 needs the new diagram
- `deploy.sh` is renamed to `release.sh`
AF_BODY
```

`create`, `update`, `comment` and `download` reject unknown options and extra positional words, so a misspelt flag fails instead of being dropped. Every subcommand accepts `--name=value`.

## Output Formats

- Default: Markdown
- JSON: Add `--json` flag

## Common Workflows

### Publish a document from a file

```bash
af confluence create --space TEAM --title "Architecture Decision Record" \
  --body-file ./docs/adr-001.md
```

### Create a child page under an existing page

```bash
# Find the parent page ID first
af confluence search "title = 'Engineering Wiki' AND space = TEAM"

# Create child page
af confluence create --space TEAM --title "Onboarding Guide" \
  --body-file ./onboarding.md --parent 12345
```

### Update a page from a file with a version message

```bash
af confluence update 12345 --body-file ./updated-doc.md \
  --message "Revised after Q1 review"
```

### Create a draft page

```bash
af confluence create --space TEAM --title "RFC: New Auth System" \
  --body-file ./rfc.md --status draft
```

### Browse a page tree

```bash
# See a page and all its children
af confluence tree 12345
```

### Work with comments

```bash
# List comments
af confluence comments 12345

# Add a comment
af confluence comment 12345 --body "Reviewed — looks good to merge"
```

### Manage labels

```bash
# List labels
af confluence labels 12345

# Add a label
af confluence label 12345 --add "reviewed"

# Add several labels in one call (comma-separated)
af confluence label 12345 --add "reviewed,architecture,q1-roadmap"

# Remove a label (one at a time — --remove is not comma-split)
af confluence label 12345 --remove "draft"

# Bulk label: add to multiple pages
for id in 12345 12346 12347; do
  af confluence label "$id" --add "q1-roadmap"
done
```

### Attach files

```bash
# Attach a diagram
af confluence attach 12345 ./architecture.png

# Attach multiple files
for f in ./diagrams/*.png; do
  af confluence attach 12345 "$f"
done
```

### Download attachments

```bash
af confluence attachments 12345                  # what is there, with IDs
af confluence download 12345                     # every attachment of the page
af confluence download 12345 --name '*.png'      # * any run, ? one character, case ignored
af confluence download att98765 att98766         # by attachment ID
af confluence download 12345 --out ./diagrams    # into a directory of your choice
af confluence download att98765 --out - | less   # one attachment's bytes on stdout
```

- Pass one page ID **or** attachment IDs, never both. `download <page-id>` reads every attachment of the page, while `attachments` lists one page of results (`--limit`).
- Without `--out`, each run makes a new folder in the OS temp directory and prints the folder's and each file's absolute path — read the files from those paths. Nothing lands in the working tree.
- With `--out <dir>`, a file with the same name and size is skipped; anything else in the way stops the run before any download unless `--force`.
- `--json` prints `{ directory, files: [{ id, filename, path, size, mimeType, status }] }`. A failed file makes the exit code 1; the others still download.

### Embedded images

`get` and `comments` show an image embedded in the text as `![name](media:<uuid>)` on its own line, and an embedded file as `[name](media:<uuid>)`. Each is an attachment of the page.

- **To look at it:** `af confluence download <page-id> --name '<name>'`, then read the file.
- **When updating a page body:** start from the text `get` printed and keep each `media:` line to keep that embed exactly, with its size and layout. Move the line to move it; delete the line to remove it. Dropping one prints a warning on stderr, and the attachment itself stays on the page.

### Search examples

```bash
# Pages in a space
af confluence search "space = TEAM" --limit 20

# Pages by title
af confluence search "title = 'Meeting Notes'"

# Pages with a specific label
af confluence search "label = 'architecture'"

# Recently modified pages
af confluence search "space = TEAM AND lastModified > now('-7d')"

# Pages containing specific text
af confluence search "text ~ 'deployment process'"

# Pages by creator
af confluence search "creator = currentUser() AND space = TEAM"
```

## Tips

- **Discover first**: Run `af confluence spaces` to find space keys, `af confluence list <space>` to browse pages
- **Use `--body-file` for real content**: Inline `--body` is fine for short pages; use `--body-file` for anything substantial
- **Quote CQL queries**: Always wrap CQL in double quotes to handle spaces and operators
- **CQL syntax**: Uses `=` for exact match, `~` for contains, `AND`/`OR` for combining. See [Atlassian CQL docs](https://developer.atlassian.com/cloud/confluence/advanced-searching-using-cql/) for full syntax
- **Use `--json` for scripting**: Pipe output to `jq` for automation

## Error Handling

- Errors print to stderr
- With `--json`, API/client failures are wrapped as `{"error": "message"}`. Argument-validation failures (missing page ID, missing `--body`, an unknown option, etc.) ignore `--json` and print plain text — don't assume stderr is always parseable JSON
- Exit codes: `0` success, `1` error
