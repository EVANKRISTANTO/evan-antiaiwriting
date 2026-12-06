# Academic & Tugas Kuliah Humanization Guide (S1-S3, ID & EN)

Use this reference whenever `evan-antiaiwriting` is applied to university coursework, essays, literature reviews, *makalah*, *skripsi*, *tesis*, or journal drafts.

**IMPORTANT:** When working in Academic Mode, **do NOT apply** conversational slang (`aku/gue/nggak`), newsletter banter (`pirate-wires-style.md`), or the "chat to a friend" read-aloud rule from `SKILL.md`. Keep formal scholarly register (`EYD V` / academic English) intact while stripping mechanical AI patterns from Gemini, ChatGPT, and Claude.

---

## Core Rules for Academic Work (Non-Negotiable)

1. **Citation, Data & Term Lock:** Keep every `(Author, Year)`, `et al.`, `ibid.`, page number (`hlm.`), sample size (`n = ...`), statistical figure (`p < 0.05`, percentages), direct quotation, and theoretical construct 100% unchanged.
2. **Never Fabricate Citations or Scope:** Do not turn a vague phrase like `"berbagai penelitian terdahulu"` into a fake citation, and never alter the claim that a real source supports. If an AI draft claims `"studies show..."` with zero author cited, flag `[lengkapi rujukan spesifik]` or narrow the wording strictly to what the text actually supports.
3. **Preserve Scholarly Hedging Where Evidence Requires It:** Academic caution (`"indikasi awal menunjukkan"`, `"temuan ini mengarah pada"`, `"within this sample, results suggest"`) is appropriate when describing limits or projections. Remove *stylistic filler* hedging (`"it is important to note that"`, `"diharapkan mampu menjadi solusi strategis"`), NOT epistemic caution tied to data.
4. **Zero Informal Slang & Zero Em-Dashes:** Do not use contractions in formal prose (`don't`, `it's` in academic English) unless quoting a respondent, and never insert em-dashes. Use standard commas, parentheses for citations, or periods.

---

## Academic AI Tells to Eliminate (Gemini, ChatGPT, Claude)

### 1. Textbook Opening & Closing Shells
AI academic generators wrap real arguments inside predictable empty shells.
- **Indonesian tells:**
  - `"Di era globalisasi / digital yang serba cepat saat ini..."`
  - `"Berdasarkan uraian di atas, dapat disimpulkan bahwa..."`
  - `"Dari penjelasan tersebut, benang merahnya adalah..."`
  - `"Pada bagian ini akan dibahas / dijelaskan mengenai..."`
  - `"...diharapkan mampu menjadi solusi strategis di masa mendatang."`
- **English tells:**
  - `"In today's rapidly evolving landscape..."` / `"In recent years, there has been growing interest in..."`
  - `"In light of the foregoing..."` / `"Taken together, these findings underscore..."`
  - `"Building upon this premise..."` / `"This essay will explore..."`

**Fix:** Start directly with the research variable, conceptual tension, historical context, or cited author finding. End sections by stating the specific analytical implication rather than `"Berdasarkan uraian di atas..."`.

### 2. Mechanical Paragraph-Opener Lockstep
GPTZero and Turnitin detect when consecutive paragraphs open with transition words (`Selain itu`, `Lebih lanjut`, `Oleh karena itu`, `Dengan demikian`, `Furthermore`, `Moreover`, `Additionally`, `Consequently`).
- **Rule:** Maximum 1 formal transition starter across 3 consecutive paragraphs. Open most paragraphs directly with the **subject**, **empirical finding**, or **author** (`"Sugiyono (2022) membagi teknik..."`, `"Pada tahap pengujian lapangan..."`, `"Smith (2023) observed..."`).

### 3. Nominalization Stacks & Symmetric Buzzword Pairs
AI pads academic paragraphs by chaining abstract nouns (`optimalisasi pemanfaatan efektivitas`) and twin buzzword adjectives:
- **Indonesian symmetric pairs:** `komprehensif dan mendalam`, `efektif dan efisien`, `signifikan dan relevan`, `holistik dan terintegrasi`, `optimal dan berkelanjutan`, `sistematis dan terstruktur`.
- **English symmetric pairs:** `comprehensive and insightful`, `multifaceted and nuanced`, `pivotal and transformative`, `rigorous and systematic`, `robust and scalable`.

