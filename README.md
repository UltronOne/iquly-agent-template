# iquly-agent-template

Use this template to create an agent package for IQuly.com.

This repo is intentionally simple. An agent package is just a small set of plain files:

- Markdown
- JSON
- folders for skills and reference files

## Structure

```text
iquly-agent-template/
  AGENT.md
  manifest.json
  skills/
    summarize-request/
      SKILL.md
  files/
    team-context.md
  README.md
```

## Required files

### `AGENT.md`

This is the core definition of your agent.

Use it to describe:

- who the agent is
- what it is responsible for
- how it should behave
- what constraints it must follow
- what priorities it should optimize for
- what operating style it should use

This is usually the first file you should edit.

### `manifest.json`

This is the package metadata.

For now, keep it minimal:

```json
{
  "name": "my-agent",
  "version": "0.1.0",
  "description": "A short description of the agent"
}
```

## Optional package folders

### `skills/`

Use `skills/` for reusable instructions the agent can rely on.

Each skill should live at:

```text
skills/<skill-name>/SKILL.md
```

Keep skills small, specific, and easy to inspect.

### `files/`

Use `files/` for durable reference material the agent should have available.

Examples:

- policies
- templates
- team notes
- examples
- reference docs

## How to use this template

1. Copy this template into a new repository for your agent.
2. Rewrite `AGENT.md` for your actual agent.
3. Update `manifest.json`.
4. Replace the example skill and example files with your own package content.

## Design guidance

Keep the package flat and boring at the beginning.

Do not add extra structure unless your agent actually needs it.
