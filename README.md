# Connecteam interview prep

This repo checks that your laptop has everything needed for the Connecteam interview.

Clone it. In Cursor, open the **repo root** (`interview-warmup`), then in Agent chat type **`/setup-prep`**. The skill does the rest: asks for your GitHub username, checks GitHub greets that user over SSH, has you turn on GitHub two-factor authentication, installs Python/Node deps, starts the app.

When it passes, it prints a one-line `prep ok | …` summary. **Keep that line.** Your interviewer will ask you to paste it at the start of the interview.

For this install, use a **personal free** Cursor account. On interview day we give you a paid Cursor account.

**Turn on GitHub two-factor authentication before the interview.** Use the same GitHub account you will use on interview day. Open https://github.com/settings/security and enable an authenticator app or a passkey. SMS is not enough. The private interview repository will not let you accept the invite until this is on. Do it during prep, not during the interview.

You can skip Cursor and follow [Manual setup](#manual-setup) instead.

You do not need to read further. The rest of this README is optional if you want the details yourself.

---

## Optional details

This is not the interview. Interview day uses a different private repo.

You need Git, Python 3.11+, and Node 24+. Newer Python/Node is fine.

**macOS**

```bash
brew install git python node
```

**Windows:** Git from https://git-scm.com/download/win, Python 3.11+ from https://www.python.org/downloads/ (tick **Add python.exe to PATH**), Node 24+ from https://nodejs.org/. In PowerShell, `py --version` is enough if `python` is not on PATH.

**Linux**

```bash
sudo apt update
sudo apt install -y git python3 python3-venv python3-pip
```

Install Node 24+ from https://nodejs.org/ or your distro.

```bash
git clone https://github.com/Connecteam-Interviews/interview-warmup.git
cd interview-warmup
```

If the skill is happy, http://localhost:5173, http://localhost:8000/health, and http://localhost:8000/docs all respond.

GitHub should work with **git over SSH** (not GitHub CLI, and not HTTPS only). From the repo root:

```bash
ssh -T git@github.com
```

It should print `Hi <your username>!`. If it says `Permission denied (publickey)`, add an SSH key to your GitHub account: https://github.com/settings/keys. Cloning this public repo over HTTPS works without any login, so it does not prove your setup.

On that same account, two-factor authentication must be on before interview day: https://github.com/settings/security (authenticator app or passkey, not SMS).

## Manual setup

Check that `python3` is really 3.11 or newer. On macOS it is often the built-in 3.9 even after you installed a newer one. If so, use the newer one by its full path (for example `/opt/homebrew/bin/python3`) in the first command below.

```bash
python3 --version
cd backend
python3 -m venv .venv
source .venv/bin/activate   # Windows: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Second terminal:

```bash
cd frontend
npm install
npm run dev
```

When both are up, build your summary line for the interviewer from these commands:

```bash
ssh -T git@github.com
backend/.venv/bin/python --version   # Windows: backend\.venv\Scripts\python.exe --version
node --version
```

```text
prep ok | github=<login from ssh -T> | 2fa=on | python=<version> | node=<version>
```
