# open-claude

Opens a Claude desktop app session from an `https` link, for apps like Notion that drop `claude://` links.

Each of these redirects to `claude://claude.ai/epitaxy/local_<session-id>`:

- `https://tracykm.github.io/open-claude/#local_<session-id>`: the id is never sent to GitHub. Use this where the `#` survives, like Notion.
- `https://tracykm.github.io/open-claude/local_<session-id>`: served by `404.html`. Use this from Claude's file panel, which drops both `#` and `?` when it opens a link.
