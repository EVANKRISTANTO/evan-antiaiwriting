# 4-Skill Anti-AI Fusion Reference (Humanizer + Lynote + Antislop + Local Voice)

Use this reference alongside `SKILL.md` whenever performing deep rewrites or checking why clean prose still gets flagged by neural AI detectors (**GPTZero Model 4.2m & Model 5.0b**).

---

## 1. Two-Pass Detection-Guided Rewrite Loop (Lynote + Humanizer)

Never trust a single-pass draft when bypassing AI detectors. Always run two tight passes before answering:

### Pass 1: Structural & Tell Scrubbing
1. Identify the real point of each paragraph and drop meta/setup lines.
2. Merge duplicate or staccato points; split dense multi-clause AI sentences.
3. Preserve logical macro flow (`Context -> Core Value -> Caveat -> Grounded Ending`).

### Pass 2: Anti-Uniformity & Tell Audit (Targeted Refinement)
Inspect Pass 1 sentence-by-sentence and rewrite any sentence still matching these patterns:
- **Extreme Burstiness Check:** No 3 consecutive sentences share roughly the same word count (e.g. `14, 16, 15` words). Mix short blunt sentences (`3 to 8` words) with longer multi-part observations (`22 to 35` words).
- **Zero Survivals:** Eliminate leftover `"not X but Y"` (`bukan sekadar X, melainkan Y`), staged run-ups, forced triads (`A, B, and C`), inanimate-subject human verbs, actorless passives, reflexive concessions, and em-dashes.

---

## 2. Structural Patterns That Fail Neural Classifiers (From Humanizer & Antislop)

Even with zero AI buzzwords, these sentence shapes match AI training fingerprints:

1. **Staged Aspect Openers (`"Soal bentuk,"` / `"Dari sisi harga,"` / `"The hard part is,"`):**
   Models love labeling which topic comes next (`Soal desain, ...`). State the point directly without announcing the category.
2. **Reflexive Balance Concessions (`"... saat dipakai rapat, walau scroll wheel gampang kotor"` / `"While X has merits..."`):**
   Pairing every positive sentence with a polite `walau / though` disclaimer signals textbook LLM neutrality. Keep positive points separate from real annoyances, or express unresolved mixed feelings honestly.
3. **Wrong-Reader Over-Explanation:**
   Do not explain obvious specs the reader already understands (`"lewat koneksi Bluetooth langsung tanpa dongle USB terasa cukup menghemat port laptop yang jumlahnya cuma dua"` -> *"pakai Bluetooth langsung, port USB nggak kepakai"*).
4. **Inanimate Agency Verbs & Actorless Passives:**
   - Avoid giving software/objects human mental verbs (`"the dashboard understands"`, `"sistem ini memutuskan"`). State what the user or code literally does.
   - Avoid `"it was decided that"`, `"telah terbukti dapat meningkatkan"` unless the actor genuinely does not matter.
5. **Deferred Subjects & Fake Self-Questions:**
   - Cut `"There's one reason..."` / `"Ada satu alasan utama:"` and state the subject up front.
   - Cut back-to-back FAQ choreography inside essays (`"Kenapa ini penting? Karena..."`).
6. **Synonym Cycling vs Natural Repetition:**
   Do not artificially swap 3 different synonyms for the same noun across 3 adjacent lines just to look varied (`the tool -> the platform -> the solution`). Repeat clean concrete nouns naturally while varying the **verbs and clause frames**.

---

## 3. Natural Indonesian Register Calibration (For GPTZero Model 4.2m)

Neutral Indonesian AI prose gets flagged 100% on `Model 4.2m` when it mixes slightly formal EYD predicates (`terasa cukup menghemat`, `memadai`, `bertahan berbulan-bulan`) into casual product remarks:
- **If the context is Tugas Kuliah / Skripsi (S1-S3):** Use formal EYD V backed by real citations `(Author, Year)`, numbers, and active analytical verbs (`academic-humanization.md`).
- **If the context is everyday/casual Indonesian (review, notes, chat, social):** Drop textbook verb wrappers completely (`menghemat`, `bertahan`, `memadai`, `menggunakan`). Write like someone typing fast to a friend: drop redundant subjects when obvious, use short natural pauses, keep 1 to 2 organic local particles (`aja`, `cuma`, `malah`, `lumayan`), and avoid complete "mini-essay" wrap-ups.

---

## 4. User Voice Sample Override (Highest Priority)

Whenever the user pastes a sample of their own writing:
1. Extract their pronoun preference (`aku` / `gue` / `saya`), negation (`nggak` / `gak` / `tidak`), average sentence length, and punctuation habits.
2. Match their exact register and cadence first. Preserve real mixed feelings, raw asides, and direct idioms from their voice instead of sanitizing into neutral prose.
