# Research-Backed Anti-Paraphrase Architecture (GPTZero 5.0b, 4.2m, PADBen & PASTED)

Distilled from published AI-detection research (`PADBen`, `PASTED` span detection, `DIPPER` paraphrase robustness studies, and `GPTZero` technical documentation on **Paraphraser Shield**, **Model 5.0b**, and **Model 4.2m**).

---

## 1. How Modern Neural Detectors Spot Paraphrased Text

1. **Trinary Deep Classification (`Human` vs `AI Generated` vs `AI Paraphrased`):**
   Modern GPTZero models (`5.0b`) do not merely count buzzwords or check raw perplexity thresholds. They run multi-class deep neural classifiers trained directly on millions of **AI-to-humanized / paraphrased text pairs** (including outputs from QuillBot, StealthGPT, and LLM rewrite loops).
2. **Span-by-Span Chunking (`PASTED` / Sentence Windows):**
   Rewriting only the opening/closing lines or wrapping clauses in balanced modifiers leaves localized structural anomalies. Span detectors compare adjacent sentences for sudden shifts in syntactic complexity or forced transition formulas.
3. **Why Over-Polishing & Prepositional Openers Trigger `Possible AI Paraphrasing`:**
   GPTZero documentation notes two major triggers (including frequent false positives on genuine writers):
   - **Stacked `[Intro Phrase], [Main Clause]` Openers:** Starting consecutive lines with prepositional/contrastive lead-ins (`With a price around...,`, `Unlike plainer...,`, `In terms of...,`, `Based on...,`) screams *edited/paraphrased template*.
   - **Hyper-Polishing Raw Human Roughness:** Smoothing away minor casual phrasing or second-language (L2) human texture into uniform textbook symmetry mimics the output distribution of automated paraphrasers and aggressive grammar tools.

---

## 2. Structural Rules Derived from Research (v2.6.0)

### Rule A: Direct Subject-First Clause Dominance (Break `[Intro], [Main]` Chains)
Never place 2 or more consecutive sentences in `[Prepositional/Participial Phrase], [Subject + Verb]` format.
- **Triggering Paraphrase Pattern:** *"With a price around Rp3,500, it is cheap and only takes three minutes to boil. Unlike plainer instant noodles, the sweet-savory soy sauce flavor tastes stronger."*
- **Direct Subject-First Fix:** *"One pack costs Rp3,500, and it takes just three minutes to boil. The sweet-savory soy sauce also tastes way stronger than plainer instant noodles."*

### Rule B: Preserve Authentic Voice Quirks When Editing Human Drafts
Unless the target is strict formal **Tugas Kuliah S1-S3 / Skripsi**, do **not** sanitize every harmless casual phrase or L2 writer idiosyncrasy into clinical grammar. Keeping genuine raw phrasing (like slight asymmetry, plain conversational transitions `So,`, `After all,`, and unpolished direct statements) distinguishes real human writing from paraphrased AI.

### Rule C: Never Rely on Iterative AI-on-AI Paraphrase Loops (`PADBen` Semantic-Syntactic Drift)
Benchmarks (`PADBen`) show that chaining multiple AI paraphrase passes on top of AI-generated text destroys natural semantic cohesion while leaving behind hidden-state rewriting artifacts that Paraphraser Shield still detects as **`AI Paraphrased`**.
- **Correct Workflow for Guaranteed Human Authorship:** Start from your own rough bullet points or first-draft lines in your own words -> use `evan-antiaiwriting` only to tighten clarity, fix real errors, and check for accidental AI phrases -> preserve your drafting steps in Google Docs *Version History* or Word *Track Changes* as proof if a detector produces a false positive (especially on `Model 4.2m` Indonesian or formal academic papers).
