# Developer onboarding - webscrapeagent-crawler

Welcome. This repository is governed: GitHub blocks any change that skips a rule,
and the rules apply equally to code you write and code Claude Code writes for you.
Complete the one-time setup below **before your first commit** (about 30 minutes).

## 1. One-time machine setup (Windows PowerShell)

Run each line on its own. Close and reopen PowerShell after installing tools.

| # | Do this | Why |
|---|---|---|
| 1 | `winget install --id Git.Git -e` | Git |
| 2 | `winget install --id GitHub.cli -e` | GitHub CLI |
| 3 | `winget install --id OpenJS.NodeJS.LTS -e` | Needed by OpenSpec (Node 20.19+) |
| 4 | `winget install --id Python.Python.3.12 -e` | Project runtime |
| 5 | `winget install --id Gitleaks.Gitleaks -e` | Blocks secrets at commit time |
| 6 | Install Claude Code (see docs.claude.com) and sign in with your **Adactin** account | Approved AI coding tool; never use a personal account |
| 7 | `npm install -g @fission-ai/openspec@latest` | Spec-driven workflow |
| 8 | `openspec config set telemetry.enabled false` | No usage data leaves your machine |
| 9 | `gh auth login` (GitHub.com, HTTPS, browser) | Authenticate |
| 10 | Turn on two-factor authentication on your GitHub account | Required by the organisation |

Mac: use `brew install git gh node python@3.12 gitleaks`, then steps 6-10.

## 2. Commit signing (required - unsigned commits cannot reach dev or main)

```
ssh-keygen -t ed25519 -C "<your-adactin-email>" -f "$HOME\.ssh\id_ed25519_signing"
ssh-add "$HOME\.ssh\id_ed25519_signing"
gh auth refresh -h github.com -s admin:ssh_signing_key
gh ssh-key add "$HOME\.ssh\id_ed25519_signing.pub" --type signing --title "Signing key - <machine>"
git config --global gpg.format ssh
git config --global user.signingkey "$HOME\.ssh\id_ed25519_signing.pub"
git config --global gpg.ssh.program "C:/Windows/System32/OpenSSH/ssh-keygen.exe"
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

Use a passphrase. On Windows the `ssh-agent` service must be running
(`Get-Service ssh-agent` - ask the platform admin if it is disabled).

## 3. Clone and enable the hooks

```
gh repo clone Adactin-Group/webscrapeagent-crawler
cd webscrapeagent-crawler
git config user.email "<your-adactin-email>"
git config core.hooksPath .githooks
git switch dev
```

## 4. Read before you start (15 minutes)

- `CLAUDE.md` - how AI assistants (and you) must work here
- `openspec/config.yaml` - what every proposal, design and task must contain
- `docs/security/threat-model.md` - the crawler's key risks (SSRF, poisoned content, secrets)

## 5. How every change is made

1. `git switch dev`, `git pull`, then `git switch -c feat/<short-name>`
2. In Claude Code: `/opsx:propose <what you are building>`
3. **Review** `proposal.md`, `design.md`, `tasks.md` yourself; correct anything the AI invented
4. `/opsx:apply` to implement; run `ruff check .`, `pytest -q`, `openspec validate --all --strict`
5. Commit (`AI-Assisted: claude-code` trailer if AI wrote it) and push your branch
6. Open a pull request **into `dev`** in the browser and fill in the template **honestly** -
   ticking "I have read and understood every line" is your personal sign-off
7. Fix any failing check; get the required review; squash and merge; `/opsx:archive`

## 6. Rules that will block you (by design)

| You try to... | What happens |
|---|---|
| Push to `dev` or `main` | Rejected - always use a branch and pull request |
| Commit a key, token or password | gitleaks blocks the commit; GitHub push protection blocks the push |
| Open a PR without the checklist / AI declaration | `PR checklist and AI declaration` fails |
| Change `fetch/`, `store/`, config, Dockerfile, infra or workflows without updating the threat model | `Threat model updated for sensitive changes` fails |
| Add a vulnerable dependency | `Dependency review` / `Python dependency audit` fail |
| Merge code with a high-severity CodeQL finding | Blocked |
| Merge security-sensitive code without a security reviewer | Blocked |

Never use `--no-verify`, never disable a check, never paste real personal or client data
or secrets into Claude Code. If a rule blocks legitimate work, raise it with the
engineering lead - do not work around it.

## 7. Migrating the existing crawler code

The first version was generated with Claude Code outside this repo. It is brought in
**one module per OpenSpec change**, in this order: skeleton, config, fetch, transform,
embed, store, Dockerfile, infra, trigger. Use the old code as reference only: copy just
what the approved change covers, remove hard-coded URLs, keys and debug output, and add
tests. Your first task is **piece 1: project skeleton** (`pyproject.toml`, `src/crawler/`,
`tests/`, ruff and pytest configuration).

## 8. Help

- Engineering lead: <ENGINEERING_LEAD>
- Security reviewer: <SECURITY_REVIEWER>
- Platform admin (access, rules, CI): <PLATFORM_ADMIN>
