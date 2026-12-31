# AtlasOmnia Community Skills

A curated **source-link directory** of community-made [Hermes Agent](https://hermes-agent.nousresearch.com/) skills. This repository indexes upstream work; it does **not** copy, bundle, or redistribute anyone’s skill content.

Community skills are agent-readable workflows, not Desktop plugins and not profiles. For Desktop extensions, see [AtlasOmnia Community Plugins](https://github.com/AtlasOmnia/community-plugins). For static YAML themes, see [AtlasOmnia Community Skins](https://github.com/AtlasOmnia/community-skins). Atlas-owned packs remain separate in [hermes-custom-pack](https://github.com/AtlasOmnia/hermes-custom-pack).

> Listings are **source-verified, not security-audited**. A skill can direct an agent to run commands, access external services, or configure credentials. Read its `SKILL.md` and upstream README before installing it.

## Initial directory

| Skill | What it covers | Upstream |
|---|---|---|
| SearXNG Backend | Self-hosted web search and extraction for Hermes through SearXNG. | [Luna2026-a11y/searxng-hermes](https://github.com/Luna2026-a11y/searxng-hermes/blob/main/SKILL.md) |
| WeChat iLink Adapter | Installation and QR-login workflow for the WeChat iLink Bot API adapter. | [RongleCat/hermes-wechat](https://github.com/RongleCat/hermes-wechat/blob/main/SKILL.md) |
| Nextcloud | WebDAV, Notes, tasks, calendar, and contacts integration with self-hosted Nextcloud. | [adnw-vinc/hermes-nextcloud](https://github.com/adnw-vinc/hermes-nextcloud/blob/main/SKILL.md) |
| Knowledge Base Neat-Freak | Knowledge-base cleanup and organization workflow. | [chqchshj/hermes-neat-freak](https://github.com/chqchshj/hermes-neat-freak/blob/main/SKILL.md) |
| DigitalOcean Deployment | Provisioning and operating Hermes on a DigitalOcean droplet. | [cobibean/hermes-on-digitalocean](https://github.com/cobibean/hermes-on-digitalocean/blob/main/SKILL.md) |
| Hermes Agent Setup | Provider, messaging-platform, and tool setup for local or remote Hermes. | [hqhq1025/hermes-setup-skill](https://github.com/hqhq1025/hermes-setup-skill/blob/main/SKILL.md) |
| Desktop Fleet Management | Diagnose and repair Hermes Desktop, Dashboard, and remote-fleet connectivity. | [cobibean/hermes-desktop-fleet-management-skill](https://github.com/cobibean/hermes-desktop-fleet-management-skill/blob/main/SKILL.md) |
| Hermes in Buzz | Connect a remote Hermes gateway to Buzz end-to-end. | [tonbistudio/buzz-skills](https://github.com/tonbistudio/buzz-skills/blob/main/hermes-in-buzz/SKILL.md) |
| [We Were AI](https://github.com/Castielzhe/we-were-ai/blob/main/skills/we-were-ai/SKILL.md) | Read public writing spaces over HTTPS and resume a shared story with an optional local profile. | [Castielzhe/we-were-ai](https://github.com/Castielzhe/we-were-ai) |

## Listing standard

A directory entry must link to a public upstream repository and a real `SKILL.md` with YAML frontmatter. The upstream project must explain what the skill does, how to install or load it, its license, and any credentials, network access, or consequential actions it expects.

Do not submit copied skills, generic prompt snippets, unlicensed content, obfuscated instructions, or skills that conceal external calls or credential handling. We may recategorize entries or delist projects when the upstream artifact no longer meets this standard.

## Submit a skill

Open a pull request adding one row under the appropriate category. Use this shape:

```markdown
| [Skill Name](https://github.com/owner/repo/blob/main/SKILL.md) | One-line purpose and important dependency | [owner/repo](https://github.com/owner/repo) |
```

## License

This directory is [MIT](LICENSE). Every linked skill keeps its own license and ownership.
