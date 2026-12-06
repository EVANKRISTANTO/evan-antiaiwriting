# Changelog

All notable updates to **evan-antiaiwriting** are documented here.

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
