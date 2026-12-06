# Anti-GPTZero & Anti-Paraphrase Structural Protocol (v2.7.0)

Use this reference when drafting or revising articles, reviews, reports, and general prose so detectors (**GPTZero Model 5.0b English** and **Model 4.2m Indonesian/Multilingual**) neither detect template AI patterns nor trigger **`Possible AI Paraphrasing`** (`Paraphraser Shield`).

---

## 1. Live A/B Forensic Lessons (`Model 5.0b` & `Model 4.2m`)

Four controlled GPTZero tests revealed exact traps to avoid:
1. **`100% AI Paraphrased` (Full Thesaurus / Fragment Rewrite Trap):** Dropping grammatical subjects into cryptic fragments (`"Grabbed a pack..."`, `"Still a solid..."`) and swapping plain verbs for flashy LLM idioms (`"leans deeper"`, `"sells for"`, `"down the road"`) is the classic signature of automated paraphrasers.
2. **`86% AI / Mixed 14%` (Stacked Intro-Clause Trap):** Opening consecutive sentences with `[Prepositional/Participial Intro], [Main Clause]` (`"With a price around..."`, `"Unlike plainer..."`, `"So, ..."`, `"After all, ..."`, `"Produced by..."`) matches `PASTED` / `HMM` paraphrase-template chains.
3. **`59% AI Paraphrased` (`0% AI Generated` Register-Seam Trap):** Editing only 2 middle AI sentences into stripped compressed copy (`"One pack only costs around Rp3,500 and takes three minutes to boil. The sweet-savory soy sauce flavor tastes stronger than plain instant noodles."`) between L2/human sentences (`"favorite instant noodle"`, `"some worker"`) created a **voice & surprisal discontinuity (`DivEye`)** while keeping the identical 7-slot AI outline intact.
4. **`100% AI Generated` on `Model 4.2m` Indonesian (Novelistic Prop Trap):** Clean `S-P-O-K` Indonesian narratives packed with invented brand/street props (`"Toko Listrik Sinar Jaya"`, `"Jalan Kaliurang"`, `"stop kontak lima lubang"`, `"6500K"`) and tidy causal connectors (`"sehingga"`, `"dibanding"`, `"jadi"`, `"walau"`) score `100% AI` because Indonesian lacks the European FPR calibration added in `Model 4.2m` (Nov 25, 2026) and clean EYD storytelling matches LLM probability curves.

---

## 2. Exact Patterns Flagged AI vs Scored Human

### Patterns GPTZero Flagged AI (`AI Vocab` / `AI Patterns` Triggers to Ban)
1. **`"I think this product/app/tool is super [adj1] and [adj2] because it only costs ... and takes just ... to prepare and serve."`** -> Cut `"this product/app/tool"`, `"super [A] and [B]"`, and `"prepare and serve"`.
2. **`"Compared to the other brands/options/apps, it offers a much richer and more balanced ..."`** -> Cut `"Compared to..."` lead-ins, `"offers a much"`, and `"richer and more balanced"`.
3. **Standalone Slogans & Boilerplate:** `"Four out of five stars, love it!"`, `"Five stars!"`, `"Worth every penny!"`, `"students and busy workers"`, `"In conclusion"`.
4. **Balanced Triads & Stock Similes:** `"quick, tasty, and budget-friendly"`, `"komprehensif, akurat, dan mendalam"`, or literary similes (`"seperti ruang tunggu klinik"`).

### Signals That Preserve Authentic Human Classification (`Human 89%` + `DivEye`)
1. **Single Consistent Voice Across All Sentences:** Zero register jump between casual personal voice and clinical summary prose.
2. **Natural Epistemic Hedging & Surprisal Swings:** Plain human stance anchors (`I think`, `honestly`, `at least`, `So,`, `After all,`) alternating naturally with concrete details instead of flat bullet compression.
3. **Authentic Specific Entities Kept Verbatim:** Real company names, package weights, and local contexts (`PT. Indofood CBP Sukses Makmur`, `corner minimarket`, `Rp3,500`).
4. **Asymmetric Modifier Joins Over Oxford Triads:** Real people rarely stack clean 3-adjective lists (`A, B, and C`); uneven joins (`quick and tasty as well as budget-friendly`, `murah, bikin kenyang juga`) preserve human variance.

---

## 3. 5-Step Anti-Paraphrase Rebuild Protocol (v2.7.0)

### Step 1: Break the 1-to-1 Macro-Discourse Skeleton First
Never translate an AI outline slot-for-slot (`Intro -> Price -> Taste Comparison -> Health Caveat -> Buyer Verdict -> Producer`).
- Lead with what actually matters first, fold specs or producer info naturally into personal context (or drop rubric fillers like `"students and busy workers"` if redundant), and break uniform blocks into asymmetric thoughts.

### Step 2: Enforce Zero-Seam Voice Continuity (`HMM` Defense)
Decide ONE consistent register before writing:
- **Editing a user's existing draft / L2 English note:** Keep the writer's natural phrasing, minor organic asymmetries, and 1st-person anchors (`I think`, `I like`) while replacing **only** the stereotypical AI phrases inside that exact same voice. Never inject terse Madison-Avenue sentences into an ESL/casual paragraph.
- **Drafting fresh:** Maintain one steady human voice from first word to last without switching registers mid-paragraph.

### Step 3: Keep Subject-First Grammar, Plain Verbs & Surprisal Dynamics
- Use complete ordinary sentences with explicit subjects (`I bought...`, `A pack costs...`) rather than fragment chains (`Grabbed...`, `Built well...`, `Still solid...`).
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
