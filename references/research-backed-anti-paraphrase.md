# Research-Backed Anti-Paraphrase Architecture (GPTZero 5.0b, 4.2m, DivEye, SICO, RLHF Bias & Adversarial Studies)

Distilled from published AI-detection research (`DivEye` `arXiv:2509.18880`, `SICO` `arXiv:2305.10847`, `PADBen`, `PASTED` span detection, `DIPPER`, adversarial grammatical/token perturbation studies on `DeBERTa` classifiers), **GPTZero Model 5.0b** technical documentation (`Paraphraser Shield`, `AI Patterns`, `AI Vocab`, Hidden Markov sentence sequence modeling), **Model 4.2m** (`2026-11-25-multilingual` release notes), and 6 controlled live A/B forensic tests.

---

## 1. How Modern Neural Detectors Expose AI & Paraphrased Text

1. **Three-Layer Sequence Architecture (`Model 5.0b`):**
   - **Subword Embeddings + Hidden Markov Models (`HMM`):** Evaluates subword tokens, sentence-level classifiers, and **sentence-to-sentence transitions** across windows (`PASTED`), not just isolated sentence perplexity.
   - **`Paraphraser Shield` (`pure_ai` vs `ai_paraphrased` vs `polished`):** Trained on millions of paired raw-LLM and humanizer/paraphrase outputs (T5, QuillBot, StealthGPT, LLM rewrite prompts). Even when `AI Generated` drops to **`0%`**, residual rewriting footprints trigger **`Possible AI Paraphrasing`** (*"originally AI, but rewritten by AI or a human"*).
   - **`AI Patterns` & `AI Vocab` Diagnostics:** Flags rhetorical tropes (triads, *"not X, but Y"*, balanced pros-cons symmetry) and over-represented LLM vocabulary weights (`super`, `offers`, `convenient`, `prepare and serve`, `richer and more balanced`).
2. **Surprisal Velocity & Autocorrelation (`DivEye`, `arXiv:2509.18880`):**
   - Humans naturally swing between predictable spoken phrasing (`I think`, `around Rp3,500`, `So,`) and unexpected bursts (`high-surprisal` idioms, uneven syntax, abrupt drops in clause complexity).
   - Automated paraphrasers compress or swap tokens with **uniform local surprisal variance and smooth positive autocorrelation**, which `DivEye`-style second-order surprisal features isolate easily.
3. **Discourse-Level Skeleton Inheritance (`arXiv` Discourse & `SICO`):**
   - Even after rewriting wording, keeping the exact 1-to-1 proposition order of an LLM rubric (`Setup -> Price/Speed -> Comparison -> Health Caveat -> Buyer Demographic -> Producer Spec`) preserves the machine's **macro-discourse tree**.
4. **The RLHF "Manufactured Casualness" Trap (Verified by Live `100% AI` Test):**
   - Research on RLHF alignment shows trainers heavily rewarded LLMs for conversational discourse bridges (`"Honestly,"`, `"To be fair,"`, `"Look,"`, `"At the end of the day,"`, `"If I'm being honest,"`, `"great for a lazy dinner"`).
   - Modern detectors ingested millions of these RLHF outputs, turning **"simulated casual filler"** into a primary **`100% AI Generated`** signal. Even when rewriting fresh with paragraph splits and informal words (`"I picked up..."` + `"Honestly, I still eat it way too often..."`), `Model 5.0b` flagged `AI 100%`.
5. **Controlled Live A/B Forensic Proof (6 GPTZero Runs):**
   - **Full LLM Fresh Casual (`Option B` with `"Honestly,"`, `"lazy dinner"`):** **`100% AI Generated`**. Generating prose fresh in an LLM's simulated casual voice lands straight inside `Model 5.0b`'s RLHF distribution.
   - **Injecting RLHF Words (`"honestly"`, `"great for a fast meal"`) into a `Human 89%` Draft (`Option A`):** Dropped human score from **`89%` -> `39%`** (`AI 54% Possible AI Paraphrasing`).
   - **Why `Text 2` Held `Human 89%` (`0% AI Paraphrased`):** Zero RLHF casual fillers, non-linear sentence placement (rating early, producer specs last), broken Oxford triads (`"quick and tasty as well as budget-friendly"`), and gentle L2 morphological variation (`"favorite instant noodle"`, `"some worker"`, `"these 80-gram pack"`) shifting tokens off clean DeBERTa predictions.
   - **Why Clean Indonesian Narrative Hit `100% AI Generated` on `Model 4.2m`:** GPTZero's Nov 25, 2026 `Model 4.2m` calibration prioritized 7 European languages, leaving Indonesian uncalibrated on clean `S-P-O-K` narrative + invented props (`Toko Listrik Sinar Jaya`, `6500K`).

---

## 2. Five Research-Derived Engineering Rules (v2.7.0)

### Rule A: Zero-Seam Register Lock (Never Patch Different Voices Together)
Every sentence in a paragraph must belong to **one consistent writer persona and syntactic depth**.
- If editing a draft that already has genuine human quirks (casual L2 phrasing, 1st-person epistemic hedges like `I think` / `honestly`, uneven connectors `So,`, `After all,`), **fix flagged AI idioms inside that same human voice** rather than dropping stripped native copywriter bullets in the middle.

