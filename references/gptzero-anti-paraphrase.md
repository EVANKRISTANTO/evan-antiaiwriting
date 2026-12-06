# Anti-GPTZero & Anti-Paraphrase Structural Protocol (v2.8.0)

Use this reference when drafting or revising articles, reviews, reports, and general prose so detectors (**GPTZero Model 5.0b English** and **Model 4.2m Indonesian/Multilingual**) neither detect template AI patterns nor trigger **`Possible AI Paraphrasing`** (`Paraphraser Shield`).

---

## 1. Live A/B Forensic Lessons (`Model 5.0b` & `Model 4.2m` Across 6 Tests)

Six controlled GPTZero tests exposed every major cause of failure:
1. **`100% AI Generated` (RLHF "Manufactured Casualness" Trap):** Writing fresh LLM prose with fake conversational fillers (`"Honestly,"`, `"even though I know..."`, `"for a lazy dinner"`, `"I still eat it way too often"`) scores **`AI 100%`** on `Model 5.0b` even with uneven paragraphs, because RLHF training hardcoded those exact tokens into GPTZero's AI dataset.
2. **`100% AI Paraphrased` (Full Thesaurus / Fragment Rewrite Trap):** Dropping grammatical subjects into fragments (`"Grabbed a pack..."`, `"Still a solid..."`) and swapping plain verbs for flashy LLM idioms (`"leans deeper"`, `"sells for"`) triggers automated-paraphraser classification.
3. **`86% AI / Mixed 14%` (Stacked Intro-Clause Trap):** Opening consecutive sentences with `[Prepositional/Participial Intro], [Main Clause]` (`"With a price around..."`, `"Unlike plainer..."`, `"Produced by..."`) matches paraphrase-template chains.
4. **`54%-59% AI Paraphrased` (`Register Seam` + `RLHF Injection` Trap):** Editing only 2 middle sentences inside a `Human 89%` L2 passage using either stripped copy (`"One pack only costs..."`) OR RLHF casual fillers (`"honestly tastes stronger"`, `"great for a fast meal"`) breaks `HMM` voice continuity and cuts human score from `89%` down to `39%-41%`.
5. **`100% AI Generated` on `Model 4.2m` Indonesian (Novelistic Prop Trap):** Clean `S-P-O-K` Indonesian narratives with invented brand/street props (`"Toko Listrik Sinar Jaya"`, `"Jalan Kaliurang"`, `"6500K"`) score `100% AI` because Indonesian lacks the European FPR calibration added in `Model 4.2m`.

---

## 2. Exact Patterns Flagged AI vs Scored Human

### Patterns GPTZero Flagged AI (`AI Vocab` / `AI Patterns` Triggers to Ban)
1. **`"I think this product/app/tool is super [adj1] and [adj2] because it only costs ... and takes just ... to prepare and serve."`** -> Cut `"this product/app/tool"`, `"super [A] and [B]"`, and `"prepare and serve"`.
2. **`"Compared to the other brands/options/apps, it offers a much richer and more balanced ..."`** -> Cut `"Compared to..."` lead-ins, `"offers a much"`, and `"richer and more balanced"`.
3. **Standalone Slogans & Boilerplate:** `"Four out of five stars, love it!"`, `"Five stars!"`, `"Worth every penny!"`, `"students and busy workers"`, `"In conclusion"`.
4. **Balanced Triads & Stock Similes:** `"quick, tasty, and budget-friendly"`, `"komprehensif, akurat, dan mendalam"`, or literary similes (`"seperti ruang tunggu klinik"`).

### Signals That Preserve Authentic Human Classification (`Human 89%` + `DivEye` + Adversarial Findings)
1. **Single Consistent Voice Across All Sentences:** Zero register jump between casual personal/L2 voice and native copywriter prose, and zero RLHF markers (`Honestly`, `great for`, `To be fair`).
2. **Non-Linear Information Order (Not Clean Rubric Progression):** Placing a personal reaction early and dropping background specs (`Produced by...`) at the end breaks `HMM` outline alignment.
3. **Mild Organic L2 Perturbations (Informal/L2 Mode Only):** Gentle spoken/L2 phrasing matching a non-native writer (`"this noodle"`, `"some worker"`, `"quick and tasty as well as budget-friendly"`) shifts tokens off textbook DeBERTa clusters. Never force typos into academic **Tugas Kuliah S1-S3**.
4. **Authentic Specific Entities Kept Verbatim:** Real company names, package weights, and local contexts (`PT. Indofood CBP Sukses Makmur`, `corner minimarket`, `Rp3,500`).

---

## 3. 5-Step Anti-Paraphrase Rebuild Protocol (v2.7.0)

### Step 1: Break the 1-to-1 Macro-Discourse Skeleton First
Never translate an AI outline slot-for-slot (`Intro -> Price -> Taste Comparison -> Health Caveat -> Buyer Verdict -> Producer`).
- Lead with what actually matters first, fold specs or producer info naturally into personal context (or drop rubric fillers like `"students and busy workers"` if redundant), and break uniform blocks into asymmetric thoughts.

### Step 2: Enforce Zero-Seam Voice Continuity (`HMM` Defense)
Decide ONE consistent register before writing:
- **Editing a user's existing draft / L2 English note:** Keep the writer's natural phrasing, minor organic asymmetries, and 1st-person anchors (`I think`, `I like`) while replacing **only** the stereotypical AI phrases inside that exact same voice. Never inject terse Madison-Avenue sentences into an ESL/casual paragraph.
- **Drafting fresh:** Maintain one steady human voice from first word to last without switching registers mid-paragraph.

### Step 3: Keep Subject-First Grammar, Plain Verbs & Zero RLHF Fillers
- Use complete ordinary sentences with explicit subjects (`I bought...`, `this noodle costs...`) rather than fragment chains (`Grabbed...`, `Still solid...`).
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

## 4. Pre-Finish Gate (v2.7.0)
1. **Macro outline broken?** Not following a rigid 1-to-1 AI rubric sequence?
2. **Zero register seam?** Every sentence matches the exact same persona/voice (no clipped native copy pasted inside a casual/L2 draft)?
3. **Zero `[Intro], [Main]` chains & zero thesaurus humanizer verbs?**
4. **Zero fake Indonesian novelistic props, zero story-glue chains, zero em-dashes?**
