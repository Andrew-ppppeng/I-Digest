# I-Digest Skill

This directory contains the installable I-Digest Skill for Codex, Claude Code, OpenClaw, and compatible AI coding agents.

The public Skill never contains a real API key. Users can either set `RSSDIGEST_API_KEY` in their environment or copy a private, one-click Skill from the I-Digest dashboard with their key embedded.

## What It Does

- `/digest-fetch`: fetch the latest server-generated I-Digest briefing.
- `/digest-generate`: fetch recent source articles, let the local agent write a personalized digest, then sync it back to I-Digest.

## Install

With Codex, ask the agent to install:

```text
Use $skill-installer to install https://github.com/Andrew-ppppeng/I-Digest/tree/main/skills/i-digest
```

Manual install:

```bash
git clone https://github.com/Andrew-ppppeng/I-Digest.git
mkdir -p ~/.codex/skills
cp -R I-Digest/skills/i-digest ~/.codex/skills/i-digest
```

For Claude Code, copy the same folder to:

```bash
~/.claude/skills/i-digest
```

Restart your agent after installing.

## Configure

Create an API key in I-Digest, then set:

```bash
export RSSDIGEST_API_KEY="your-i-digest-api-key"
export RSSDIGEST_API_URL=https://i-digest.com
```

`RSSDIGEST_API_URL` is optional for production.

If you use the I-Digest dashboard's "Generate API Key & Copy Private Skill" button, the copied Skill includes your private key in the Skill body. Do not commit or share that private copy.

## Update

Pull the latest repository and replace your installed `i-digest` Skill folder with `skills/i-digest`.

