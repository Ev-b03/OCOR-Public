# Troubleshooting Deckary PowerPoint MCP

## Claude Code does not show Deckary

Confirm the server was added:

```bash
claude mcp get deckary
```

If it is missing, run:

```bash
claude mcp add --transport http deckary https://deckary.com/mcp
```

Then start Claude Code and open `/mcp` to check the connection status.

## Sign-in keeps repeating

Remove the Deckary server, add it again, and complete OAuth with the intended Deckary account:

```bash
claude mcp remove deckary
claude mcp add --transport http deckary https://deckary.com/mcp
```

If the browser callback fails after a successful sign-in, follow the callback guidance shown by Claude Code.

## No live PowerPoint presentations appear

Check all of the following:

1. The Deckary Office add-in is installed in desktop PowerPoint.
2. The Deckary task pane is open and signed in with the same account used for MCP OAuth.
3. A presentation is open.
4. The **MCP** toggle in the Deckary task pane is on.
5. The task pane still shows a connected sharing state.

Ask the agent to run `list_live_presentations` again after fixing the session.

## A version conflict is returned

The presentation changed after the agent observed it. Ask the agent to read the current live presentation again, reconsider the planned change against the fresh state, and submit one new authoring request with the current artifact version.

## A live write returns `settlement_unknown`

Do not repeat the write automatically. Reconnect if needed, read the current presentation, render the target slide, and determine whether the original change was already committed before deciding what to do next.

## The live presentation disappears

Live sessions are ephemeral. Reopen the Deckary task pane if it was closed, confirm the account is signed in, and turn MCP sharing on. A presentation that is not actively shared is intentionally unavailable to the remote agent.

## Saved browser decks appear, but the open PowerPoint does not

The two interfaces use the same endpoint but separate permissions and artifact boundaries. Saved Deckary Web Builder access does not automatically grant live PowerPoint access. Complete the live-PowerPoint OAuth permission and enable the add-in sharing session.

## Reporting a reproducible documentation or setup problem

Open a GitHub issue with:

- the MCP client and version;
- the operating system;
- whether the failure affects saved Web Builder decks or live PowerPoint;
- the exact non-sensitive error message; and
- the smallest reproducible sequence.

Do not include OAuth tokens, credentials, callback URLs containing secrets, presentation content, or customer data.