### Rule B: Break the Macro-Discourse Slot Skeleton (`SICO` / Discourse Re-Architecture)
Do **not** paraphrase an AI draft proposition-by-proposition in the original slot sequence (`Intro -> Price -> Comparison -> Drawback -> Demographic -> Spec`).
- Merge two adjacent points into one asymmetrical thought, drop rubric filler (`students and busy workers`), move personal reaction ahead of product specs, or leave minor secondary caveats unsaid when unnatural.
- Vary paragraph counts and lengths authentically rather than keeping balanced 1-block essays.

### Rule C: Preserve Dynamic Surprisal Rhythm & Epistemic Anchors (`DivEye`)
Do **not** strip every sentence down to flat textbook compression (`One pack costs X. It tastes Y.`).
- Keep organic human pacing signals (`I think`, `honestly`, `at least`, `a bit`, plain asymmetric joins) alongside specific real nouns/numbers so surprisal fluctuates naturally instead of flattening out.
- Never stack 2+ `[Prepositional/Participial Intro], [Main Clause]` openers in a row (`With a price..., Unlike..., Produced by...`). Lead most sentences directly with the real grammatical subject.

### Rule D: Indonesian Anti-Novelistic Guard (`Model 4.2m` Defense)
When drafting casual or observational Indonesian:
- **Ban fake LLM scene-setting props:** Never invent convenient shop names, street corners, Kelvin ratings, watt counts, or fictional bystander anecdotes to sound "detailed".
- **Break `S-P-O-K` essay symmetry:** Avoid wrapping every sentence in clean causal glue (`sehingga`, `dibanding`, `karena itu`, `walau`). Mix blunt fragments, natural colloquial drops (`soalnya`, `cuma`, `yaudah`, omitted repetitive subjects where spoken Indonesian drops them), and unpolished personal reactions rather than tidy review checklists.

### Rule F: Ban RLHF "Manufactured Casualness" Fillers (Critical `Model 5.0b` Fix)
Never try to sound human by adding RLHF assistant casualness markers:
- **Ban completely (EN):** `"Honestly,"`, `"To be fair,"`, `"At the end of the day,"`, `"Look,"`, `"If I'm being honest,"`, `"great for a fast meal"`, `"for a lazy dinner"`, `"way too often"`.
- **Ban completely (ID):** `"Jujur ya,"`, `"Jujur saja,"`, `"Sebenarnya sih,"`, `"Pada akhirnya,"`, `"Bisa dibilang,"`.
- **What to use instead:** Bare direct statements matching the surrounding speaker's plain wording (`"quite cheap"`, `"takes three minutes to boil"`) plus natural non-linear point placement (specs or drawbacks placed outside textbook rubric order).
- **Important mode boundary:** Mild grammatical/L2 quirks (`"this noodle"`, asymmetric joins) apply **only** when matching an informal/L2 human draft. Never add intentional grammar errors to formal **Tugas Kuliah S1-S3 / Skripsi**.

### Rule G: `TTR Guard` & `Burstiness Ratio Lock` During Surgical Edits (Why `89%` Dropped to `71%` Human)
Controlled testing comparing `Human 89%` (`AI 11%`, `0% AI Paraphrased`) against our `v2.8.0` clean edit (`Human 71%`, `AI 29%`, `0% AI Paraphrased`) revealed why removing a local yellow/orange phrase can still reduce total human confidence if micro-metrics slip:
1. **Adjacent Lexical Repetition Drops `TTR`:** Replacing `product` / `brands` with `this noodle` and `some other instant noodle brand` repeated `noodle` 4 times, `pack` 3 times, and `some` 3 times in one paragraph, flattening Type-Token Ratio (`TTR`).
2. **Shrinking Long Clauses Flattens Burstiness:** Compressing a `25`-word sentence down to `21` words (matching S1's `21` words) and `16` down to `13` words (matching S5's `15` words) weakened length contrast.
- **Enforcement Rule:** Whenever surgically fixing a flagged `22-28` word sentence inside a human-passing passage: (a) never reuse core nouns or quantifiers from neighboring lines (`TTR Guard`), (b) keep the revised sentence in the same `22-28` word length bracket (`Burstiness Lock`), and (c) preserve strong existing green/human lines untouched (`Leave High-Human Lines Untouched`).

### Rule E: Honest Calibration & Human-First Safeguard (`PADBen` / `Version History`)
**Honest empirical truth:** Because `GPTZero Model 5.0b` inspects raw neural token probabilities (`subword embeddings`), **any text generated 100% from scratch by an LLM carries high detection risk** regardless of prompt tricks, and `Model 4.2m` lacks Indonesian FPR calibration.
- **Highest-reliability workflow:** Write rough points in your own words first (do not ask an LLM to invent fake anecdotes from zero) -> let `evan-antiaiwriting` remove only template AI cliches without injecting RLHF casual fillers -> retain drafts in Google Docs *Version History* or Word *Track Changes* as verifiable authorship proof. Never chain AI-on-AI paraphrase loops (`PADBen` drift).
