---
name: skill-sync-workflow
version: 1.0
description: |
  Three-way sync workflow for keeping skills consistent across:
    1. Active local installation (~/.hermes/skills/)
    2. Source project repo (e.g., agent-cognitive-kit)
    3. Skills collection repo (xiaonangua-openclaw-skills)
  
  This is the "维护铁律" (maintenance iron law): every skill update MUST be
  synced to all three locations. Triggered when the user asks to "sync skills",
  "update the project", or after any non-trivial skill modification.
trigger: |
  Use after any skill creation, update, or modification. Also use when the user
  says "同步", "sync", "更新到项目", or references the maintenance iron law.
  Do NOT use for trivial one-off changes that won't be reused.
---

# Skill Sync Workflow — Three-Way Sync

## Architecture

```
Active Installation          Source Project            Collection Repo
~/.hermes/skills/     ←→   agent-cognitive-kit/  →   xiaonangua-openclaw-skills/
                           (standalone GitHub)        (skills hub GitHub)
```

Direction of truth: **Local installation is always the most up-to-date** (it's where skills are actively used and iterated). Sync flows: Local → Project → Collection.

## The Three Locations

| # | Location | Path | Purpose |
|---|----------|------|---------|
| 1 | **Active installation** | `~/.hermes/skills/autonomous-ai-agents/` | Where Hermes loads skills at runtime |
| 2 | **Source project** | `~/agent-cognitive-kit/` | Standalone installable project with docs |
| 3 | **Collection repo** | `~/xiaonangua-openclaw-skills/` | Hub repo for all skills (GitHub) |

## Step-by-Step Sync Process

### Step 1: Diff local vs source project

```bash
diff ~/.hermes/skills/autonomous-ai-agents/<skill-name>/SKILL.md \
     ~/agent-cognitive-kit/skills/<skill-name>/SKILL.md
```

For scripts:
```bash
diff ~/.hermes/<engine-path>/<script>.py \
     ~/agent-cognitive-kit/scripts/<script>.py
```

**Decision**: If local is newer → copy local to project. If project is newer → copy project to local. If identical → skip.

### Step 2: Copy updated files to collection repo

```bash
# Skills go under skills/cognitive-kit/ in the collection repo
mkdir -p ~/xiaonangua-openclaw-skills/skills/<category>/<skill-name>/
cp <source>/SKILL.md ~/xiaonangua-openclaw-skills/skills/<category>/<skill-name>/
```

### Step 3: Update READMEs in collection repo

Both `README.md` (English) and `README-CN.md` (Chinese) must be updated:
- Directory structure section: add the new skill entry
- Dependencies table: add runtime requirements
- Changelog: add entry with date and description

### Step 4: Commit and push BOTH repos

**Project repo** (agent-cognitive-kit):
```bash
cd ~/agent-cognitive-kit
git add -A && git commit -m "description" && git push origin main
```

**Collection repo** (openclaw-skills):
```bash
cd ~/xiaonangua-openclaw-skills
git add -A && git commit -m "description" && git push origin main
```

### Step 5: Verify

```bash
# Quick sanity check
diff <local-skill> <project-skill>  # should be identical
diff <project-skill> <collection-skill>  # should be identical
```

## Known Locations for Common Skills

| Skill | Local Path | Project Path | Collection Path |
|-------|-----------|-------------|-----------------|
| autonomous-loop | `~/.hermes/skills/autonomous-ai-agents/autonomous-loop/` | `agent-cognitive-kit/skills/autonomous-loop/` | `openclaw-skills/skills/cognitive-kit/autonomous-loop/` |
| episodic-index | `~/.hermes/skills/autonomous-ai-agents/episodic-index/` | `agent-cognitive-kit/skills/episodic-index/` | `openclaw-skills/skills/cognitive-kit/episodic-index/` |
| episodic_index.py | `~/.hermes/episodic-index/scripts/` | `agent-cognitive-kit/scripts/` | `openclaw-skills/scripts/` |
| personality.md | (in SOUL.md) | `agent-cognitive-kit/personality.md` | `openclaw-skills/skills/cognitive-kit/personality.md` |

## Pitfalls

- **Repo name**: The collection repo is `xiaonangua-openclaw-skills` (NOT "Hermes-skills"). GitHub: `https://github.com/jiyangnan/xiaonangua-openclaw-skills`
- **Generated content**: Don't commit article drafts, build artifacts, or temporary files. Check `.gitignore` in both repos.
- **Stale docs**: When sync mechanism changes (e.g., adding `ei` wrapper), API.md and README docs can become outdated. Always diff docs too.
- **Commit messages**: Use emoji prefix + descriptive message. Both repos should have related but independent commits.
- **Collection repo may not be cloned**: If `~/xiaonangua-openclaw-skills/` doesn't exist, clone it first from GitHub.
