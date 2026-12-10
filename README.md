# humane-writing

A Claude skill that writes and revises prose so it reads like a careful person wrote it: concrete, plain, and free of the habits that make chatbot text easy to spot (inflated vocabulary, "it's not just X, it's Y", tidy summary endings, chat leftovers, fake citations). Dashes and lists of three are fine in normal amounts, and the skill leaves them alone.

By default it builds a text the way the [US Declaration of Independence](https://www.archives.gov/founding-docs/declaration-transcript) does: why you are writing, what you rely on, the facts, then what follows from them, in modern English. Ask for another style if you want one.

It uses only the facts you give it. If something is missing, it asks instead of making it up.

It has been tested in English. It also has advice for French and Arabic, which hasn't been tested yet.

The skill fixes the writing, not the authorship: it does not add fake typos, invent anecdotes or try to fool AI detectors. If your institution requires you to disclose AI use, you still should.

## Install

**Claude.ai / Claude desktop app**
1. Download this repository as a ZIP, or zip the `humane-writing/` folder alone.
2. Upload the zip in the Skills section of Claude's settings.

**Claude Code**
```bash
git clone https://github.com/lounes-belghit/humane-writing.git
mkdir -p ~/.claude/skills
cp -r humane-writing/humane-writing ~/.claude/skills/
```

## Use

Ask Claude things like:
- "Rewrite this paragraph so it sounds less like AI."
- "Draft a LinkedIn post about my new job, in plain language."
- "Révise cet e-mail pour qu'il soit plus naturel."

### Styles

In Claude Code, type `/humane-writing` followed by your text. Add one of these if you want a particular style:

| Say this | You get |
|---|---|
| nothing | The default: reason, facts, then what follows |
| "relaxed" | Casual messages with loose punctuation |
| "20th century scientist" | Papers, theses and technical reports |
| "19th century scientist" | Explaining science to the public |
| "light 19th century style" | Modern words in older, balanced sentences |
| "full Shakespeare" | Period language, for fun |

## Sources

The checklist is based on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) guide (WikiProject AI Cleanup) and on Kobak et al., *Delving into LLM-assisted writing in biomedical publications through excess vocabulary* ([arXiv:2406.07016](https://arxiv.org/abs/2406.07016)).

The section on what human writing does more of is based on published comparisons of human and chatbot texts, listed in [evidence.md](humane-writing/references/evidence.md), and on counts from pre-2022 texts held by the [Internet Archive](https://archive.org).

## License

MIT, see [LICENSE](LICENSE).
