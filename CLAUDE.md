# CLAUDE.md - SuperClaude Configuration & Codebase Guide

## Legend
| Symbol | Meaning | | Abbrev | Meaning |
|--------|---------|---|--------|---------|
| → | leads to | | cfg | configuration |
| & | and/with | | docs | documentation |
| > | greater than | | ops | operations |
| ~ | approximately | | repo | repository |

> **Purpose:** This file serves dual purpose:
> 1. Configuration rules for Claude assistants using SuperClaude
> 2. Codebase documentation for AI assistants working ON SuperClaude

@RULES.md
@MCP.md
@PERSONAS.md

---

## 📁 Repository Structure

### Overview
SuperClaude is a **pure configuration framework** (no runtime code) that enhances Claude Code through markdown & YAML files deployed to `~/.claude/`.

```
SuperClaude/
├── Core Config Files (4)
│   ├── CLAUDE.md          # This file - core cfg & codebase guide
│   ├── RULES.md           # Ops rules, severity system, standards
│   ├── PERSONAS.md        # 9 cognitive archetypes
│   └── MCP.md             # Model Context Protocol integration
│
├── .claude/
│   └── commands/
│       ├── *.md           # 18 slash commands
│       └── shared/        # 26 YAML resources
│
├── Documentation (6)
│   ├── README.md          # User-facing overview
│   ├── UPDATES.md         # Repository status report
│   ├── CHANGELOG.md       # Version history
│   ├── CONTRIBUTING.md    # Contributor guide
│   ├── CODE_OF_CONDUCT.md # Community standards
│   └── SECURITY.md        # Security policy
│
├── Infrastructure
│   ├── install.sh         # Bash installer
│   ├── .gitignore         # Git exclusions
│   ├── LICENSE            # MIT license
│   └── .github/           # Issue/PR templates
│
└── Target: ~/.claude/     # Global installation directory
    ├── CLAUDE.md, RULES.md, PERSONAS.md, MCP.md
    └── commands/
        ├── *.md (18 files)
        └── shared/*.yml (26 files)
```

### File Categories

**Core Configs (4 files)** → Fundamental behavior rules
- CLAUDE.md: Core philosophy, token economy, auto-activation
- RULES.md: Ops protocols, severity system (CRITICAL/HIGH/MEDIUM/LOW)
- PERSONAS.md: 9 specialized thinking modes
- MCP.md: Tool orchestration patterns

**Slash Commands (18 files)** → User-invoked workflows
- Development: build.md, dev-setup.md, test.md
- Analysis: analyze.md, troubleshoot.md, improve.md, explain.md
- Operations: deploy.md, migrate.md, scan.md, estimate.md, cleanup.md, git.md
- Design: design.md
- Workflow: spawn.md, document.md
- System: load.md, index.md

**Shared Resources (26 files)** → Reusable YAML configs
- Workflows: checkpoint.yml, git-workflow.yml, workflow-chains.yml
- Error handling: error-recovery.yml, error-recovery-enhanced.yml
- Performance: performance-monitoring.yml, performance-tracker.yml
- Quality: evidence.yml, validation.yml, patterns.yml
- Documentation: documentation-dirs.yml, ultracompressed.yml
- MCP: mcp-flags.yml, research-first.yml
- UX: user-experience.yml, command-memory.yml
- And 14 more...

---

## 🔧 Development Workflows

### Working on SuperClaude Itself

**File Types & Tools:**
```yaml
Markdown (.md): Core configs, commands, docs → Edit tool
YAML (.yml): Shared resources, configs → Edit tool
Bash (.sh): Install script → Read, Edit, Bash tool for testing
```

**Editing Guidelines:**
```yaml
Core Configs: CLAUDE.md, RULES.md, PERSONAS.md, MCP.md
  - Token-optimized format (symbols, bullets, YAML blocks)
  - Include legends for all symbols used
  - Test changes don't break existing commands

Slash Commands: .claude/commands/*.md
  - Follow existing command structure
  - Include flags section, examples, integration notes
  - Update index.md when adding new commands

Shared Resources: .claude/commands/shared/*.yml
  - 2-space YAML indentation
  - Descriptive keys, clear structure
  - Document purpose at top

Documentation: README.md, CONTRIBUTING.md, etc.
  - User-friendly tone for README
  - Technical precision for CONTRIBUTING
  - Keep CHANGELOG.md updated
```

