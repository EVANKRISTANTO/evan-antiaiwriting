# Anti-GPTZero & Anti-Paraphrase Structural Protocol

Use this reference when rewriting **AI-generated drafts (ChatGPT, Gemini, Claude)** OR **paraphrased drafts** across articles, reviews, reports, and general prose so detectors cannot flag 1-to-1 paraphrasing or low-perplexity scaffolding.

---

## Why Surface Synonym Swaps Always Fail (`99% AI Paraphrase`)

External detectors like GPTZero evaluate two orthogonal layers:
1. **Perplexity (Word & Collocation Naturalness):** Literal translations (*translationese*) and textbook phrasing (`"I recently bought..."`, `"this product is super convenient and affordable"`, `"memiliki kandungan natrium"`) remain low-perplexity or signal shallow paraphrasing.
2. **Burstiness & Discourse Skeleton:** Replacing words sentence-for-sentence keeps the exact sentence count, discourse progression (`Hook -> Specs -> Comparison A -> Comparison B -> Balanced Caveat -> Audience Recommendation -> Mic-Drop`), and symmetrical binary modifiers (`convenient and affordable`, `richer and more balanced`, `prepare and serve`).

---

## 5-Step Structural Rewrite Recipe (Apply Every Step)

### Step 1: Break 1-to-1 Sentence Mapping
Never convert 8 AI sentences into 8 rewritten sentences in the same spots.
- **Merge** 2 short factual sentences into 1 natural complex sentence (`I grabbed a pack last night, and cooking it only took three minutes.`).
- **Split** overloaded AI compound-complex sentences into 1 direct statement followed by 1 brief follow-up comment.
- **Trim** standalone mic-drop closers (`"Four stars!"`, `"Four out of five stars, love it!"`, `"Empat bintang!"`, `"Game changer!"`) into normal grounded prose or drop them.

### Step 2: Reorder Discourse Non-Linearly (Without Breaking Links)
Shift self-contained middle ideas around so the paragraph stops mirroring LLM outline templates:
- Put a practical tip or real limitation *before* the brand comparison.
- Lead with what stood out in actual use rather than `"I recently bought X because I needed Y"`.
- **Safety check:** Never move a sentence starting with a dependent connector (`However`, `Selain itu`, `As a result`, `Ini`, `Hal tersebut`) away from what it refers to.

### Step 3: Kill Translationese & Generic Template Shells
Replace stiff literal calques and generic item framing across **any topic** (tech, apps, skincare, travel, finance, food):

| Template / Calque to Eliminate (EN / ID) | Natural Replacement Strategy |
|---|---|
| `I recently bought...` / `Baru-baru ini saya membeli...` | Use concrete casual time or jump straight to using it (`Yesterday I picked up...` / `Kemarin sempat beli...`). |
| `toko serba ada` / `convenience store` | Name the real type naturally (`minimarket dekat rumah`, `warung terdekat`, `corner shop`). |
| `this product/app/tool is super [A] and [B]` / `produk ini sangat [A] dan [B]` | Talk directly about the item (`it` / item name) and pick **one** concrete upside instead of paired buzzwords. |
| `Compared to the other brands/apps, it offers...` / `Dibandingkan merek lain, produk ini menawarkan...` | Compare casually without press-release verbs (`Next to similar picks...`, `Kalau disandingkan dengan opsi lain...`). |
| `ideal for students or busy workers who want...` / `cocok bagi pelajar atau pekerja sibuk yang menginginkan...` | State the situation you actually use it in (`handy when you are tight on time`, `pas buat lagi dikejar waktu`). |
| `memasaknya hanya membutuhkan waktu` / `memiliki kandungan natrium` | Use plain action verbs and everyday nouns (`masaknya cuma`, `garamnya lumayan tinggi`). |

### Step 4: Eliminate Model-Specific LLM Fingerprints
- **ChatGPT tells:** `"not just X, it's Y"` / `"bukan sekadar X, melainkan Y"`, participial tack-ons (`", ensuring peace of mind"`, `", highlighting its commitment..."`, `", sehingga memberikan dampak positif"`), em-dash clusters, rating exclamations (`"Four stars!"`), and symmetrical 3-item lists (`A, B, and C`).
- **Gemini tells:** Balanced forced pros-and-cons symmetry (`"Although it works well, one drawback is..."`), formulaic demographic recommendations (`"students and busy professionals"`), repeated `"Additionally / Moreover / Furthermore"` starters, and paired buzzword adjectives (`"fast and reliable"`, `"convenient and affordable"`, `"praktis dan terjangkau"`).
- **Claude tells:** Excessive nuanced qualifiers (`"multifaceted"`, `"nuanced"`, `"interplay"`, `"it is worth noting"`, `"delicate balance"`), gentle editorial hedging (`"arguably"`, `"tends to underscore"`), and neat philosophical closing reflections.

### Step 5: Add Authentic Rhythm Texture (Zero Fake Facts)
- In **non-academic** writing, vary punctuation naturally: turn 1-2 secondary clauses into an understated parenthetical aside `(mostly because...)` / `(soalnya...)` or use natural English contractions (`it's`, `doesn't`, `I'd`).
- Break flat consecutive period sentences (`15-22 words` in a row) so short punchy remarks (`5-9 words`) alternate with fuller explanations (`18-26 words`).
- If the user provides **1 real personal experience or reaction** (e.g. when they used it, what annoyed them, a real caveat), anchor the opening or middle paragraph with it. If not supplied, keep strictly to source facts and never invent metrics or fake anecdotes.

---

## Pre-Finish Check for Paraphrased / Rewritten Prose
1. **Different sentence count & flow:** Did I merge/split/reorder instead of outputting 1-to-1 sentences?
2. **Zero paired symmetry traps:** Did I cut pairs like `"convenient and affordable"`, `"prepare and serve"`, `"komprehensif dan mendalam"`?
3. **Zero translationese or generic wrappers:** Did I remove `"this product"`, `"produk ini"`, `"toko serba ada"`, `"baru-baru ini saya"`?
4. **Zero em-dashes:** Only commas, parentheses, colons, or clean periods used?
