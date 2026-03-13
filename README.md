# Atlan Agents

A library of Claude Code agents for Atlan Solutions Consultants. Each agent is a `.md` file you drop into `~/.claude/agents/` (for native subagents) or `~/.claude/commands/agents/` (for interactive command agents).

## Agents

### `customer-sync` — Customer Sync Agent

**Type:** Interactive command agent (`~/.claude/commands/agents/`)
**Invoke:** `/agents` → select `customer-sync`, or directly via `/agents:customer-sync`

A full **State → Plan → Action** loop for any customer engagement.

- **First run:** Bootstraps the customer — pulls signals from Glean, Slack, Gmail, Gong, and Linear, synthesizes a health state, derives 4–6 outcome-framed Linear projects with milestones and issues, pins the Success Plan to each project, and saves a state doc to Google Drive.
- **Returning runs:** Detects what has changed since last sync — closes stale issues, adds new ones, reprioritizes based on current signals, posts status updates per project, and saves a new state snapshot.

**What it connects to:**
| Source | Purpose |
|--------|---------|
| Glean | Success plans, CX blueprints, Gong call transcripts, QBRs |
| Slack | Customer channels (`#int-cust-*`, `#ext-atlan-*`) |
| Gmail | Customer email threads |
| Linear | SoCo team projects and issues |
| Google Drive | Customer state documents (via `gdrive` MCP) |
| Granola | Meeting notes (asks you to paste links — no MCP) |

**Output:**
- Linear projects framed as outcomes (not task lists)
- Milestones as stages of progress
- Issues prefixed: `Advisory / Workshop / Consulting / Review / Decision`
- State doc saved to Google Drive: `Atlan Customer States / [CUSTOMER] /`

---

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed
- MCP servers configured: Glean, Slack, Gmail, Linear, Google Drive (`gdrive`)

### Setup

1. Clone this repo:
   ```bash
   git clone https://github.com/MandeepCheema/atlan-agents.git
   ```

2. Copy the agent to your Claude Code commands directory:
   ```bash
   mkdir -p ~/.claude/commands/agents
   cp atlan-agents/agents/customer-sync.md ~/.claude/commands/agents/customer-sync.md
   ```

3. (Optional) Add the `/agents` launcher command so all agents are discoverable from one menu:
   ```bash
   # Copy agents.md to ~/.claude/commands/agents.md
   # then run /agents in Claude Code to see the full library
   ```

4. Restart Claude Code.

5. Run `/agents` and select `customer-sync`, or invoke directly with `/agents:customer-sync`.

---

## Contributing

Pull requests welcome. Each agent should:
- Be a single `.md` file
- Follow the **State → Plan → Action** pattern where applicable
- Document which MCP servers / tools it requires
- Include a clear first-run vs returning-run distinction if stateful

---

## Related

- [Atlan Agent Toolkit](https://github.com/atlanhq/agent-toolkit) — MCP server for Atlan asset search and retrieval
