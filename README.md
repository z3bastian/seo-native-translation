# Native-sounding website translation for SEO and GEO

`native-translation` is an AI agent skill for translating website content into
natural, native-sounding copy in the target language instead of translating
word for word. It preserves the source facts, researches how native writers
address the audience, and follows SEO and GEO (AI search) best practices. It
also supports ads, emails, and documents.

Literal translations often carry over the source language's word order, rhythm,
and level of formality. That can make copy sound stiff in languages such as
Thai, Japanese, and Korean even when the meaning is accurate.

## Install and use

Clone or download the `seo-native-translation` repo. Create a folder named
`native-translation` in your agent's skills directory and copy
[`SKILL.md`](SKILL.md) into it.

- **Claude Code** uses `.claude/skills/` in the project or `~/.claude/skills/`
  for all your local projects.
- **Codex** scans `.agents/skills/` from the working directory up to the
  repository root. For personal installs, use `~/.agents/skills/`.
  Codex also loads the legacy `$CODEX_HOME/skills/` path, which defaults to
  `~/.codex/skills/`.
- **Other agents** can read `SKILL.md` directly. Attach the file or paste its
  contents into the conversation.

Ask the agent to use `native-translation` and give it the source material, the
target language and market, and any tone or layout requirements.
