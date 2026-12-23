---
name: setup-prep
description: >-
  Prepares the interview laptop: collects the candidate GitHub username,
  verifies git can talk to GitHub as that user, requires GitHub two-factor
  authentication on that account, then installs Python 3.11+ /
  Node 24+ deps and starts FastAPI + Vite. Use when the user says setup prep,
  /setup-prep, prepare for the interview, or install the environment from the
  README.
---

# Setup prep

Set up this repo exactly as the root `README.md` describes. Do not invent extra install steps. This is a warmup, not the interview — do not implement product features.

Do **not** install or use GitHub CLI (`gh`). Use `git` only.

## Checklist

```
- [ ] Collect GitHub username
- [ ] Prove git can talk to GitHub as that user
- [ ] GitHub two-factor authentication is on for that account
- [ ] Verify runtime prerequisites
- [ ] Install backend
- [ ] Install frontend
- [ ] Start both servers
- [ ] Confirm URLs
```

## 1. GitHub username

If missing, **stop and ask in chat**. Wait for the candidate to type it. Do not guess from `git config`, Cursor account, or the machine hostname. Do not ask for email.

Ask for the **GitHub username** they will use on interview day (the account that can accept a private-repo invite). A profile URL is fine (`https://github.com/alice` → `alice`).

Write it to `PREP.md` at the repo root (already gitignored):

```markdown
github: <username>
checked_at: <ISO-8601>
```

Do not commit this file.

## 2. Prove git can talk to GitHub as that user

Do not trust `git config user.name` or `user.email`. Do not run `gh`. Always run these as real shell calls from the **repo root**.

```bash
ssh -T git@github.com
```

That command is GitHub’s git/SSH check, not GitHub CLI. It exits non-zero even on success; read the output. The greeting is `Hi <login>!`. Compare **case-insensitively** to the typed username.

This greeting is the only pass. `git fetch` over HTTPS succeeds on this public repo without any login, so it proves nothing, and HTTPS credentials alone do not pass prep. The interview-day skill identifies the candidate by this same greeting.

- If there is no greeting (`Permission denied (publickey)`, timeout, host-key prompt), help them create an SSH key and add it to the GitHub account they typed (https://github.com/settings/keys), then retry `ssh -T git@github.com`. Do not switch `origin` to HTTPS as a workaround.
- If the greeting is a **different** login, **stop**. They must add an SSH key for the account they typed. Then confirm `ssh -T git@github.com` matches before installing anything.

Append to `PREP.md`:

```markdown
github_ssh: <login from the greeting>
```

## 3. GitHub two-factor authentication

The interview GitHub org will not let them accept the private-repo invite until two-factor authentication is enabled on this account. Setting it up during the interview wastes the session. Do this during prep.

**Stop** and send them to https://github.com/settings/security on the same account `ssh -T` greeted. They must enable an authenticator app or a passkey. SMS is not enough.

- If it is already on, they confirm and you continue.
- If it is off, wait until they confirm the security page shows two-factor authentication is enabled. Do not install anything until they do.
- Do not ask for codes, recovery codes, passwords, or screenshots of secrets.

Append to `PREP.md` (do not commit it):

```markdown
github_2fa: enabled
```

If they cannot turn it on now, **stop**. Prep is not complete.

## 4. Prerequisites

Minimums (newer is allowed and preferred if already installed):

- Python **3.11 or newer** (3.12, 3.13, … are fine)
- Node.js **24 or newer** (25+ is fine; do not require LTS)
- Git

Do **not** install a second toolchain to match a pin.

### Python

`python3` on PATH is often an old interpreter (macOS ships 3.9 at `/usr/bin/python3`) while a newer one is installed elsewhere. List every candidate before deciding.

macOS/Linux:

```bash
for p in python3 python3.14 python3.13 python3.12 python3.11 python \
         /opt/homebrew/bin/python3 /usr/local/bin/python3 "$HOME/.pyenv/shims/python3"; do
  c=$(command -v "$p" 2>/dev/null) || continue
  echo "$c $("$c" -c 'import sys; print("%d.%d.%d" % sys.version_info[:3])' 2>/dev/null)"
done
```

Windows PowerShell:

```powershell
py -0p
```

Pick the first entry that is 3.11 or newer and call its full path `PYTHON`. Use that exact path for the venv below, not bare `python3`. If none qualifies, **stop** and tell them how to install a current Python using the README section for their OS. Do not install system packages unless they explicitly ask.

### Node and Git

```bash
node --version
npm --version
git --version
```

If either is **missing or older than the minimum**, **stop** and point them to the README section for their OS.

Append to `PREP.md`:

```markdown
python: <PYTHON full path> <version>
node: <version>
```

## 5. Backend

macOS/Linux — use the `PYTHON` path chosen above:

```bash
cd backend
"$PYTHON" -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
```

Windows PowerShell — use the `PYTHON` path chosen above:

```powershell
cd backend
& "$PYTHON" -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

If `.venv` already exists, check `.venv/bin/python --version` (Windows: `.\.venv\Scripts\python.exe --version`). Reuse it and only reinstall requirements if it is 3.11 or newer; otherwise delete `.venv` and recreate it with `PYTHON`.

## 6. Frontend

```bash
cd frontend
npm install
```

## 7. Start servers

If ports 8000 or 5173 are already serving this app, reuse them.

Otherwise start both from the repository root in **background** terminals:

Backend (working directory `backend/`):

```bash
backend/.venv/bin/python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Windows: `backend\.venv\Scripts\python.exe -m uvicorn main:app --reload --host 0.0.0.0 --port 8000`

Frontend (working directory `frontend/`):

```bash
npm run dev
```

Confirm with curl/fetch:

- Frontend: http://localhost:5173
- API: http://localhost:8000/health
- Docs: http://localhost:8000/docs

If a server failed, show the terminal error and fix install issues before declaring ready.

## 8. Done

Append to `PREP.md`:

```markdown
servers: ok
```

Tell the candidate:

- Prep is complete
- GitHub via git is `<login>`
- GitHub two-factor authentication is on for that account
- The three URLs
- They can close the app until interview day; the interview uses a **different private repo**

Then print this summary line, filled in from `PREP.md`, in its own code block. It is the pass signal for this prep run. Do not tell them to keep it for the interviewer. The interviewer will not ask them to paste it:

```text
prep ok | github=<login> | 2fa=on | python=<PYTHON full path> <version> | node=<version>
```

Print it only when every step above passed. If any step stopped, do not print it.
