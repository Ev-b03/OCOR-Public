# Deckary PowerPoint MCP

Deckary connects Claude Code, Cursor, Codex, and other compatible AI agents to the PowerPoint presentation already open on your computer. Its hosted MCP server lets an authorized agent inspect, render, create, and make targeted edits to native PowerPoint slides through the Deckary Office add-in.

The hosted service and add-in implementation are proprietary. This public repository is the canonical technical reference for setup, architecture, capabilities, security boundaries, and troubleshooting.

- Website: [deckary.com](https://deckary.com)
- Claude Code setup: [deckary.com/claude-code-powerpoint](https://deckary.com/claude-code-powerpoint)
- Full MCP documentation: [deckary.com/integrations/mcp](https://deckary.com/integrations/mcp)
- MCP endpoint: `https://deckary.com/mcp`

## Install in Claude Code

Claude Code recommends HTTP for remote MCP servers. Run:

```bash
claude mcp add --transport http deckary https://deckary.com/mcp
```

Then:

1. Run `/mcp` inside Claude Code and complete the Deckary OAuth sign-in.
2. [Install Deckary for Microsoft Office](https://deckary.com/office-add-in) and sign in with the same account.
3. Open the presentation in desktop PowerPoint and keep the Deckary task pane running.
4. Turn on the **MCP** toggle in the Deckary task pane.
5. Ask Claude Code to list the live presentations before it reads or edits one.

For a project-level configuration, copy [`examples/claude-code.mcp.json`](examples/claude-code.mcp.json) to `.mcp.json` in your project root.

## Architecture

```mermaid
flowchart LR
    A[Claude Code, Cursor, or Codex] -->|Streamable HTTP + OAuth| B[Deckary MCP]
    B -->|Owner-scoped live session| C[Deckary PowerPoint add-in]
    C -->|Office.js read, render, and author| D[Open PowerPoint presentation]
```

The external agent owns its model, reasoning, project context, and visual judgment. Deckary owns authentication, exact artifact routing, presentation validation, PowerPoint execution, stale-write protection, and authoritative readback.

The same MCP endpoint also exposes saved Deckary Web Builder presentations. Those do not require PowerPoint to be open. Live PowerPoint access is a separate, explicitly permissioned interface.

## Live PowerPoint capabilities

| Question | Deckary |
|---|---|
| Can the agent read the open PowerPoint? | Yes. It can read the live deck structure and editable slide state. |
| Can it edit the open presentation? | Yes. It can create a slide or make targeted edits to one existing slide per authoring call. |
| Are changes editable afterward? | Yes. Changes are committed as native PowerPoint content. |
| Does it use the existing theme and layouts? | Yes. The agent receives the live theme colors and layout catalog before authoring. |
| Windows | Supported through the Deckary Office add-in. |
| macOS | Supported through the Deckary Office add-in. |
| Requires the PowerPoint add-in | Yes, for a live presentation. |
| Requires a Deckary account | Yes. The MCP server uses OAuth, and the add-in must use the same account. |

## Tools

### Live PowerPoint

| Tool | Purpose |
|---|---|
| `list_live_presentations` | Discover presentations currently shared from the signed-in user's add-in. |
| `read_live_presentation` | Read the deck structure, current artifact version, layouts, theme facts, and requested editable slide scenes. |
| `inspect_live_objects` | Inspect complete rich text, native table cells, Deckary chart configuration, and exact appearance before a precise edit. |
| `render_live_slides` | Return images produced by PowerPoint's native renderer for visual inspection. |
| `author_slide` | Create one slide or apply targeted edits to one existing slide, then return fresh state and pixels. |

### Saved Deckary Web Builder presentations

| Tool | Purpose |
|---|---|
| `list_decks` | List the authenticated user's saved browser presentations. |
| `read_deck` | Read editable presentation structure and current revision. |
| `render_consulting_visual` | Prepare a validated consulting visual against the saved deck's theme. |
| `render_slides` | Render exact slide PNGs for visual inspection. |
| `author_deck` | Create, revise, reorder, or remove content through a validated authoring contract. |

These tools are deterministic presentation capabilities. Deckary MCP does not invoke another model on behalf of the calling agent.

## Example prompts

```text
Read the presentation I have open, summarize its storyline, and flag the three weakest slides. Do not edit anything yet.
```

```text
Render slide 7, then tighten its title and supporting copy without changing the chart or the slide layout.
```

```text
Create one recommendation slide after slide 9 using the deck's existing theme and the evidence in this project.
```

## Security and write safety

- OAuth scopes saved-deck access and live-PowerPoint access separately.
- Live PowerPoint sharing is explicit and account-scoped.
- The live session ends when MCP is disabled, the user signs out, the task pane closes, or the connection disappears.
- Every live write refreshes Office state and compares the expected artifact version before mutation.
- Deckary rejects offline work instead of queuing it.
- A write with an unknown settlement must be inspected before any retry.

Read the detailed [security model](docs/security.md).

## Limits

- Live PowerPoint work requires desktop PowerPoint, the Deckary task pane, and an active sharing session.
- Each `author_slide` call creates or edits exactly one slide.
- Protected slide replacement and nonempty source bindings are not available through the external live-PowerPoint path.
- The service is hosted; this repository does not contain the MCP server or add-in source code.

## Troubleshooting

See [docs/troubleshooting.md](docs/troubleshooting.md) for sign-in loops, missing presentations, version conflicts, disconnected sessions, and unknown write settlements.

## Further reading

- [Deckary Claude Code + PowerPoint guide](https://deckary.com/claude-code-powerpoint)
- [Deckary MCP tools and reviewer setup](https://deckary.com/integrations/mcp)
- [PowerPoint MCP servers compared](https://deckary.com/blog/powerpoint-mcp-servers-compared)
- [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

## Feedback

Open a GitHub issue for documentation problems or reproducible setup failures. Do not include presentation content, access tokens, credentials, private callback URLs, or customer data.
