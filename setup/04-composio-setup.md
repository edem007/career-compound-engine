# Composio Setup

## Purpose

Composio gives Codex controlled access to selected external tools while n8n remains the production automation engine.

Do not rebuild the active Workflow 02 flow in Composio. The production path remains:

Notion approval -> n8n webhook -> Gmail post-ready message -> Airtable log

## Initial Scope

Start with:

- Notion: inspect and update the Content Queue
- Gmail: inspect content-engine emails

Do not initially enable:

- Automatic Gmail sending
- Airtable writes
- LinkedIn posting
- Broad access to every Composio toolkit

Add write/send actions later only when there is a specific workflow that benefits from them.

## Recommended MCP Server

Create one Composio hosted MCP server named:

`Career Compound Codex`

Connect only the Notion and Gmail accounts used by the Career Compound Engine.

Use the smallest practical allowed-tool list. Prefer read actions first, then add narrowly scoped update actions when needed.

## Codex Configuration

Composio MCP configuration belongs in the local Codex configuration, not this GitHub repository.

Required local values:

- Composio hosted MCP server URL
- Composio project API key

Store the API key in a local environment variable named:

`COMPOSIO_API_KEY`

Never commit the API key or a private MCP URL containing credentials.

## Security Notes

- Composio projects isolate API keys, connected accounts, auth configs, and MCP servers.
- Use a dedicated Composio project for Career Compound Engine if the account also serves unrelated projects.
- Keep Composio MCP API-key enforcement enabled.
- Review connected accounts and allowed tools periodically.
- Remove unused write/send permissions.

## Source of Truth

- n8n is the source of truth for automated production workflows.
- Notion is the review and approval workspace.
- Airtable is the content activity tracker.
- Composio is an assistant-access layer, not a replacement for n8n.
