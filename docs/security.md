# Deckary PowerPoint MCP security model

Deckary's MCP endpoint is a hosted, authenticated presentation interface. Live PowerPoint access has an additional add-in sharing boundary: a valid MCP token alone does not grant access to a presentation on a user's computer.

## Identity and permissions

- The remote MCP endpoint uses OAuth.
- Saved Deckary presentations and live PowerPoint sessions use separate delegated permissions.
- Repository and session access is scoped to the signed-in Deckary account.
- The PowerPoint add-in must be signed in with the same account that authorized the MCP client.

## Explicit live sharing

The user turns on **MCP** in the Deckary PowerPoint task pane. Only then does the add-in register an ephemeral live presentation session.

Sharing ends when the user:

- turns MCP off;
- signs out of Deckary;
- closes the Deckary task pane; or
- loses the live connection.

Deckary does not grant live document access merely because the add-in is installed.

## Routing and stale-write protection

Every live command is bound to an authenticated owner, an exact session identifier, a connection generation, and the expected artifact version. The add-in refreshes Office state before an accepted authoring request and compares the expected version before mutation. A mismatch produces no write.

Only one command can be in flight for a live session. Offline work is rejected rather than queued.

## Authoring boundary

`author_slide` is the only live write tool. One call can create one slide or make targeted changes to one existing slide. Deckary validates the complete authoring program before committing it in PowerPoint, then returns fresh artifact state and PowerPoint-rendered pixels.

An interrupted or unreadable post-commit response is reported as `settlement_unknown`. The caller must read the current presentation and determine whether the change landed. It must not automatically retry the write.

## Model boundary

The MCP caller owns inference, intent, generation, and visual judgment. Deckary MCP exposes deterministic presentation tools and does not invoke another AI model on the caller's behalf.

## Reporting a security issue

Do not open a public GitHub issue for a suspected vulnerability. Use Deckary's contact channel at [deckary.com/contact](https://deckary.com/contact) and describe the affected surface without including access tokens, credentials, private presentation content, or customer data.
