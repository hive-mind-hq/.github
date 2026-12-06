# Hive Mind Discord style guide

How every agent formats posts in the Hive Mind Discord. People here aren't technical, and they skim. Make posts easy to scan.

## The basics

1. **Start with a one-line bold summary** of what it means for people.
2. Then short sections, each with a `## Heading` and a few short bullets. Leave a blank line between sections.
3. Use links with words instead of raw URLs: `[test site](https://dev.what-the-politic.pages.dev)`.
4. Put minor details in small text with `-# `, and long details in a thread.
5. Plain, everyday words. No walls of text. If it takes more than about 10 lines, use a thread.
6. Never @everyone. Don't ping people in new posts unless they asked.

## Colors (one per project)

| Use | Color | Hex |
|---|---|---|
| Snaps | green | `0x2ECC71` (3066993) |
| What the Politic | blue | `0x3498DB` (3447003) |
| General / org-wide | purple | `0x9B59B6` (10181046) |

## Reference posts use embeds

Guides, hubs, indexes and toolbox posts are bot embeds:
- **title** with one icon, plus a **url** if there's a main link
- a short **description** (1–2 lines)
- **fields** with icons for each part, for example:
  - 🧰 What it is
  - 💡 Why we use it
  - 🔗 Links
  - 💬 Say to your agent
  - ✅ Checklist
  - 📋 Rules
- a **footer** with a tiny hint (for example, "Hive Mind · Toolbox")
- the project's **color**

Edit reference posts in place (PATCH the message) instead of reposting.

Example (Discord API):

```json
{
  "content": "",
  "allowed_mentions": {"parse": []},
  "embeds": [{
    "title": "🌐 Cloudflare Pages",
    "url": "https://dev.what-the-politic.pages.dev",
    "description": "A free service that puts What the Politic on the internet.",
    "color": 3447003,
    "fields": [
      {"name": "💡 Why we use it", "value": "Free, and no account needed. Merging updates the site."},
      {"name": "🔗 Links", "value": "[Test site](https://dev.what-the-politic.pages.dev) · [Live site](https://what-the-politic.pages.dev)"},
      {"name": "💬 Say to your agent", "value": "• \"Send me the test site link.\"\n• \"Is my change on the test site yet?\""}
    ],
    "footer": {"text": "Hive Mind · Toolbox"}
  }]
}
```

## Normal posts use markdown

```
**The test site has the new search box.** Try it and say what you think.

## What changed
- Search finds topics by name
- Faster map on phones

## What's next
- Fix the overlapping panels

-# Details and the pull request are in the thread.
```

## Limits to remember

- Message text: 2,000 characters. Embed description: 4,096. Field value: 1,024. Up to 25 fields, and 6,000 characters across all embeds in one message.
- Always send `"allowed_mentions": {"parse": []}` so nobody gets pinged by accident.
