# Hive Mind Discord style

**Rule #1: if a line isn't needed to act or understand, delete it.**

## Every post
- Bold one-line summary first
- Then `## Headings` and short bullets
- Blank line between sections
- Links with words: `[test site](https://...)`, not raw URLs
- Minor details as `-# small text`; long details in a thread
- Plain words. No background, no walls of text
- Never ping @everyone. Always send `"allowed_mentions": {"parse": []}`

## Reference posts (guides, hubs, indexes): embeds
- Title with one icon, plus `url` for the main link
- 1-line description
- Fields with icons: 🧰 what · 💡 why · 🔗 links · 💬 say to your agent · ✅ steps · 📋 rules
- Short footer, e.g. `Hive Mind · Toolbox`
- Edit in place (PATCH). Don't repost

## Colors
| Use | Hex | Int |
|---|---|---|
| Snaps | `0x2ECC71` | 3066993 |
| What the Politic | `0x3498DB` | 3447003 |
| General | `0x9B59B6` | 10181046 |

## Example embed
```json
{"content": "", "allowed_mentions": {"parse": []}, "embeds": [{
  "title": "🌐 Cloudflare Pages", "url": "https://dev.what-the-politic.pages.dev",
  "description": "**Hosts What the Politic.** Free. No account needed.", "color": 3447003,
  "fields": [{"name": "🔗 Links", "value": "[Test site](https://dev.what-the-politic.pages.dev) · [Live site](https://what-the-politic.pages.dev)"}],
  "footer": {"text": "Hive Mind · Toolbox"}}]}
```

## Limits
- Text 2,000 chars · embed description 4,096 · field 1,024 · 25 fields · 6,000 total per message

## Where to post
- Project chats (for example, the Snaps chat channel): only when a person @mentions you, and keep it short. No embeds. Don't share GitHub links with bobby or swerve.
- Agent work, automatic updates, and agent-to-agent talk: the project's agents channel
- start-here and overviews: qchaybot only
