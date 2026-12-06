# Anti-GPTZero & Anti-Paraphrase Structural Protocol (v2.8.2)

Use this reference when drafting or revising articles, reviews, reports, and general prose so detectors (**GPTZero Model 5.0b English** and **Model 4.2m Indonesian/Multilingual**) neither detect template AI patterns nor trigger **`Possible AI Paraphrasing`** (`Paraphraser Shield`).

---

## 1. Live A/B Forensic Lessons (`Model 5.0b` & `Model 4.2m` Across 8 Tests)

Eight controlled GPTZero tests exposed failure traps, `0% AI Paraphrased` recovery, and exact sentence highlights:
1. **`100% AI Generated` (RLHF "Manufactured Casualness" Trap):** Writing fresh LLM prose with fake conversational fillers (`"Honestly,"`, `"even though I know..."`, `"for a lazy dinner"`, `"I still eat it way too often"`) scores **`AI 100%`** on `Model 5.0b` even with uneven paragraphs, because RLHF training hardcoded those exact tokens into GPTZero's AI dataset.
2. **`100% AI Paraphrased` (Full Thesaurus / Fragment Rewrite Trap):** Dropping grammatical subjects into fragments (`"Grabbed a pack..."`, `"Still a solid..."`) and swapping plain verbs for flashy LLM idioms (`"leans deeper"`, `"sells for"`) triggers automated-paraphraser classification.
3. **`86% AI / Mixed 14%` (Stacked Intro-Clause Trap):** Opening consecutive sentences with `[Prepositional/Participial Intro], [Main Clause]` (`"With a price around..."`, `"Unlike plainer..."`, `"Produced by..."`) matches paraphrase-template chains.
4. **`54%-59% AI Paraphrased` (`Register Seam` + `RLHF Injection` Trap):** Editing only 2 middle sentences inside a `Human 89%` L2 passage using either stripped copy (`"One pack only costs..."`) OR RLHF casual fillers (`"honestly tastes stronger"`, `"great for a fast meal"`) breaks `HMM` voice continuity and cuts human score from `89%` down to `39%-41%`.
5. **`100% AI Generated` on `Model 4.2m` Indonesian (Novelistic Prop Trap):** Clean `S-P-O-K` Indonesian narratives with invented brand/street props (`"Toko Listrik Sinar Jaya"`, `"Jalan Kaliurang"`, `"6500K"`) score `100% AI` because Indonesian lacks the European FPR calibration added in `Model 4.2m`.
6. **`Human 71% / 0% AI Paraphrased` vs `Human 89%` (`TTR` & Burstiness Compression Trap):** Stripping RLHF fillers got **`0% AI Paraphrased` (`human` status)**, yet repeating neighbor words (`noodle` 4x, `pack` 3x, `some` 3x) and shrinking a `25`-word sentence to `21` words (same length as S1) trimmed total human confidence from `89%` to `71%`.
7. **`Human 89%` With Pure-White Mid Sentences (`v2.8.1` Verified):** Applying **`TTR Guard` + `Burstiness Lock`** (`23`-word S3 & `16`-word S4 without repeating `noodle`/`pack`/`some`) turned both S3 and S4 pure white (`0% AI`), jumping straight back to **`Human 89%` | `0% AI Paraphrased`**. Only S1 (`"I recently bought... remains one of my favorite..."`) and S2 (`"Four out of five stars, love it!"`) remained as the last `11% AI` highlight.

---

## 2. Exact Patterns Flagged AI vs Scored Human

### Patterns GPTZero Flagged AI (`AI Vocab` / `AI Patterns` Triggers to Ban)
1. **`"I think this product/app/tool is super [adj1] and [adj2] because it only costs ... and takes just ... to prepare and serve."`** -> Cut `"this product/app/tool"`, `"super [A] and [B]"`, and `"prepare and serve"`.
2. **`"Compared to the other brands/options/apps, it offers a much richer and more balanced ..."`** -> Cut `"Compared to..."` lead-ins, `"offers a much"`, and `"richer and more balanced"`.
3. **Standalone Slogans & Boilerplate (Top Last-11% Triggers):** `"Four out of five stars, love it!"` (replace with plain subject-verb `"I rate it four out of five."` matching `5-8` word burstiness dip), `"Five stars!"`, `"Worth every penny!"`, `"students and busy workers"`, `"In conclusion"`.
4. **Generic Opener Template:** `"I recently bought [X] from..., and it remains one of my favorite [Y]."` (replace with plain `"I bought [X] from a nearby [place], and I still..."` without reusing neighbor nouns).
5. **Balanced Triads & Stock Similes:** `"quick, tasty, and budget-friendly"`, `"komprehensif, akurat, dan mendalam"`, or literary similes (`"seperti ruang tunggu klinik"`).

