# Research-Backed Anti-Paraphrase Architecture (GPTZero 5.0b, 4.2m, DivEye, SICO, PADBen & PASTED)

Distilled from published AI-detection research (`DivEye` `arXiv:2509.18880`, `SICO` `arXiv:2305.10847`, `PADBen`, `PASTED` span detection, `DIPPER`), **GPTZero Model 5.0b** technical documentation (`Paraphraser Shield`, `AI Patterns`, `AI Vocab`, Hidden Markov sentence sequence modeling), **Model 4.2m** (`2026-11-25-multilingual` release notes), and controlled 4-run A/B forensic tests on Indomie & Indonesian narratives.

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
4. **Controlled A/B Forensic Proof (Same Topic, Exact Diff):**
   - **Why `Human 89%` Flipped to `59% AI Paraphrased` (`0% AI Generated`):** Keeping 5 L2 human sentences untouched (`favorite instant noodle`, `some worker`, `as well as`) while rewriting ONLY the middle 2 AI lines into terse compressed English (`One pack only costs... tastes stronger than plain instant noodles.`) created a **mid-paragraph voice/perplexity seam** (`HMM` jump) while preserving the identical 7-slot AI rubric.
   - **Why Clean Indonesian Narrative Hit `100% AI Generated` on `Model 4.2m`:** GPTZero's Nov 25, 2026 `Model 4.2m` calibration prioritized 7 European languages (French, Spanish, German, Portuguese, Italian, Dutch, Hungarian), leaving Indonesian without equivalent false-positive calibration. Worse, asking an LLM for "concrete details" produces **hyper-specific novelistic props** (`Toko Listrik Sinar Jaya`, `6500K`, `stop kontak lima lubang`) inside tidy `S-P-O-K` causal prose (`jadi`, `sehingga`, `dibanding`), which triggers `100% AI` immediately.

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

### Rule E: Honest Calibration & Human-First Safeguard (`PADBen` / `Version History`)
**Honest boundary:** No prompt or rewrite trick can guarantee `100% Human` on every probabilistic scan of `GPTZero 5.0b` or `4.2m` (especially Indonesian `Model 4.2m` and non-native English, where documented false-positive rates remain non-zero).
- **Highest-reliability workflow:** Write from real personal bullets or raw spoken notes first -> let `evan-antiaiwriting` clean AI templates while preserving your voice -> retain drafts in Google Docs *Version History* or Word *Track Changes* as verifiable authorship proof. Never chain AI-on-AI paraphrase loops (`PADBen` drift).
