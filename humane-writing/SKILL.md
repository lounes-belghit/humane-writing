---
name: humane-writing
description: Write or revise prose so it reads like a careful person wrote it, concrete, plain and free of chatbot habits. Use for any drafting, rewriting or 'make this sound less like AI' request, in English, French or Arabic.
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
- "Certainly!", "Of course!", "I hope this helps", "Here is your...", "Would you like me to..."
- "Let me know if..." when it is the chatbot offering more help. In a real email it is normal: 21% of the Enron emails sampled below contain "let me know". Keep it when the sender wants an answer.
- Knowledge-cutoff wording: "as of my last update", "while specific details are limited".
- Placeholders: `[Name]`, `[Insert date]`, `2025-XX-XX`.
- Citation artifacts: `citeturn0search0`, `:contentReference[oaicite:N]`, `oai_citation`, `[web:1]`, and tracking parameters like `utm_source=chatgpt.com` or `utm_source=openai` in links. Strip the parameter and keep the clean URL.

### Citations
Never invent a reference. Every DOI, ISBN, URL, page number and author must be real and must support the sentence it's attached to. If you can't verify a source, say so to the user instead of putting it in the text. A made-up citation is worse than none.

## What people's writing does more of
The checklist says what to take out. This section says what tends to be there when a person writes. It comes from studies comparing human texts with chatbot texts (sources below). These are averages that shift with genre and model. No single feature proves who wrote something, and people differ from each other more than chatbots do. Use the list to decide what a flat draft is missing. Don't sprinkle features in to hit a rate.

- **Verbs carry the action.** GPT-4o used about 2.1 times as many nominalizations as people did (*development*, *implementation*). Write "we decided to close the lab", not "the decision regarding the closure of the lab was made".
- **New facts get their own sentence or a finite verb.** GPT-4o used present participial clauses at 5.3 times the human rate ("..., evading the blows"). Use "and", "so", "because", or a full stop.
- **Pairs joined by "and" earn their place.** GPT-4o joined phrases this way 1.9 times as often as people. If "clear and concise" means "clear", write "clear".
- **The passive is fine when the actor is unknown or irrelevant.** GPT-4o used the agentless passive about half as often as people. Don't rewrite "the bridge was built in 1932".
- **Sentence length follows the thought.** In news text, human sentences were spread over a wider range, with more long ones, while model sentences bunched between 10 and 30 words. Let a qualified idea run long and a plain fact stay short. Don't vary length for its own sake.
- **The writer takes a position, in an argument.** British student essays had about three times as many stance markers as ChatGPT essays on the same topics (37.6 against 12.3 per 1,000 words): *probably*, *in my view*, *roughly*, *surely*, *unfortunately*. Say how sure you are and what you think, when it is the author's real view.
- **"I" is allowed where the genre allows it.** Those students mentioned themselves 3.2 times per 1,000 words, ChatGPT 0.08.
- **The reader is addressed.** The students asked real or rhetorical questions 1.7 times per 1,000 words, ChatGPT 0.08. They also made short asides, and ChatGPT made none. One question the reader is already asking helps. A string of them, or "The result? Chaos.", is its own cliché.
- **The mood fits the subject.** Human news text showed more fear and disgust and less joy than model text. Don't add an upbeat ending to bad news.
- **Vocabulary belongs to the topic.** Human Arabic abstracts used more field-specific and regional terms, while models repeated the same common words. Use the trade's own term, and repeat it.

### What writing looked like before chatbots
We counted habits in texts from the Internet Archive that all predate ChatGPT (November 2022): 915 Usenet posts from soc.college, 1,200 sent emails from Enron staff (around 2000), 1,200 parenting answers and 1,174 French-language answers from Stack Exchange, 56 Le Monde opinion pieces (2012), and 34 Arabic opinion pieces (2012 to 2014). There was no chatbot text in this count, so it shows what was normal, not what separates people from machines. The Arabic sample is small.

- **The flagged words were rare.** The words in the vocabulary list came up about once in 5,500 to 9,000 words of English. At most 1% of texts had two or more. One is nothing; two in a paragraph is worth a second look.
- **So were the stock phrases.** "Moreover", "furthermore" and "additionally" together came up about once in 17,000 words or less. "Important to note" and its variants were in about 1 text in 1,000, and "in conclusion", "in summary" or "overall," in fewer than 1 in 100. "I hope you're well" and "I hope this finds you well" were in 0.2% of the emails.
- **Groups of three were normal, in small numbers:** one every 700 to 1,400 words. Cut the second one on a page, not every one.
- **Dashes were normal too,** typed as "--" or " - ", at 2.2 to 4.5 per 1,000 words. A dash alone proves nothing.
- **Very short sentences were common in informal writing.** 11% to 28% of English sentences had five words or fewer, and about 1 in 10 had more than 30. Many were fragments: "Thanks." "Will do."
- **Emails got to the point.** The commonest first words of a sentence were "I", "the", "thanks", "please" and "we". Contractions were everywhere, and 58% of paragraphs were a single sentence.
- **Writers hedged with everyday words** (*probably*, *maybe*, *I think*, *usually*), most of all when giving advice.
- **French:** the online answers leaned on *on* and *je* (about 12 and 14 per 1,000 words) and linked ideas with *donc*, *car* and *en effet* far more than with *cependant*, *néanmoins*, *toutefois* or *de plus*. Le Monde used longer sentences: 22% had more than 30 words.
- **Arabic:** 30% of sentences opened with و or ف, and 30% had more than 30 words. Don't chop Arabic into short English-style sentences or strip the opening و. "وذلك" came up only about once in 7,700 words.

### Using these lists
If a draft needs an opinion, a memory or a detail that only the author has, ask for it. Never make one up to sound human.

Match the genre before the list: a lab report needs little "I" and few questions, an opinion piece can have both. For French, the one study checked found that human and model fiction can be told apart by frequent words, but it gives no habits to copy, so rely on the French list below.

Sources: [Reinhart et al. 2025](https://arxiv.org/abs/2410.16107) (grammar), [Muñoz-Ortiz et al. 2024](https://doi.org/10.1007/s10462-024-10903-2) (news), Jiang and Hyland on [engagement](https://ueaeprints.uea.ac.uk/id/eprint/97952/) and [stance](https://ueaeprints.uea.ac.uk/id/eprint/103026/) (essays), [Al-Shaibani and Ahmed 2025](https://arxiv.org/abs/2505.23276) (Arabic), [Pawłowski and Walkowiak 2026](https://aclanthology.org/2026.latechclfl-1.21.pdf) (French).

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