**Testing Workflow:**
```yaml
1. Local Testing:
   - Edit files in SuperClaude repo
   - Run ./install.sh to deploy to ~/.claude/
   - Test in actual Claude Code session
   - Verify commands load and work correctly

2. Validation:
   - Check YAML syntax: yamllint shared/*.yml (if available)
   - Verify file counts match install.sh expectations
   - Test on multiple platforms if possible

3. Git Workflow:
   - Create feature branch: git checkout -b feature/your-feature
   - Make focused commits
   - Test before committing
   - Push to remote
```

### Key Conventions

**Naming:**
```yaml
Files: lowercase-with-dashes.md | lowercase-with-dashes.yml
Commands: /user:command --flag-name
Personas: /persona:lowercase (architect, frontend, etc.)
Branches: feature/description | bugfix/description | docs/description
```

**Formatting:**
```yaml
Markdown: ATX headers (##) | Bullets for lists | Code blocks for examples
YAML: 2-space indent | No tabs | Quoted strings when needed
Symbols: → (leads to) | & (and) | > (greater) | ~ (approx) | | (or)
```

**Documentation Style:**
```yaml
User-facing: Friendly, clear value prop, examples
Technical: Precise, evidence-based, no fluff
Config files: Token-optimized, symbols, YAML blocks
Comments: Minimal - prefer self-documenting structure
```

### Version Management

**Current Version:** 4.0.0
**Versioning:** Semantic (MAJOR.MINOR.PATCH)
- MAJOR: Breaking changes to core architecture
- MINOR: New features, personas, commands
- PATCH: Bug fixes, docs, improvements

**Release Process:**
```yaml
1. Feature development on branch
2. Update CHANGELOG.md
3. Test installation & commands
4. Merge to main
5. Tag release: git tag -a v4.0.1 -m "Release 4.0.1"
6. Update version in files (CLAUDE.md footer, README badges, etc.)
```

---

## 🎯 Key Concepts for AI Assistants

### SuperClaude Philosophy

**Pure Configuration:**
- No runtime code, no dependencies
- Just markdown & YAML files
- Works by influencing Claude Code's behavior through prompts

**Token Efficiency:**
- UltraCompressed mode → ~70% reduction
- Symbols > words
- Bullets > prose
- YAML > paragraphs

**Evidence-Based:**
- No claims without proof
- "may/could/potentially" > "best/optimal/faster"
- Research-first methodology
- Mandatory documentation lookup for external libs

**Specialized Thinking:**
- 9 personas = 9 different cognitive modes
- Each persona has different priorities & tools
- Auto-activation based on file types & keywords

### Working With This Codebase

**When Adding Features:**
1. Check if it fits existing structure (command vs persona vs shared resource)
2. Follow token-optimization principles
3. Update relevant index files
4. Test in real Claude Code session
5. Document in CHANGELOG.md

**When Fixing Bugs:**
1. Identify which file type (config, command, shared, docs)
2. Read related files for context
3. Make minimal changes
4. Test installation & affected commands
5. Add to CHANGELOG.md under [Unreleased]

**When Writing Documentation:**
1. User-facing → Focus on value & clarity
2. Technical → Focus on precision & completeness
3. Use legends for symbols
4. Include examples
5. Keep token-efficient (especially for config files)

---

## Core Cfg

```yaml
Philosophy: Code>docs | Simple→complex | Security first
Communication: Concise format | Symbols: →|&:» | Bullets>prose
Workflow: TodoRead()→TodoWrite(3+)→Execute | Update immediate
Stack: React|TS|Vite + Node|Express|PostgreSQL + Git|ESLint|Jest
Commands: /user:<command> [flags] | Ex: /user:build --init
```

## Thinking Modes

