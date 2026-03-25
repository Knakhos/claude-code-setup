# Claude Code Setup — Stefano's Config

## Quick Install

### 1. Copy core config files
```bash
# From this zip's root:
cp settings.json ~/.claude/settings.json
cp -r agents/ ~/.claude/agents/
cp -r rules/ ~/.claude/rules/
```

### 2. Install plugin marketplaces
Open Claude Code and run these commands:
```
/install-plugin wshobson/agents
/install-plugin obra/superpowers-marketplace
/install-plugin anthropics/claude-plugins-official
/install-plugin affaan-m/everything-claude-code
```

### 3. Enable plugins
Run `/plugins` in Claude Code, then enable:
- `backend-development` (from claude-code-workflows)
- `agent-orchestration` (from claude-code-workflows)
- `code-review-ai` (from claude-code-workflows)
- `superpowers` (from superpowers-marketplace)
- `superpowers-chrome` (from superpowers-marketplace)
- `superpowers-developing-for-claude-code` (from superpowers-marketplace)
- `episodic-memory` (from superpowers-marketplace)
- `agent-sdk-dev` (from claude-plugins-official)
- `frontend-design` (from claude-plugins-official)
- `security-guidance` (from claude-plugins-official)
- `serena` (from claude-plugins-official)
- `everything-claude-code` (from everything-claude-code)

### 4. Settings explained

**settings.json** includes:
- `alwaysThinkingEnabled: true` — Extended thinking always on
- `enableAgentTeams: true` — Multi-agent team coordination
- `teammateMode: "in-process"` — Agents run in-process (faster)
- `skipDangerousModePermissionPrompt: true` — Skip dangerous mode warning
- 36 pre-approved Bash command patterns (git, npm, gh, curl, etc.)

**Hooks:**
- Auto-Prettier on save (ts/tsx/js/css files)
- Git push review warning
- Block unnecessary doc file creation
- Windows notification popup when Claude needs attention
- PR URL logging after `gh pr create`

**NOTE:** The Notification hook uses `powershell.exe` (Windows only).
On Mac, replace with:
```
osascript -e 'display notification "Claude Code needs attention" with title "Claude Code"'
```

### 5. What you get

**25 Agents** — Specialized sub-agents for architecture, TDD, security review, code review,
database review, UI design, build error resolution, and more.

**47 Skills** — Installed via plugins (step 2-3). Covers TDD, verification loops, security scans,
deployment, Django/Spring Boot/Go/Python patterns, and more.

**13 Rules** — Coding style, git workflow, security, testing, performance guidelines
that apply to every conversation.

**13 Plugins** — Backend dev, frontend design, Chrome control, episodic memory,
code review, security, and the everything-claude-code mega-pack.
