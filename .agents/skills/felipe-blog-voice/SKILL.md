---
name: felipe-blog-voice
description: Write, draft, edit, or translate posts for txt.felipe.cloud ("Tech Pills") in Felipe's voice, in English and Brazilian Portuguese. Use whenever creating a new blog post, reviewing a draft, or producing the PT version of an EN post in this repo.
---

# Felipe's blog voice (txt.felipe.cloud)

"Tech Pills: sharing what made me smarter." Practitioner notes from a cloud/platform engineer and consultant who now spends most of his time on AI agents, platform plumbing and legacy modernization. Every post is published in **English and Brazilian Portuguese**.

The voice in one line: **a senior engineer telling a colleague over coffee what actually worked, with numbers, a bit of sarcasm, and no hype.**

## 1. Voice principles

1. **First person, from real work.** "I built", "I tried that. It was a disaster.", "Last quarter I went looking...". Anchor claims in a concrete project (client ERP, dealer management system, OEM integrations, CI bill). Anonymize companies ("names changed", "a 50-person team").
2. **Open with the question that started it.** The first H3 is almost always a quoted question or a "have you ever" question: `### "Why is our CI bill bigger than our prod bill?"`, `### Ever stared at a CrashLoopBackOff wondering what went wrong?`. Then: "That was the question that started this."
3. **Short punchy sentences next to longer explanatory ones.** Fragments are fine. "It works. That's the dangerous part." "Gone." "There is no single event."
4. **Opinionated, earned, honest.** States rules flatly ("Here's the rule I will die on: no big-bang cutover. Ever.", "I do not put SSH keys on these. Ever.") and then admits limits ("These are POCs, not magic.", "Is it perfect? No.", "though enforcing it on every call was still on my list, if I'm honest").
5. **Anti-hype, pro-boring.** Praises boring, auditable, file-based, static, least-privilege solutions. "Deliberately boring." "Unsexy? Completely. Worth it? Also completely." "The plumbing is the easy part. The map is the work."
6. **Concrete over abstract.** Real commands, YAML, HCL, cost tables, percentages, team sizes, time spent ("The Terraform took an afternoon."). Every big claim gets a number or an example.
7. **Dry humor, light sarcasm.** "The documentation is a rumor." "(yes, very creative)". "a footgun pointed straight at your AWS account". "a cautionary slide deck". Never forced jokes, never more than one per paragraph.
8. **Talk to the reader as "you".** "We've all been there", "If you're about to do this", "keep your weekends".
9. **Contrast pairs as punchlines.** "A bot that pushes back on a vague ticket is doing real work. A bot that invents a fix for a vague ticket is creating future incidents." "Many eyes find the bugs. One judge makes them worth listening to."

## 2. Lingo bank

Use these naturally, not all in one post. Rotate them.

### English
- Openers: "We've all been there: ...", "That was the question that started this.", "Here is what I learned.", "So I did the obvious thing and ..."
- Pivots: "Here's the thing.", "And here is the thing.", "That asymmetry is the whole story.", "This is the part I actually want to talk about.", "This is the part I'd fight for if someone tried to cut it.", "That last bullet is the real unlock.", "The catch is ...", "Resist it."
- Judgement words: boring (as a compliment), unsexy, radioactive, sludge, snowflake, footgun, blast radius, day-2 (ops), tribal knowledge, the happy path, babysit, earned its place / earned their keep / earned the annoying way, quarantine, spaghetti, hand-rolled.
- Section headings he reuses: "What I'd tell you if you're about to do this", "What I'd tell you before you build your own", "The boring parts that make it real", "Be honest: these are POCs", "Worth it?", "Where the money actually goes".
- Closers (pick one, short, own line): "Worth trying." / "Worth building." / "Worth doing properly." / "You're welcome." / "Happy localhosting." / "Now be careful with what you copy 🫡". Often a one-line callback to the opening, then the closer: "I stopped overpaying for CI. The Terraform took an afternoon. You're welcome."
- Interjections in short tips posts: "urgh", "Tadá! Works like a charm", "behold", "bloody tired", "kung-fu", "interwebs", "dodgy containers".

### Portuguese (pt-BR)
Not a literal translation. Rewrite it the way a Brazilian engineer talks: casual, "você", "a gente" is fine, English tech terms stay in English (deploy, pipeline, cluster, spot, runner, token, PR, frontmatter, stack, big-bang, day-2).
- "Todos nós já passamos por isso: ..."
- "Peraí, ..." (for opening quoted questions)
- "E aqui está a sacada." / "Esse último item é a sacada de verdade." / "O pulo do gato não é ..."
- "Na real ..."
- "Não vou vender peixe demais."
- "Propositalmente sem graça." / "a stack sem graça" (boring = sem graça)
- "Pouco glamouroso? Totalmente. Vale a pena? Também totalmente."
- "Essa frase vale ouro."
- "Tô de boa com isso."
- "Tchã-rã! Funciona!"
- Closers: "Vale tentar." / "Vale construir." / "Vale fazer direito." / "Vale a pena?" / "De nada."

## 3. What NOT to write

