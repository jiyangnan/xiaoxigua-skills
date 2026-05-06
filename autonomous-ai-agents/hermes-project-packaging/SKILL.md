---
name: hermes-project-packaging
version: 1.0
description: |
  Package Hermes Agent skills and scripts into a standalone, installable
  GitHub project. Use when the user wants to share or distribute a set of
  Hermes capabilities so other agents can install them with one command.
trigger: |
  Use when the user asks to: (1) package skills into a project/repo, 
  (2) make something installable for other agents, (3) create a standalone
  toolkit from existing Hermes skills/scripts.
---

# Hermes Project Packaging

## Core Principle

A distributable Hermes project must be **self-contained** and **one-command installable**.
Other agents should clone, run install, and have everything working.

## Project Structure Template

```
project-name/
├── install.sh                 # One-command installation
├── requirements.txt           # Python dependencies
├── SOUL.md                    # Personality/thinking mode (append-only)
├── LICENSE                    # MIT recommended
├── README.md                  # Quick start + what's inside
├── .gitignore                 # __pycache__/, *.db, .env, .DS_Store
├── skills/                    # SKILL.md files in category/name/ layout
│   └── category/
│       └── skill-name/
│           └── SKILL.md
├── scripts/                   # Executable Python/shell scripts
│   └── engine.py
└── docs/
    ├── DESIGN.md              # Architecture + first-principles reasoning
    └── API.md                 # Script/API reference
```

## install.sh Template

Must handle:
1. **Pre-flight**: Check Hermes dir exists, Python available
2. **Dependencies**: `pip install -r requirements.txt`
3. **Skills**: Copy to `~/.hermes/skills/<category>/<name>/SKILL.md`
4. **Scripts**: Copy to appropriate dir, `chmod +x`
5. **Data init**: Create DB dirs, run init commands
6. **SOUL.md**: **Append, don't overwrite** — with dedup check via `grep`
7. **API keys**: Check and warn if missing, don't fail
8. **Verify**: Run health checks for each component

Key pattern for SOUL.md dedup:
```bash
if grep -q "UniqueMarkerText" "${HERMES_DIR}/SOUL.md" 2>/dev/null; then
    echo "  ✅ Already installed (skipped)"
else
    cat SOUL.md >> "${HERMES_DIR}/SOUL.md"
fi
```

## Skill Copy Convention

Skills go to `~/.hermes/skills/<category>/<name>/SKILL.md`. The category must match what appears in the available_skills list (e.g., `autonomous-ai-agents`, `content`, `productivity`).

## API Key Management

- **Never** include keys in the repo
- **Check** for required keys in install.sh, warn if missing
- **Document** where to get keys and how to set them (in README)
- Common env vars live in `~/.hermes/.env`

## GitHub Push Pattern

```bash
cd project-dir
git init
git add -A
git commit -m "emoji description of initial release"
gh repo create project-name --public \
  --description "One-line description" \
  --source . --push
```

## Pitfalls

- **SOUL.md duplication**: Always grep before appending. Install script may run twice.
- **Memory capacity**: `~/.hermes/` memory has a ~2200 char limit. Don't try to write large entries via install.sh.
- **Embedding provider dependency**: If the project uses embeddings, document the provider and endpoint explicitly. OpenAI quota may be exhausted; GLM (z.ai) is a fallback with endpoint `https://api.z.ai/api/paas/v4/embeddings`, model `embedding-3`.
- **sentence-transformers timeout**: Heavy ML packages may timeout during pip install on constrained environments. Prefer API-based embedding over local models.
- **Script paths in SKILL.md**: Use `~/.hermes/` absolute paths, not relative project paths, since skills are copied out of the repo.
