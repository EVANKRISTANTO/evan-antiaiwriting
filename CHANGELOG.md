# Changelog

All notable updates to **evan-antiaiwriting** are documented here.

## v2.8.2 (2026-12-06)

### Improved (Post-`89% Human` Verification: De-Sloganing Final `11% AI` Openers & Ratings)
- **Live Verification Note (`references/gptzero-anti-paraphrase.md`):** Documents the `v2.8.1` live test confirming `TTR Guard` + `Burstiness Lock` turned S3 & S4 pure white (`0% AI` highlight) and restored **`Human 89%` | `0% AI Paraphrased`**, leaving only S1 (`"I recently bought... remains one of my favorite..."`) and S2 (`"Four out of five stars, love it!"`) as the last `11% AI` signals.
- **Explicit Rating & Opener De-Slogan Rules (`SKILL.md`, `references/gptzero-anti-paraphrase.md`):** Replaces canned star exclamations (`"Four out of five stars, love it!"` -> `"I rate it four out of five."`) and `"I recently bought... remains one of my favorite"` templates without adding RLHF fillers or neighbor noun repeats.

## v2.8.1 (2026-12-06)

### Improved (`TTR Guard` & `Burstiness Lock` from `71%` vs `89%` A/B Test)
- **TTR Guard (`SKILL.md`, `references/research-backed-anti-paraphrase.md`, `references/gptzero-anti-paraphrase.md`):** Prevents accidental lexical repetition across adjacent lines during surgical edits (fixing why repeating `noodle` 4x, `pack` 3x, and `some` 3x lowered `89%` to `71% Human` even at `0% AI Paraphrased`).
- **Burstiness Ratio Lock:** Keeps edited long sentences in their original `22-28` word bracket so length variance stays high against `7` and `15` word neighbor lines.
- **Leave High-Human Lines Untouched:** Prevents unnecessary edits to passages already scoring cleanly human (`0% AI Paraphrased`).

## v2.8.0 (2026-12-06)

### Improved (Ban RLHF "Manufactured Casualness" & Adversarial Forensic Alignment)
- **Banned RLHF Simulated-Casual Triggers (`SKILL.md`, `references/research-backed-anti-paraphrase.md`, `references/gptzero-anti-paraphrase.md`):** Removed `"Honestly,"`, `"To be fair,"`, `"At the end of the day,"`, `"great for a fast meal"`, `"for a lazy dinner"`, `"Jujur ya,"`, and `"Sebenarnya sih,"` after live `Model 5.0b` tests + RLHF alignment research proved LLM casualness is explicitly labeled **`100% AI Generated`**.
- **Voice-Matched Plain Surgical Editing (`Text 2` `Human 89%` Calibration):** Clarifies how to keep existing human/L2 voice unbroken with bare plain phrasing (without forcing artificial grammar errors into formal academic S1-S3 coursework).
- **Clear Empirical Boundaries:** Explicitly documents why generating full text from a blank slate via an LLM retains neural token footprints, reinforcing human-drafted bullet input + *Version History* as the primary safeguard.

## v2.7.0 (2026-12-06)

### Improved (Deep-Research Forensic Calibration: `DivEye`, `SICO`, `GPTZero 5.0b` & `4.2m`)
- **Zero-Seam Register Lock (`references/research-backed-anti-paraphrase.md` & `SKILL.md`):** Fixes the exact `59% AI Paraphrased` (`0% AI Generated`) failure mode where rewriting only 2 middle AI sentences into stripped native bullets inside a casual/L2 passage created an `HMM` / `PASTED` voice discontinuity. Enforces one unified human persona and epistemic voice across all sentences.
- **Macro-Discourse Skeleton Breaking (`arXiv` Discourse & `SICO`):** Requires reshaping 1-to-1 proposition slots (`Setup -> Price -> Comparison -> Caveat -> Demographic -> Spec`) instead of translating AI rubric outlines line-by-line.
- **Dynamic Surprisal Rhythm (`DivEye`, `arXiv:2509.18880`):** Preserves authentic epistemic anchors (`I think`, `honestly`, `at least`) and uneven phrasing so token-level surprisal fluctuates naturally rather than flattening under compressed paraphrases.
- **Indonesian Anti-Novelistic Prop Guard (`Model 4.2m` Nov 2026 Scope):** Bans invented Indonesian scene props (`Toko X`, `Jalan Y`, `6500K`) inside tidy `S-P-O-K` stories and clears stale contradictory v2.4.0 examples out of `references/gptzero-anti-paraphrase.md`.

## v2.6.0 (2026-12-06)

### Added (Research-Backed Anti-Paraphrase Architecture)
- **New Reference `references/research-backed-anti-paraphrase.md`:** Synthesizes empirical findings from GPTZero's Paraphraser Shield (`Model 5.0b` & `4.2m`), `PADBen`, and `PASTED` span detection benchmarks.
- **Ban Stacked `[Intro Phrase], [Main Clause]` Openers (`SKILL.md`):** Prevents back-to-back prepositional/participial intros (`With a price..., Unlike..., Produced by...`) that mimic rewritten AI templates; enforces direct subject-first phrasing.
- **Anti-Over-Polishing Discipline:** Stops stripping harmless L2 / natural rough edges into spotless textbook phrasing, preventing `"Possible AI Paraphrasing"` triggers, and documents the human-first + Version History safeguard workflow.

