# /blueprint: an architect and product manager for your next project

A skill for Claude Code that plans your software project **before** you build it.
It writes a `blueprint/ARCHITECTURE.md` file you can hand to any coding agent, so the
agent knows exactly what to build, where it goes, and what to leave alone.

## What it does

- **Plans version 1.** It asks about your idea, then makes the technical calls: tech stack,
  database tables, API, folder structure and build order.
- **Tells you what to build now, later, or never.** Every feature gets a verdict
  (Build / Defer / Cut) with a reason, like a product manager would give.
- **Learns from apps you know.** Say "like Instagram but for recipes" and it borrows
  proven patterns while skipping what a first version doesn't need.
- **Grows with your project.** It plans v2 on top of v1 (and v3 on top of v2), checks
  what you actually built, and keeps a history of every version.
- **Plans for each role.** It turns the full plan into a focused frontend, backend or
  mobile blueprint that stays in sync with the main one.
- **Works the way you want:**
  - **Autopilot:** "just go", and it makes every decision and lists its assumptions.
  - **Guided** (default): a few questions, then a full draft.
  - **Co-create:** you build the plan together, one section at a time, approving each
    part. You can stop and pick up later; the file remembers where you left off.

## Install

**Option 1: one command** (needs [Node.js](https://nodejs.org))

    npx skills add itzjustdom/blueprint-skill -g

**Option 2: by hand**

1. Click **Code → Download ZIP** on this page and unzip it.
2. Copy the `blueprint` folder into your Claude skills folder:
   - **Mac:** `~/.claude/skills/`
     In Finder, press ⌘ Shift G and paste `~/.claude/skills`.
   - **Windows:** `%USERPROFILE%\.claude\skills\`
     In File Explorer, click the address bar, paste `%USERPROFILE%\.claude\skills` and press Enter.
   - **Linux:** `~/.claude/skills/`
   If the `skills` folder doesn't exist yet, create it.
3. Restart Claude Code.

You should end up with `.../.claude/skills/blueprint/SKILL.md`.

On Windows, %USERPROFILE% is the user's home folder, usually C:\Users\TheirName. Pasting it into the address bar works even though .claude is a hidden folder.

## How to use it

Open Claude Code in your project folder and type one of these:

    /blueprint let's build it together: an app where neighbours lend each other tools
    /blueprint just go: Instagram for home cooks, solo developer, launch in 2 months
    /blueprint plan v2: we want online payments and waitlists
    /blueprint I'm the frontend developer, make me a frontend blueprint

When the blueprint is ready, tell your coding agent:

    Read blueprint/ARCHITECTURE.md and build milestone M1.

## What you get

    blueprint/
    ├── ARCHITECTURE.md   ← the full plan; give this to your coding agent
    ├── versions/         ← a record of each version (v1, v2, ...)
    └── roles/            ← focused plans for frontend, backend, etc.
