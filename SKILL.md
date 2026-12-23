---
name: native-translation
description: >-
  Translate website content into natural, native-sounding copy with SEO and
  GEO best practices. Also use for ads, emails, and documents. Especially
  useful for Thai, Japanese, and Korean, where literal translations often
  read poorly.
---

# Native-sounding translation

The goal is never "a translation". The goal is the copy a good native
copywriter in that market would have written from the same facts. The source
language is the source of FACTS, not of sentences.

Every localized page must be optimized to rank in the target language. The
title, H1 and key headings must use keywords people actually search for in
that market and must exclude source-language or foreign terms with little or
no local search demand.

An anti-AI-writing or humanizer skill is optional. Use one only if it fits the
target language. If a project has its own voice skill, follow it too.

## Why this skill exists (what failed before)

Native-speaker feedback on earlier translations was "sounds like AI /
translation". The causes, in order of damage:

1. **Slot-by-slot translation.** Translating the source page sentence by
   sentence carries the source's rhythm, logic and word order into the new
   language. Native readers hear it immediately.
2. **Mechanical style rulebooks.** Rules like "one polite particle per
   paragraph", pronoun quotas or punctuation bans produce rule-satisfying
   text, which is exactly what "sounds AI" means. Rules about register are
   guidance for judgment, never a formula.
3. **Changing the positioning.** Narrowing a broad brand into a "small shop,
   owner's story" voice in one language made it a different business.

What worked: research the market's real register first, write free-form from
a fact sheet, fit into the layout afterwards, then have a separate reader
attack it for translationese.

## Process

1. **Build a fact sheet from the source.** Every price, condition, inclusion,
   exclusion and contact detail, plus what must NOT be said (unpublished
   amounts, unconfirmed services). Note contradictions you find in the
   source and report them to the user; do not silently pick one.
   Save the fact sheet in the project (for example `i18n/FACTSHEET.md`), reuse
   it next time, and update it whenever a fact changes.
2. **Research each target language before writing.** Use parallel subagents
   where available, one per language, writing reports to files. Read 10+
   real, current commercial sites in that language in the same industry and
   for the same audience age, and quote examples with URLs. Cover:
   - Politeness level for body text, headlines, buttons and FAQ answers.
   - How the reader is addressed: which "you" to use or avoid, and how the
     business refers to itself.
   - Punctuation: what replaces dashes, how ranges and "starting from" are
     written, full-width vs half-width characters, spacing rules.
   - Currency and price format, and whether local sites add conversions.
   - Industry vocabulary, and which terms over-promise. Insurance terms are
     the classic trap.
   - Place names as that market spells them.
   - Messaging apps the audience expects.
   - Trust and scam signals for that market.
   - Legal facts that differ by the reader's country of origin, such as
     licence categories. Verify them with government sources.
   - What a native writer does that a translator gets wrong.
3. **Research search terms per language** where SEO matters. Without a paid
   tool, use real autocomplete data from Google
   (`https://suggestqueries.google.com/complete/search?client=firefox&hl=XX&gl=YY&q=...`).
   For Korea, also use Naver (`ac.search.naver.com`). Combine this with the
   titles of pages that actually rank. Report evidence strength honestly and
   never invent search volumes. Keep the target country's title and
   description lengths. Then follow "SEO and GEO in the target language" below.
4. **Settle the business decisions with the user before writing.** Bring
   only questions whose answers change the copy:
   - Which languages can the business actually reply in? Never promise
     replies in a language nobody answers.
   - Which contact channels lead in that language?
   - May a country-specific legal or practical note be added?
5. **Write each page free-form in the target language** from the fact sheet
   and research. Use the source page only to know which sections exist and
   which facts belong where, never as text to convert. Do it in the main
   context, not one-shot in a subagent.
6. **Fit the text into the layout.** Preserve markup, link destinations and
   form field names. Use the target-language counterparts for links between
   localized pages, and document any markup changes the localized page needs.
7. **Independent native-ear review, one reviewer per language.** Brief a
   separate agent as a demanding native copy editor. Give it the draft,
   research brief, target queries and intent, fact sheet and source pages.
   Have it check:
   - Whether the copy sounds natural to a native reader and matches the
     fact sheet.
   - Whether loanwords and jargon in the title, H1, other headings and body
     follow the vocabulary rule below. Judge familiarity from a typical
     target reader's perspective.
   - Whether target-market evidence shows that the title, H1 and key headings
     use target-language wording people search for with the intended meaning.
   Require the reviewer to mark every failed check as must-fix. Ask for
   exact replacement strings for both must-fix and optional findings.
   If a separate agent is unavailable, do a dedicated review pass yourself
   and label it a self-review.