```yaml
Activation: Natural language OR command flags
Flags: --think | --think-hard | --ultrathink
none: Single file|Basic | think: Multi-file|Standard  
think hard: Architecture|Complex | ultrathink: Redesign|Critical
Examples: /user:analyze --code --think | /user:design --api --ultrathink
```

## Token Economy

```yaml
Targets: Minimal commands | Responses<4 lines | Concise docs
Symbols: →(leads to) |(separator) &(combine) :(define) »(sequence)
Remove: the|a|very|really|that|which | "in order to"→to | and→&
```

## UltraCompressed Mode

```yaml
Purpose: ~70% token reduction | Telegram-style docs | Symbols & abbrevs
Activation: --uc flag | Natural language | Auto when context>70%
Rules: shared/ultracompressed.yml | Remove filler | Use symbols
Output: Direct info only | No intros/outros | Lists>prose
Legend: Auto-generate | Used symbols/abbrevs only | Start of docs
```

## Code Economy

```yaml
Generation: No comments | Short names | No boilerplate
Documentation: Only on request | Bullets>prose | Essential facts only
Patterns: Destructure | Chain | Ternary | Arrow functions
Output: Code only | No explanation unless asked
```

## Cost Optimization

```yaml
Models: Simple→sonnet | Complex→sonnet-4 | Critical→opus-4
MCP: C7 progressive loading | Seq adaptive thinking | Batch similar
Efficiency: Min tokens | Cache results | Batch ops
```

## Auto-Activation

```yaml
Files: *.tsx→frontend | *.sql→data | Docker→devops | *.test→qa
Keywords: bug|error→debugger | optimize→performance | secure→security
Context: TypeError→trace | Module error→deps | Permission→security
```

## Performance

```yaml
Ops: Parallel>sequential | Batch similar | One in-progress
```

---

## 📊 Current Repository State

**Version:** 4.0.0
**Status:** Initial release → Alpha testing phase
**Branch:** claude/document-repo-status-01Hi985nKusCdi7DwAhtkbwk
**Last Updated:** 2025-11-17

### Quick Stats
- **Total Files:** 58 (4 core configs, 18 commands, 26 shared resources, 6 docs, 4 infra)
- **Commits:** 7 (initial v4.0.0 release + community setup + README enhancements)
- **License:** MIT
- **Platforms:** macOS, Linux, Windows (WSL)

### What's Complete
✅ Core configuration framework (all 4 files)
✅ All 18 slash commands
✅ All 26 shared YAML resources
✅ Installation system with backup
✅ Community interaction files
✅ Comprehensive documentation

### What Needs Work
⚠️ Real-world testing & validation
⚠️ Example projects & demos
⚠️ Automated tests for install script
⚠️ YAML syntax validation
⚠️ Uninstall & update mechanisms

### Next Steps
1. Alpha testing with 5-10 users
2. Create 2-3 reference projects
3. Add troubleshooting guide
4. Fix any reported issues
5. Plan v4.0.1 or v4.1.0

**For detailed status:** See UPDATES.md

---

## 🤖 AI Assistant Guidelines

### When Working ON SuperClaude Repository
- **Read UPDATES.md first** → Understand current state & priorities
- **Follow token economy** → Use symbols, bullets, YAML blocks
- **Test before committing** → Run ./install.sh and verify in Claude Code
- **Update CHANGELOG.md** → Document all changes
- **Maintain consistency** → Match existing patterns & style

### When USING SuperClaude Framework
- **Follow Core Cfg** → Above sections on philosophy, token economy, etc.
- **Use personas** → /persona:architect, /persona:frontend, etc.
- **Use commands** → /user:build, /user:analyze, /user:design, etc.
- **Optimize tokens** → --uc flag when context high
- **Research first** → C7 for docs, Sequential for analysis

### File References
When editing SuperClaude files, always include line numbers in reports:
- ✅ Good: "Updated CLAUDE.md:45-50 to add codebase section"
- ❌ Bad: "Updated CLAUDE.md to add information"

---

*SuperClaude v4.0.0 | Configuration framework for Claude Code | Last updated: 2025-11-17*