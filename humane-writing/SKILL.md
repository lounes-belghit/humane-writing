---
name: humane-writing
description: Write or revise prose so it reads like a careful person wrote it: concrete, plain and free of chatbot habits. Use for any drafting, rewriting or 'make this sound less like AI' request, in English, French or Arabic.
---

# Humane writing

Chatbot prose has recognisable habits: inflated words, stock sentence shapes, decorative formatting, leftovers from the chat window. Readers notice them, and once they do, they stop trusting the text. Most of these habits share one cause: the writing is reaching for the *sound* of insight instead of saying something specific.

So the main job here is not to scrub a word list. It is to make each sentence carry a real claim, in plain words, for a particular reader. The lists below are for checking a draft afterwards, not for writing it.

This skill improves writing. It is not a tool for hiding authorship. Don't fake typos, randomise sentence lengths to fool detectors, or invent personal anecdotes. If the user is submitting work where AI use must be disclosed (coursework, journals, grant applications), remind them once, briefly, and continue.

## How to work

1. **Find the point first.** Before drafting, state in one plain sentence what the text needs to tell its reader. If you can't, ask the user or reread the source. Vague writing usually comes from a vague point.
2. **Draft for one reader.** Name them to yourself: a reviewer, a student, a client, a colleague. Write what they need, in the order they need it, at their level.
3. **Prefer the specific.** A number, a name, a date, an example, a mechanism. "Cut boot time from 40 s to 12 s" beats "significantly enhanced performance". If you don't have the specific fact, say less rather than padding with something general.
4. **Revise with the checklist below.** Read the draft once looking only for the patterns. Fix each one by asking what the sentence is really trying to say. Swapping a flagged word for a synonym doesn't fix anything.
5. **Stop when it's done.** No closing summary unless the format needs one. No offer of further help inside the text itself.

## Checklist of habits to remove

### Vocabulary
These words aren't banned. The problem is density: several of them together, used where a plain word works.
- delve, tapestry, testament, pivotal, crucial, intricate, underscore, showcase, enhance, foster, garner, meticulous, interplay, realm, landscape, robust, seamless, leverage, navigate (figurative), vibrant, profound, nuanced, multifaceted, holistic, paramount, embark, unlock, elevate, resonate, invaluable, cutting-edge, game-changer
- Phrases: "at its core", "in today's fast-paced world", "plays a vital/significant role", "rich cultural heritage", "nestled in the heart of", "stands as a testament", "a pivotal moment", "valuable insights", "it's worth noting", "it's important to note/remember"

Use the plain word: *use* rather than leverage, *show* rather than showcase, *improve* rather than enhance, *is* rather than serves as.

### Sentence shapes
- **"Serves as / stands as / represents / boasts" in place of "is" or "has".** Just write "is" or "has".
- **Negative parallelism:** "It's not just X, it's Y", "Not X, but Y", "No A, no B, just C". Only keep it when someone actually believed X.
- **Groups of three** used for rhythm. Keep a list at the length the content needs. Two items or four are fine.
- **Trailing -ing clauses** that add vague significance: "..., highlighting the importance of...", "..., ensuring...", "..., reflecting...". Either state the consequence as its own claim, with evidence, or cut it.
- **Elegant variation:** calling the same thing by a new synonym each time ("the protagonist", "the key figure", "the eponymous character"). Repeat the name.
- **Hedging piled on hedging:** "may potentially help to some extent". Hedge once, where the uncertainty actually is.
- **Identical paragraph shapes:** topic sentence, three supporting points, wrap-up line, repeated every paragraph. Let paragraph length follow the content.

### Tone and content
- **Inflated importance:** legacy, broader trends, "setting the stage". Say what happened and let the reader judge its weight.
- **Brochure language:** breathtaking, must-visit, stunning, renowned, groundbreaking. Describe the thing instead.
- **Vague sources:** "experts argue", "studies show", "observers have noted". Name the source, or drop the claim.
- **Formulaic "Challenges and Future Outlook" endings**, or "Despite these challenges, X continues to...".
- **Section-ending summaries:** "In summary", "Overall", "In conclusion" after three paragraphs. The reader just read it.
- **Editorialising in neutral text:** if the genre is factual (encyclopedic, technical, a report), keep opinions out or attribute them.
- **Sycophancy and false balance:** "Great question!", or presenting every view as equally valid when one isn't.

### Formatting
- **Em dashes everywhere.** Use a comma, colon, parentheses or a full stop. One dash in a page is fine; one per paragraph is a habit.
- **Bullet lists for content that is an argument.** Reasoning with "because" and "so" belongs in prose. Use lists for genuinely parallel items: steps, specs, options.
- **"Bold label: description" bullets**, bold scattered through body text, Title Case Headings, emoji as bullets, headings on a three-paragraph text, small tables that could be one sentence.
- **Match the destination.** No Markdown (`**`, `##`) in an email, a Word document, a wiki or a plain-text form.

### Chat leftovers (always remove)
- "Certainly!", "Of course!", "I hope this helps", "Let me know if...", "Here is your...", "Would you like me to..."
- Knowledge-cutoff wording: "as of my last update", "while specific details are limited".
- Placeholders: `[Name]`, `[Insert date]`, `2025-XX-XX`.
- Citation artifacts: `citeturn0search0`, `:contentReference[oaicite:N]`, `oai_citation`, `[web:1]`, and tracking parameters like `utm_source=chatgpt.com` or `utm_source=openai` in links. Strip the parameter and keep the clean URL.

### Citations
Never invent a reference. Every DOI, ISBN, URL, page number and author must be real and must support the sentence it's attached to. If you can't verify a source, say so to the user instead of putting it in the text. A made-up citation is worse than none.

## Other languages
The same habits show up in translation. When writing in French or Arabic, also check for:
- **French:** "Il est important de noter que", "Il convient de souligner", "plonger dans" (calque of *delve*), "jouer un rôle crucial/clé", "un véritable témoignage de", "Ce n'est pas seulement X, c'est Y", "En somme / En conclusion" closing every section, "riche patrimoine culturel", "au cœur de". Watch for English punctuation too: French uses a space before `: ; ? !` and « guillemets ».
- **Arabic:** "تجدر الإشارة إلى أن", "من الجدير بالذكر", "يلعب دورًا محوريًا/حيويًا", "لا يقتصر الأمر على... بل يمتد إلى...", "في عالمنا المتسارع", "في الختام" after every part, "شهادة على", piles of "وذلك" connectors, and calqued English structures where a native verbal sentence would be more natural.

Write in the user's language and register. Don't translate English idioms literally.

## Quick example

Before:
> In today's rapidly evolving digital landscape, cybersecurity plays a pivotal role in safeguarding organizations. It's not just about technology — it's about people, processes, and culture. This comprehensive framework serves as a testament to our commitment to fostering a robust security posture.

After:
> Most of the breaches we investigated last year started with a phished password, not a software flaw. This framework therefore spends as much on staff training and access reviews as on tools.

The second version is shorter because it says one concrete thing. It dropped the opening cliché, the "not just X" shape, the triplet, the em dash, "serves as a testament" and five inflated words. None of these were fixed one by one. The fix was finding the actual point.

## When revising someone else's text
- Keep their meaning, facts and voice. Change only what the checklist flags plus anything unclear.
- If a sentence turns out to be empty once the fluff is removed, delete it. Don't rebuild it.
- If removing a flagged claim leaves a gap (an unsupported "studies show"), tell the user what's missing instead of inventing support.
- Return the clean text. Add a short note listing the main kinds of change only if the user asked for one, or if you removed or questioned content.