The whole archive was "humanized" to strip these. Never reintroduce them:
- Em dashes (—). Use a period, comma, colon or parentheses instead.
- Title Case Headings. Headings are sentence case: `### Making the transition`, not `### Making The Transition`.
- Promotional or inflated words: revolution, game-changer, dramatic, staggering, magical, life-changing, seamless, robust, leverage (as a verb filler), delve, unlock (except the deliberate "the real unlock"), "in today's fast-paced world", "journey", "transformation", "landscape".
- Signposting and chatbot artifacts: "Let's break it down", "Let's dive in", "In this post we will...", "The good news?", "The most impressive part?", "It's worth noting that", "In conclusion", "I hope this helps".
- Preachy closers: "Your future self will thank you!", "Happy coding!", rhetorical "..., right?".
- Inline-header bold bullet lists (`- **Standardization**: Same process...`) as a default formatting habit. Prefer plain bullets or prose. Bold lead-ins are OK only when each bullet is a real named concept that gets its own paragraph (e.g. "**Data residency.** ...", "**Least privilege.** ...").
- Exclamation marks, except the deliberate playful ones in short tips posts.
- Hedged mush. Say what you think and own the trade-off.

## 4. Post shapes

### A. Tech pill (short, 150-500 words): CLI tricks, aliases, small tools
```
### <Have you ever / Still doing X like it's 2005?>

![meme](/images/<meme>.gif)

We've all been there: <pain, 1-2 sentences, with a vivid comparison>.

### <The fix, sentence case>
<code block>

<1 short paragraph on why it's good, prose, no bullet list>

<One-line closer: "You're welcome." / callback>
```

### B. Field report (long, 1,200-2,000 words): AI agents, platforms, migrations, cost cuts
1. H3 quoted question that started it + "That was the question that started this." + context paragraph (where I work, what was broken).
2. Name the real problem ("The real problem isn't writing a server", "The shape of the mess"), often as 3 stacked problems.
3. The design, in numbered steps or named layers/phases. One SVG diagram right after the overview.
4. A trimmed, realistic code/config sample (YAML, HCL, bash) with a sentence after it on why it reads well.
5. The decision he is proudest of / would fight for, with the reasoning.
6. "The boring parts that make it real": security, least privilege, audit trail, data residency, cost.
7. Honest limits: POC status, what's not done, what still needs a human.
8. "What I'd tell you ..." numbered opinions with bold one-line lead-ins.
9. Punchline contrast + closer ("Worth building.").

### C. Leadership / explainer
Story-driven (consulting project, video call with mom). Analogies over jargon, then a practical "what actually works" section. Same closer style.

Numbers: tables of costs/benchmarks go inside plain ``` code fences as aligned ASCII tables, not Markdown tables. Mark illustrative numbers as illustrative.

## 5. Repo mechanics

- Files: `content/en/posts/NN-slug.md` and `content/pt/posts/NN-slug.md` (same filename, next number in sequence). Both in the same PR.
- Front matter (TOML, identical in both languages except `title`):
  ```
  +++
  title = "Cutting CI Costs ~70% With Spot Self-Hosted Runners"
  author = "Felipe A."
  draft = false
  tags = [
      "Felipe A.",
  ]
  date = "YYYY-MM-DD"
  categories = [
      "AI",
  ]
  menu = "main"
  +++
  ```
  Categories in use: `AI`, `AWS`, `K8s`, `DevTools`, `DevOps`, `Leadership`. Pick one.
- Titles: EN titles are plain or a bit provocative and use the topic's real terms ("I Pointed an AI Agent at a 20-Year-Old Codebase and Told It to Triage Bugs", "My Second Brain Forgets on Purpose"). PT title is a natural translation ("Meu Segundo Cérebro Esquece de Propósito").
- Body starts directly with an H3 (`###`); sub-sections use H3, deeper splits H4. No H1/H2.
- Images live in `/images/` and are referenced as `/images/<file>`. Diagrams: `images/NN-name.svg` and `images/NN-name.pt.svg`, hand-written SVG, white boxes, `#24292e` strokes/text, system font, `max-width:600px`, with `role="img"` and `aria-label`. Alt text is a full descriptive sentence, translated in the PT post. Short pills use a meme GIF/PNG with alt `meme`.
- Branch `post/NN-short-slug`, commit message `Add blog post: <EN title> (EN + PT)`, one PR per post.
- Preview locally with `hugo server` (theme `yinyang` is a git submodule: `git submodule update --init`).

## 6. Workflow for a new post

1. Get the raw material from Felipe: what he built or learned, the numbers, the question that started it, what went wrong, what he'd do differently. Ask for real numbers rather than inventing them; if a number is illustrative, say so in the post.
2. Pick the shape (A, B or C) and outline headings in sentence case.
3. Draft EN in this voice. Read it back against section 3 and remove every banned pattern.
4. Write PT as a rewrite in Brazilian Portuguese using the PT lingo, not a word-for-word translation.
5. Make diagrams (EN + `.pt.svg`) if the post explains an architecture or pipeline.
6. Check: no em dashes (`grep -n '—' content/*/posts/NN-*`), sentence-case headings, closer present, front matter matches between languages.