**Fix:** Choose the ONE precise academic word that fits the evidence and replace noun stacks with active analytical verbs (`"memperkuat"` instead of `"melakukan optimalisasi terhadap penguatan"`).

### 4. Unanchored Anonymous Authority
- Avoid `"Para ahli berpendapat..."`, `"Berbagai studi terdahulu membuktikan..."`, `"Scholars widely agree..."`, `"Extensive literature demonstrates..."` unless paired immediately with explicit `(Author, Year)` citations supplied by the user.

---

## Breaking GPTZero & Paraphrase Detection in Formal Essays

1. **Restructure Clauses, Not Just Synonyms:** Flip passive-abstract sentences into concrete subject-driven analysis, merge closely related methodological points, and split bloated 32+ word AI sentences into one sharp analytical claim plus one supporting sentence.
2. **Create Legitimate Academic Burstiness:** Alternate naturally between compact 8-13 word topic/verdict sentences and fuller 18-26 word evidence/citation sentences. Avoid writing 5+ sentences in a row that all sit at 15-21 words with identical `Subject + Verb + Object` structure.
3. **Never Leave Translationese:** For Indonesian papers drafted from English prompts or translated sources, convert rigid calques (`"memiliki kandungan..."`, `"memainkan peran krusial"`, `"menggarisbawahi pentingnya"`) into clean Indonesian scholarly phrasing (`"memuat..."`, `"berperan dalam..."`, `"menunjukkan perlunya..."`).

---

## Worked Before / After Example (Tugas Kuliah S1-S3)

### Input (AI-Generated Bab 1 / Tinjauan Pustaka)
> *"Di era digital yang serba cepat saat ini, transformasi digital memainkan peran yang sangat krusial dalam meningkatkan kinerja organisasi secara komprehensif dan mendalam. Selain itu, berbagai penelitian terdahulu menunjukkan bahwa pendekatan yang holistik dan terintegrasi tidak hanya mempercepat efisiensi operasional, melainkan juga memperkuat daya saing berkelanjutan. Oleh karena itu, berdasarkan uraian di atas, optimalisasi pemanfaatan teknologi informasi diharapkan mampu menjadi solusi strategis bagi perusahaan di masa mendatang (Sugiyono, 2022)."*

### Weak 1-to-1 Synonym Rewrite (Still Caught as AI Paraphrase!)
> *"Transformasi digital meningkatkan kinerja organisasi. Penelitian terdahulu menunjukkan bahwa pendekatan yang terkoordinasi mendorong efisiensi operasional dan memperkuat daya saing. Karena itu, pemanfaatan teknologi informasi menjadi langkah strategis bagi perusahaan pada masa mendatang (Sugiyono, 2022)."*
- *Why this still fails GPTZero:* Same 3-sentence sequence, identical opening/closing logic, vague `"Penelitian terdahulu"`, stock future projection, flat uniform rhythm.

### Compliant Humanized Academic Revision
> *"Kinerja organisasi kini banyak bergantung pada kesiapan adopsi sistem kerja digital. Pendekatan terkoordinasi membantu memangkas hambatan operasional sekaligus menjaga konsistensi layanan internal, meski efektivitasnya tetap ditentukan oleh kesiapan sumber daya manusia dan tata kelola data (catatan metode dalam Sugiyono, 2022; [tambahkan studi empiris spesifik bila diperlukan]). Dari sisi penerapan, teknologi informasi bekerja optimal ketika diarahkan pada alur kerja inti perusahaan, bukan sekadar menambah perangkat baru."*
- *Why this works:* Preserves formal Indonesian S1-S3 register, keeps real citation untouched (flagging when user input needs a concrete empirical source instead of vague `"berbagai penelitian terdahulu"`), drops all template transitions (`Di era digital`, `Selain itu`, `Oleh karena itu`, `berdasarkan uraian di atas`), breaks 1-to-1 order, removes symmetric buzzword pairs (`komprehensif dan mendalam`, `holistik dan terintegrasi`), and varies sentence length naturally (`13 words -> 26 words -> 20 words`).
