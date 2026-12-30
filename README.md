# Native Translation

Translate a message, website, ad or document into language that fits its
readers. The skill starts with the facts, drafts for the local audience,
then checks the wording and meaning separately.

## Try it

> Use native-translation for this booking message. Write in Thai for
> customers of a scooter rental shop. Keep it friendly and concise.
> “A refundable deposit is required. We’ll confirm the amount before
> you book. You’ll get it back at the end of the rental.”

Here's how a shop might say it in Thai.

> เช่ารถกับเราต้องวางเงินประกัน เราจะแจ้งยอดให้ทราบก่อนจอง
> และคืนเงินประกันให้เมื่อสิ้นสุดการเช่า

The timing matters. The amount is confirmed before booking. The source
leaves the payment date open, so the Thai does too.

## What gets checked

- **Local usage.** The writer checks how similar businesses speak to this
  audience and drafts from the facts.
- **Two blind reviews.** A reader and an editor see only the new copy and
  the audience brief. Hosts without isolated agents can run a self-review
  and disclose that limitation.
- **Accuracy.** The writer checks the edited copy against the original for
  omissions, extra promises, numbers and conditions.
- **Website content.** When relevant, the writer checks local search intent,
  titles and headings, and how the page reads in search and AI answers.

## Languages

[Dedicated guidance](SKILL.md#language-coverage) covers 16 language and
market combinations.

- **North America** · English (US)
- **East Asia** · Japanese (Japan), Korean (South Korea), Traditional
  Chinese (Taiwan), Simplified Chinese (mainland China)
- **Southeast Asia** · Thai (Thailand), Malay (Malaysia), Indonesian (Indonesia)
- **Europe** · German (Germany), French (France), Spanish (Spain),
  Italian (Italy), Dutch (Netherlands), Polish (Poland), Russian (Russia)
  and Ukrainian (Ukraine)

Other languages and regions use the general workflow with fresh local
research. A language listing describes the guidance available. Quality
still depends on the text, the model and the evidence available.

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
