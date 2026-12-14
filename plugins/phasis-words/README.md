# Phasis Words

Phasis Words writes in your voice with your saved writing rules, checks drafts, and keeps them private.

## What you get

- The Phasis Words connector at `https://mcp.phas.is/words`, with one sign-in.
- Your writing rules and voices: `start`, `recall`, `list_voices_and_rules`, `save_rule`.
- Writing in your voice and draft checks, including the Phasis Authorship Check: `write_in_voice`, `check_writing`.
- Private drafts: `save_draft`, `list_drafts`, `read_draft`, `archive_draft`.
- Private sources (text or a file): `upload`.
- Share a draft for review, list and stop links, and read replies: `artifact` with `op` `share`, `shares`, `revoke`, or `reviews`.
- Product feedback: `feedback`.

Worlds and external Ways are off by default on Phasis Words. For the full Phasis tools, install the `phasis` plugin instead. It includes `write_in_voice` and `check_writing` too, so you do not need both.

## Install

```
/plugin marketplace add phasis-ai/plugins
/plugin install phasis-words@phasis
```

Then sign in to Phasis when your app asks.

## License

Apache-2.0. See `LICENSE`.