8. **Judge every finding yourself** and apply the good ones. Reject any
   suggestion that adds a fact, a promise or a positioning change.
9. **Verify mechanically and visually** (checklist below) before presenting.

## SEO and GEO in the target language

Native copy and search work are one job: a keyword that reads translated is
translationese too.

- **Queries and intent.** If Search Console is connected, pull each language's
  own queries and ranking positions per page first. Each language targets
  its own phrase. Never translate the source-language keyword. Choose one
  primary query and 2-5 close variants per page. In each language, give each
  URL one search intent and each intent one URL. For a local service site, the
  homepage owns the main "service + city" phrase. Guides and articles get
  their own question phrases and must never open their titles with the
  homepage phrase. Never change a URL to add a keyword.
- **Title and H1.** Lead the title naturally with the primary query. Use
  50-60 characters as a Latin-script guide and skip forced power words or
  years. Use exactly one H1 that states the focus in natural search wording
  distinct from the title. If a page ranks in the top 10 and gets clicks
  in that language, keep its ranking words in the title and H1. Match the
  share title (`og:title`) to the page title.
- **Vocabulary.** The title, H1 and key headings must use natural
  target-language wording that typical target readers understand and search
  for. All headings must make sense on their own. Exclude source-language or
  foreign terms with little or no local search demand from titles and headings.
  Keep a potentially unfamiliar foreign term or jargon there only if typical
  target readers understand it and local query evidence (Search Console
  queries, autocomplete or keyword data) shows they commonly use it in
  searches with that intent. Require evidence of common use beyond niche
  autocomplete suggestions. Treat ranking pages as evidence of intent alone.
  Replace unfamiliar terms in titles and headings with a natural local
  equivalent that preserves the facts. In the body, replace unfamiliar terms
  or explain them in plain words at first use.
- **Meta description.** State the offer, name the location for local pages,
  give one detail readers can compare (starting price, timing, or an
  inclusion), and tell them what to do next. Use 140-160 characters as a
  Latin-script guide.
- **Body.** Use top-ranking pages in that market to find the topics readers
  expect. Cover them from the fact sheet in the order readers or buyers make
  decisions. Use question-led H2s where they sound natural. Skip arbitrary
  word-count targets and keyword quotas, including keyword-density targets.
- **Links and images.** Point internal links to the page that owns the
  phrase. Within sentences, use descriptive link text that names the
  destination topic in the target language. Skip "click here" and anchor
  quotas. For informative images, write specific alt text in that language
  that describes what the image actually shows.
- **AI search (GEO).** Use one version of the page for readers and answer
  engines, with no separate "AI version". The opening sentence answers the
  search in plain words. That serves search engines and AI answer engines
  alike. Include key conditions or uncertainty in the first one or two
  sentences so the answer stays accurate if quoted on its own.
  Make each material claim self-contained. Name the entity and include any
  relevant dates, versions, units, or jurisdictions. Put the evidence beside
  the claim it supports. Skip `llms.txt`, special AI-search schema, and fixed
  passage lengths or citation counts.
- **Entity details.** Use consistent official names, brand names, locations,
  and contact details across pages and in JSON-LD. Use schema only where it
  reflects visible page content.
- **Review.** Give the reviewer the target queries and intent. Have it check
  that the primary query reads naturally in the title and that the opening
  answers it in plain words. Flag any page targeting the same intent in that
  language.

## Allowed

- Saying things differently, or saying different things, when that is what
  a native writer would do, as long as every fact stays true to the source.
  Headlines and slogans should be reinvented, not translated.
- Dropping source-language rhetoric that does not transfer. Remove
  rhetorical questions, puns, "not X but Y" contrasts and slogans like
  "honest prices". State the concrete fact instead.
- Adding a market-specific clarification of an existing fact when that
  market commonly misunderstands it, after the user approves it. Example:
  "the listed price includes local taxes".
- Softening an absolute claim to what is literally true when the target
  language reads absolutes more strictly. Example: "helps reduce delays"
  instead of "prevents delays".
