---
name: creative-tags
description: "Tags ad creatives in TheOptimizer: uses and fills the AI tags (hook, angle, offer, persona, emotion, style), creates custom tag groups, and tags creatives by hand so reports can group by them. Use when the user wants to tag, label, categorize or group creatives, or when reports show untagged ads."
---

# Tag creatives

## Connection

Everything runs through the `theoptimizer` MCP server: `exec` reads, `exec_write` makes routine changes, `exec_high_impact` makes changes that spend, switch on or delete. Each takes one `command`. If the server asks for sign-in, tell the user to run `/mcp`, pick theoptimizer and sign in.

## Steps

1. `learn creatives/ai-tags`, then list the existing tag groups. Reuse one before you make another.
2. For AI tags: estimate, tell the user the number of creatives and the credits, and start only after their yes. Only workspace owners and admins can start it.
3. For a custom group: agree on a short list of clear values first, then create it.
4. For tagging by hand: show the plan as a table (creative, tag, why), get a yes, then apply.
5. Show the result with a report grouped by the tag.

## Rules

- Tag only what you can see or read. List the unsure ones instead of guessing.
- One spelling per value. Look for it before you add it.