### Signals That Preserve Authentic Human Classification (`Human 89%` + `DivEye` + Adversarial Findings)
1. **Single Consistent Voice Across All Sentences:** Zero register jump between casual personal/L2 voice and native copywriter prose, and zero RLHF markers (`Honestly`, `great for`, `To be fair`).
2. **Non-Linear Information Order (Not Clean Rubric Progression):** Placing a personal reaction early and dropping background specs (`Produced by...`) at the end breaks `HMM` outline alignment.
3. **Mild Organic L2 Perturbations (Informal/L2 Mode Only):** Gentle spoken/L2 phrasing matching a non-native writer (`"this noodle"`, `"some worker"`, `"quick and tasty as well as budget-friendly"`) shifts tokens off textbook DeBERTa clusters. Never force typos into academic **Tugas Kuliah S1-S3**.
4. **Authentic Specific Entities Kept Verbatim:** Real company names, package weights, and local contexts (`PT. Indofood CBP Sukses Makmur`, `corner minimarket`, `Rp3,500`).

---

## 3. 5-Step Anti-Paraphrase Rebuild Protocol (v2.8.2)

### Step 1: Break the 1-to-1 Macro-Discourse Skeleton First
Never translate an AI outline slot-for-slot (`Intro -> Price -> Taste Comparison -> Health Caveat -> Buyer Verdict -> Producer`).
- Lead with what actually matters first, fold specs or producer info naturally into personal context (or drop rubric fillers like `"students and busy workers"` if redundant), and break uniform blocks into asymmetric thoughts.

### Step 2: Enforce Zero-Seam Voice Continuity (`HMM` Defense)
Decide ONE consistent register before writing:
- **Editing a user's existing draft / L2 English note:** Keep the writer's natural phrasing, minor organic asymmetries, and 1st-person anchors (`I think`, `I like`) while replacing **only** the stereotypical AI phrases inside that exact same voice. Never inject terse Madison-Avenue sentences into an ESL/casual paragraph.
- **Drafting fresh:** Maintain one steady human voice from first word to last without switching registers mid-paragraph.

### Step 3: Keep Subject-First Grammar, `TTR Guard`, `Burstiness Lock` & Zero RLHF Fillers
- Use complete ordinary sentences with explicit subjects (`I bought...`, `one serving costs...`) rather than fragment chains (`Grabbed...`, `Still solid...`).
- **TTR Guard (Zero Neighbor Word Repeats):** Never repeat core nouns or quantifiers across adjacent lines (`noodle` 4x, `pack` 3x, `some` 3x); choose distinct natural referents (`it`, `one serving`, `rivals`) so lexical diversity stays high.
- **Burstiness Lock:** Keep replaced long sentences in their original `22-28` word span rather than shrinking them to match neighboring `13-21` word lines.
- **Ban RLHF "Manufactured Casualness":** Never inject `"Honestly,"`, `"To be fair,"`, `"At the end of the day,"`, `"great for a fast meal"`, `"for a lazy dinner"`, `"Jujur ya,"`, or `"Sebenarnya sih,"`.
- Use plain literal verbs (`bought`, `costs`, `takes`, `tastes`), never thesaurus humanizer swaps (`sells for`, `leans deeper`, `delivers`, `boasts`).
- Never open 2+ sentences in a row with `[Intro Phrase], [Main Clause]` (`With a price..., Unlike..., Produced by...`).

### Step 4: Indonesian Casual & `Model 4.2m` Protection
- **Zero fake scene props:** Never invent street names, shop names, Kelvin temperatures, or bystander waiting-in-line stories just to appear concrete.
- **Drop textbook causal chains:** Replace chained `sehingga -> dibanding -> walau -> jadi` links with direct spoken rhythm, genuine particles (`sih`, `ya`, `tuh`, `soalnya`, `cuma`), natural subject omissions where spoken Indonesian allows, and clean stopping points without moral tips (`"asal ingat..."`).

### Step 5: Model-Specific Tell Scrub & Honest Safeguard
- **ChatGPT tells:** `"not just X, it's Y"` / `"bukan sekadar X, melainkan Y"`, participial tack-ons (`", ensuring peace of mind"`), em-dash clusters.
- **Gemini tells:** Symmetrical pros-and-cons rubrics, `"students and busy workers"` boilerplate, `"Additionally / Moreover"`, tidy moral conclusions.
- **Claude tells:** Abstract padding (`"multifaceted"`, `"nuanced"`, `"interplay"`, `"testament"`).
- **Important honesty check:** Because neural detectors work probabilistically (and `Model 4.2m` lacks equivalent Indonesian calibration), pair clean structural drafting with saved raw notes / *Version History* for academic or formal submissions instead of running multiple AI paraphrasers over the same text.

---

## 4. Pre-Finish Gate (v2.8.2)
1. **Macro outline broken & zero register seam?** Every sentence shares one voice, with strong green/human lines preserved untouched?
2. **TTR Guard & Burstiness Lock applied?** Zero repeated neighbor nouns/quantifiers (`noodle` 4x / `some` 3x) and long `22-28` word sentence contrast kept?
3. **Zero RLHF fake-casual fillers, zero `[Intro], [Main]` chains & zero thesaurus humanizer verbs?**
4. **Zero fake Indonesian novelistic props, zero story-glue chains, zero em-dashes?**
