# Phasis

**Agents that know the job and the world.**

Phasis gives your agent the job and the world. Your agent reads the rules saved for this work: the rules, decisions, corrections, and statements that you and your team saved in Phasis. When you state a new rule or decision, the Phasis skill tells the agent to save it at once and show one line with the Receipt for the save.

The World of Work is live: ask who does a role or how a team handles a workflow, and Phasis returns sourced responsibilities, employer tool stacks, and handoffs with dates and links. Ask for suppliers of a chemical, and the agent searches the Phasis Chemicals World and shows the source and date of each result.

You stay in control of what the agent learns. You can see, confirm, update, and stop each learning.

## The plugin

The Phasis plugin is in [plugins/phasis](plugins/phasis). Its [README](plugins/phasis/README.md) explains what you need, how to connect it to `https://mcp.phas.is/mcp`, what it sends, and where.

For writing-only setups, the lightweight [plugins/phasis-words](plugins/phasis-words) plugin (`0.1.0`) connects to `https://mcp.phas.is/words` with saved writing rules, voice calibration, and Phasis Authorship Check.

For Codex, [codex/AGENTS.md](codex/AGENTS.md) holds the same Core v2 instructions as the plugin hook. [codex/README.md](codex/README.md) explains how to set up Codex CLI sign-in.

## Support

- Email: [support@phas.is](mailto:support@phas.is)
- Support page: [phasis.ai/support](https://phasis.ai/support)
- Privacy policy: [phasis.ai/privacy](https://phasis.ai/privacy)
- Terms of service: [phasis.ai/terms](https://phasis.ai/terms)

## License

Apache License 2.0. See [LICENSE](LICENSE).
