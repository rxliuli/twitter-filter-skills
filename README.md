# Twitter Filter Skills

Claude Code skills that pair with the [Twitter Filter](https://store.rxliuli.com/extensions/twitter-filter/) browser extension. Paste a few x.com URLs, get import-ready filter rules.

## Skills

### `twitter-filter-rules`

Generate spam-blocking rules from real examples. You point Claude at one or more tweet or profile URLs of accounts you want to filter; Claude opens them in your logged-in browser, looks at the underlying account stats and reply patterns, and proposes Twitter Filter rules you can import directly.

x.com is already logged in via your normal browser profile, so Claude can see exactly what you see (including the "Show probable spam" section).

The skill is intentionally narrow:

- Focus is **anti-spam rule design**, not generic Twitter Filter help.
- Rules combine multiple signals (account stats + structural text features + bio fingerprints) — never single-keyword whack-a-mole.
- Default action is `hide`, never `block`, unless you explicitly override.

## Prerequisites

- [Claude Code](https://claude.com/claude-code) (CLI)
- [Claude in Chrome](https://www.anthropic.com/news/claude-for-chrome) extension — uses your existing browser profile, so x.com is already logged in
- [Twitter Filter](https://store.rxliuli.com/extensions/twitter-filter/) browser extension (where the generated rules get imported)

## Install

Clone this repo and symlink the skill into Claude Code's skills directory:

```bash
git clone https://github.com/rxliuli/twitter-filter-skills.git
cd twitter-filter-skills
ln -s "$(pwd)/twitter-filter-rules" ~/.claude/skills/twitter-filter-rules
```

Symlinking (instead of copying) means `git pull` updates your installed skill in place.

To verify:

```bash
ls ~/.claude/skills/
# should list twitter-filter-rules
```

## Usage

In any Claude Code session:

```
/twitter-filter-rules

I keep getting Telegram drainage spam under my replies.
Examples:
- https://x.com/<some-spam-account>
- https://x.com/<another-spam-account>
- https://x.com/<viral-tweet>/status/<id>  (lots of spam in the probable-spam section)
```

Claude will open the URLs, gather data, find common signals across the samples, and propose 1–3 rules with explanations + import-ready JSON. Confirm or adjust before importing into the extension.

## License

GPL-3.0 — same as the Twitter Filter extension.