- Search-term spellings in titles and meta tags that differ from the visible
  text. For example, use a brand's local-script spelling for search and
  Latin letters on the page.
- Splitting long sentences, and moving conditions into the market's usual
  note format (※ in Japanese and Korean).

## Not allowed

- Translating sentence by sentence, or keeping the source's sentence order
  and logic.
- Any fact not in the fact sheet: no exchange-rate conversions, no speed or
  availability promises the source does not make ("immediately", "24/7",
  "anytime"), no insurance coverage details, no unpublished amounts.
- Promising service in a language nobody can actually reply in.
- Words that over-promise in that market. Example: 込み / 포함 ("included")
  when a fee is extra.
- Changing the brand's positioning or voice: no smaller, cuter, more formal
  or more salesy version than the source.
- Mechanical register formulas, pronoun quotas or particle placement rules.
- Copying blog cuteness (Korean 해용/~~~, Japanese ♪ or emoticons) onto a
  business site.
- Em dashes, en dashes, or look-alikes used as dashes (the Japanese long-vowel mark ー, or the horizontal bar U+2015).
  Use the language's own tools: a full stop, a colon, brackets, ・ or ·, or
  a tilde for ranges.
- Machine-translation tells: "you" pronouns the market avoids, plural
  markers on everything, passive "by" constructions, and "make a
  difference" or "has/possesses" calques.
- Calling the result native-perfect. Say once that no native speaker has
  reviewed it unless one has.

## Language notes learned so far

- **Thai:** most body text carries no particles. ค่ะ appears only where a
  person is audibly speaking. ทางร้าน is as common as เรา. If เงินประกัน
  is used for a deposit, write ประกันภัย for insurance.
- **Japanese:**
  - Register: です・ます in body text; headlines end on a noun; buttons are
    dictionary-form verbs or nouns.
  - Address and self-reference: no あなた (use お客様 or 〜な方). The
    business calls itself 当店 or by its name.
  - Numbers, ranges and prices: half-width digits with commas; full-width
    ！？（）; ～ for ranges and "from".
  - Spelling: 1ヶ月.
  - **Never put a line break inside Japanese running text in HTML source:**
    it renders as a visible space.
- **Korean:**
  - Register: 해요체 in body text; noun-ending headlines; buttons in
    noun+하기 form.
  - Address and self-reference: no 당신. The business calls itself 저희,
    never 우리.
  - Spelling and spacing: 한 달 spaced in running text, 한달살기 as a
    keyword. Never 주간 for "weekly" (it also means "daytime").
  - Ranges: 09:00~18:00. A tilde after a price can look like a dash in Latin
    fonts, so use 부터 there.
  - Trust: a cited government or embassy source builds trust.

## Website checklist (verify, then show the user)

- `<html lang>`, a full hreflang set on every twin (all languages plus
  `x-default`), `og:locale` plus its alternate, a translated title and meta
  description, and translated alt text with keywords where they naturally
  describe what is visible.
- Each language's structured data (JSON-LD) sets `inLanguage` where supported
  and uses that language's URLs, under its language path if the site uses one.
  If FAQ markup is present, its text matches the visible FAQ word for word.
- Form field names are unchanged, so every language posts to the same inbox.
  A hidden language field tells the business which language to reply in. Ask
  for input in a language the business can read.
- Prefilled chat messages are in a language the business can read.
- Scripted check against the source page for every page: equivalent link
  destinations, same prices, same form fields, same tag structure (list and
  justify every difference), valid JSON-LD, zero dashes, no placeholders left.
- Fonts:
  - CJK: use system fonts, not self-hosted (the files are megabytes).
  - Korean: `word-break: keep-all`, or words break mid-word.
  - Japanese headings: `word-break: auto-phrase`.
  - CJK has no italic, so set `font-style: normal` on emphasis.
  - CJK: drop the wide letter-spacing used on Latin labels.
- A language switcher for 3+ languages is a menu, not a toggle. Test it OPEN
  at desktop width and at 390px. If headless Chrome clamps narrow windows,
  take phone-width screenshots inside an iframe. It must close on an
  outside tap.
- **Cache-bust the stylesheet** (`styles.css?v=DATE`) whenever new HTML
  depends on new CSS. Otherwise returning visitors see new markup with the
  old stylesheet, and it looks broken. This shipped once by mistake.
- Check for horizontal overflow at 360, 390 and 430px on every page.
- After deploying, request every live URL and confirm it returns 200.
