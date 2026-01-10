# 🚀 AI-Assisted Developer Setup (Beginner Friendly)

**Goal:**
By the end of this guide, you will be able to tell your AI assistant **clone this repository from the command line**.

If you can do that, your setup is working ✅

This guide is designed for **non-technical users** and assumes you will use **AI** to help you along the way.  If you get stuck anywhere, tell chatGPT that you are following these directions and where you are stuck.

---

## TL;DR Checklist

- OpenAI + GitHub accounts created
- (Windows) Install WSL Ubuntu; verify with `wsl -l -v`; reopen VS Code in WSL
- Install VS Code; add Codex + Remote – WSL extensions; set Codex to Agent (Full Access)
- Check Git: `git --version` (install if missing)
- Clone via HTTPS: `git clone https://github.com/fishdan/AInit.git && cd AInit`
- Set up SSH keys; test: `ssh -T git@github.com`
- Final test: branch `<username>_YYYYMMDD`, append `<username> YYYYMMDD` to `lastinstall.md`, commit, push, merge

---

## What You’ll End Up With

* An **OpenAI account**
* A **GitHub account**
* **Visual Studio Code** installed
* **Codex** connected inside VS Code
* A **Linux command line** (Mac/Linux/Windows all behave the same)
* **SSH access to GitHub**
* The ability to **clone repositories from the terminal**

---

## Supported Systems

* ✅ macOS
* ✅ Linux
* ✅ Windows (via **WSL**, required)

> ⚠️ **Windows users:**
> You will use **WSL (Windows Subsystem for Linux)**.
> This gives you the same powerful command line developers use on Macs and servers and avoids Windows-specific issues later.

---

## Step 0 — Create Your Accounts (Required)

These steps must be done in a web browser.

### 0.1 Create an OpenAI Account if you don't have one.

1. Go to: [https://chat.openai.com](https://chat.openai.com)
2. Sign up and log in successfully

### 0.2 Create a GitHub Account if you don't have one

1. Go to: [https://github.com/join](https://github.com/join)
2. Create a free account
3. Log in successfully

✅ **Checkpoint:**
You can log into both OpenAI and GitHub in your browser.

---

## Step 1 — Windows Users: Install WSL (Skip if on Mac/Linux)

> You only need to do this once.

1. Open **PowerShell as Administrator**
2. Paste and run:

   ```powershell
   wsl --install
   ```
3. Restart your computer when prompted
4. Open **Ubuntu** from the Start Menu
5. Create a username and password when asked

✅ **Checkpoint:**
You see a terminal that looks like:

```
username@computer:~$
```

⚠️ **Important:**
From now on, **run all commands inside the Ubuntu / WSL terminal**, not PowerShell.

Quick check WSL is ready:

* In PowerShell: `wsl -l -v` (Ubuntu should show as running)
* Inside Ubuntu: `uname -a` (should show a Linux kernel)

---

## Step 2 — Install Visual Studio Code

1. Go to: [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. Download and install **Visual Studio Code** (Windows users install it on Windows)
3. Open VS Code

✅ **Checkpoint:**
You see a window titled *Visual Studio Code*.

---

## Step 3 — Open a Terminal in VS Code

We want VS Code and the terminal connected. If you’re on Windows, you’ll be prompted to work in WSL—say yes when asked to “Reopen in WSL.”

1. Open VS Code
2. Open the Terminal:

   * Menu → **Terminal → New Terminal**
3. Make sure the terminal is:

   * macOS/Linux: default is fine
   * Windows: **WSL / Ubuntu** (install the “Remote – WSL” extension if prompted)

✅ **Checkpoint:**
You can type commands and press Enter.

---

## Step 4 — Install Codex in VS Code

1. In VS Code, click the **Extensions** icon (left sidebar)
2. Search for **OpenAI Codex**
3. Click **Install**
4. Sign in with your **OpenAI account**

✅ **Checkpoint:**
You can chat with Codex inside VS Code.

---

## Step 5 — Put Codex into Full Agent Mode (Important)

Under the chat window for codex, you'll see a dropdown (usually 2nd from left) that has an option in it that says Agent (Full Access).  Select that.  You may get a warning message.  Confirm this is what we want.

Copy and paste this **exactly** into the Codex:

```
You are my coding agent.
You can run terminal commands, create files, and explain what you're doing.
Ask me before doing anything destructive.
Guide me step by step.

The first thing I want to do is set up passwordless sudo to enable you to be more effective.  Help me get that set up.

When that's done test that you can use passwordless 
```

Codex should acknowledge and begin helping interactively.

---

## Step 6 — Install Git (If Needed)

Ask codex "Is git installed?  If not tell me the commands I need to enter in the command line to install it.  Because it will involve sudo powers I have to do it myself."

---

## Step 7 — FIRST SUCCESS: Clone This Repo (Easy Mode)

This uses HTTPS and works without SSH.

```bash
git clone https://github.com/fishdan/AInit.git
cd AInit
```

✅ **SUCCESS if:**

* A new folder appears
* You are inside the repo directory

🎉 **You’ve already won.**
Everything after this is an upgrade.

---

## Step 8 — Set Up SSH for GitHub (Recommended)

SSH lets you use GitHub without passwords and is required for many tools.

Tell Codex:

```
Set up SSH so I can use GitHub from the command line.
```

Codex should:

* Generate SSH keys
* Explain what they are
* Show you your **public key**
* Open GitHub’s SSH settings page
* Tell you **exactly where to paste the key**

### Test SSH

Run:

```bash
ssh -T git@github.com
```

✅ **SUCCESS if you see something like:**

```
Hi USERNAME! You've successfully authenticated.
```

---

## Step 9 — FINAL TEST: Push a Change from a Branch (Pro Mode)

Tell Codex to do the following (or have it give you the exact commands):

1. Confirm your Git username (set one if missing): `git config user.name`
2. Create a branch named `<your-git-username>_YYYYMMDD` (e.g., `alice_20240624`)
3. Append a line to `lastinstall.md` with: `<your-git-username> YYYYMMDD`  
   Example: `echo \"$(git config user.name) $(date +%Y%m%d)\" >> lastinstall.md`
4. Commit the change
5. Push the branch to GitHub
6. Open a PR and merge it (or merge from the CLI if you prefer)

✅ **FINAL SUCCESS:**
Your branch is merged and `lastinstall.md` shows your username and today’s date.

At this point:

* Your environment is working
* Your AI assistant is active
* You are ready to build real things

---

## If Something Goes Wrong

Do **not** panic.

1. Copy the error message
2. Paste it into Codex
3. Say:

   ```
   Explain this error and help me fix it.
   ```

That’s the workflow.

---

## What’s Next

This repository will grow to include:

* AI agents
* Reusable prompts
* Skills and workflows
* Automation helpers

You now have the foundation to use AI to **do more, not just learn more**.

Welcome 🚀