## v2.5.0 (2026-12-06)

### Improved (Anti-Paraphraser-Smell Calibration)
- **Prevents `100% AI Paraphrased` False-Humanizer Fingerprints (`references/gptzero-anti-paraphrase.md` & `SKILL.md`):** Explicitly prohibits dropping grammatical subjects into fragments (`"Grabbed a pack..."`, `"Still a solid..."`) and using flashy thesaurus swaps (`"leans deeper"`, `"sells for"`, `"down the road"`) that trigger GPTZero's BETA paraphrase detector.
- **Surgical Plain-Verb Discipline:** Keeps normal subject-first `"I"` grammar, plain literal verbs (`bought`, `costs`, `tastes`), real named entities (`PT. Indofood CBP Sukses Makmur`), and untouched human-scoring passages.

## v2.4.0 (2026-12-06)

### Improved (Calibrated from Live GPTZero `89% Human` Indomie Benchmark)
- **Eliminates Exact Remaining `11% AI` GPTZero Triggers (`references/gptzero-anti-paraphrase.md` & `SKILL.md`):** Adds targeted cross-topic bans on `"I think this product is super [A] and [B] because..."`, `"Compared to the other brands, it offers a much..."`, `"I recently bought... remains one of my favorite..."`, `"prepare and serve"`, and `"Four out of five stars, love it!"`.
- **Preserves Proven Human-Impact Signals:** Explicitly favors conversational discourse pivots (`So,`, `After all,`), asymmetric qualifier joins (`X and Y as well as Z` over textbook Oxford triads), and exact real entity strings (`PT. Indofood CBP Sukses Makmur`, package weights, local store types).

## v2.3.0 (2026-12-06)

### Added & Upgraded (4-Skill Fusion)
- **Merged Best Techniques from `humanizer`, `lynote-humanize-text`, `antislop-copywriting`, and `genz-marketing` (`references/humanizer-and-lynote-matrix.md`):**
  - **2-Pass Detection-Guided Self-Audit Loop:** Enforces a structured Pass 1 -> Tell & Burstiness Audit -> Pass 2 rewrite pass.
  - **Extreme Burstiness Rule:** Requires sharp alternation between `3-8` word lines and `22-35` word analytical statements with zero 3-sentence uniform-length streaks.
  - **Structural Anti-Slop Deep Scrub:** Targets subtle GPTZero triggers missed by lexical filters alone, including staged aspect openers (`"Soal bentuk,"`), reflexive concessions (`"walau kekurangannya..."`), wrong-reader over-explaining, inanimate-subject verbs, actorless passives, and synthetic synonym cycling.
  - **Indonesian Register Calibration + User Voice Override:** Separates formal EYD V academic rules from genuine casual Indonesian phrasing and prioritizes user-supplied voice samples.

## v2.2.0 (2026-12-06)

### Improved (Based on Empirical GPTZero Model 4.2m & 5.0b Findings)
- **Logical Macro Flow + Micro-Reshaping:** Stopped naive sentence scrambling (which hurt coherence when moving ratings to position 2 or producer info to the end); now preserves `Intro -> Core -> Caveat -> Ending` while breaking 1-to-1 syntax and Oxford triads inside each stage.
- **Anti-Story-Glue, Anti-Simile & No-Wrap-Up Rules:** Targets GPTZero Multilingual (`Model 4.2m`) false-AI triggers on Indonesian narratives by banning stacked story glue (`Padahal -> Akhirnya -> Ternyata -> Untungnya`), literary LLM similes, single monolithic story blocks, and tidy conditional moral closers.
- **High-Perplexity Entity Lock:** Explicitly preserves concrete proper entities (`PT. Indofood CBP Sukses Makmur`, local places, exact specs) instead of flattening them into generic labels.

## v2.1.0 (2026-12-06)

### Added & Changed
- **Renamed skill to `evan-antiaiwriting`:** Strictly formatted in kebab-case in `SKILL.md` for native upload compatibility with Google Gemini Web (`gemini.google.com/customize/skills`).
- **Always-On Chat Auto-Trigger:** Automatically applies natural, direct-answer human style across everyday Q&A, technical answers, rewrites, and coursework without manual invocation.
- **Conditional Clarity Modes:**
  - **Everyday Analogies (Perumpamaan):** Automatically gives concrete daily-life analogies when the user asks for examples or clarification.
  - **Ultra-Simple Mode ("Bahasa Bayi" / ELI5):** Strict opt-in mode using short sentences under 12 words and household vocabulary when explicitly requested.
- **Academic Tugas Kuliah Mode (`references/academic-humanization.md`):** Preserves formal EYD V and scholarly English register, locks `(Author, Year)` citations and quantitative figures, bans unanchored anonymous claims, and eliminates mechanical paragraph transition lockstep.
- **Anti-GPTZero & Anti-Paraphrase Protocol (`references/gptzero-anti-paraphrase.md`):** 5-step structural rewrite pipeline to defeat 1-to-1 paraphrasing, translationese calques, paired modifier symmetry, and ChatGPT/Gemini/Claude fingerprints across topics.
- **Documentation & Packaging:** Added complete Gemini Browser folder-upload guide in `README.md`, release zip packaging (`evan-antiaiwriting-v2.1.0.zip`), and contributor credits for **evankristanto**.
