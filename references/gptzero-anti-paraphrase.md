# Anti-GPTZero & Anti-Paraphrase Structural Protocol

Use this reference when rewriting **AI-generated drafts (ChatGPT, Gemini, Claude)** OR **paraphrased drafts** across articles, reviews, reports, and general prose so detectors (both **GPTZero Model 5.0b English** and **Model 4.2m Indonesian/Multilingual**) stop flagging 1-to-1 paraphrasing or smooth LLM narrative predictability.

---

## Why Clean Prose Without Buzzwords Can Still Score `100% AI`

1. **Statistical Token Predictability (`Model 4.2m` / `5.0b`):** Neural detectors inspect how smoothly words follow each other across an entire paragraph. Even zero-buzzword stories get flagged `100% AI Generated` when they follow a tidy LLM narrative arc (`Setup -> Obstacle -> Action -> Literary Simile -> Neat Future Takeaway`), linked by story glue (`Padahal -> Akhirnya -> Ternyata -> Untungnya`).
2. **Broken Narrative Jumping (`Paraphrase Smell`):** Moving ratings (`"Four out of five stars"`) to sentence 2 or moving brand context (`"Produced by..."`) to the very last sentence breaks logical coherence without hiding AI origins.

---

## 5-Step Structural Rewrite Recipe (Updated v2.2.0)

### Step 1: Keep Logical Macro Order, Break 1-to-1 Micro-Mapping
Preserve **logical macro flow** so readability never breaks:
`Context & Subject Intro -> Core Experience & Value -> Caveats/Limitations -> Grounded Wrap-Up / Rating`
- Within each stage, **merge** two short claims or **split** overloaded sentences instead of mirroring 1 sentence -> 1 sentence.
- **Keep exact proper entities intact** (`PT. Indofood CBP Sukses Makmur`, `Indomaret`, model codes, campus names): real proper nouns raise natural perplexity compared to generic `"this product"` or `"perusahaan tersebut"`.

### Step 2: Cut Causal Story Glue, Literary Similes & Neat Moral Bows
This is mandatory for passing Indonesian **GPTZero Model 4.2m** and English **5.0b**:
- **Drop story-telling glue chains:** Remove stacked connectors (`Padahal`, `Akhirnya`, `Ternyata`, `Untungnya`, `Jadinya`, `Meanwhile`, `Eventually`). Let concrete facts stand directly next to each other.
- **Ban creative LLM similes:** Replace figurative polish (`"suasana kamar terasa seperti ruang tunggu klinik"`, `"like a breath of fresh air"`) with literal observations (`"cahayanya putih polos"`, `"agak silau di mata"`).
- **Kill tidy closing tips/morals:** Never wrap up a story with helpful advice or future hope (`"Kalau dipakai lagi harusnya aman, asal ingat matiin..."`, `"I'd definitely recommend keeping one around"`). Stop cleanly right after the last real fact.

### Step 3: Kill Translationese, Templates & Symmetrical Triads
| Template / Calque to Eliminate (EN / ID) | Natural Replacement Strategy |
|---|---|
| `I recently bought...` / `Baru-baru ini saya membeli...` | Start straight with the moment or keep concrete weekday/place context. |
| `toko serba ada` / `convenience store` | Name real shop types (`minimarket`, `warung depan gang`, `corner store`). |
| `this product/app/tool is super [A] and [B]` / `produk ini sangat [A] dan [B]` | Name the real item (`it` / brand name) and state one concrete trait plainly. |
| Symmetrical triads (`quick, tasty, and budget-friendly`) | Break Oxford-comma symmetry (`quick to cook, and cheap` / `enak, cuma bikin nagih`). |
| `Compared to the other brands/apps, it offers...` | Compare casually without press-release verbs (`Next to similar picks...`). |
| `memasaknya hanya membutuhkan waktu` / `memiliki kandungan natrium` | Use plain verbs and everyday nouns (`rebus tiga menit beres`, `garamnya tinggi`). |

### Step 4: Eliminate Model-Specific LLM Fingerprints
- **ChatGPT tells:** `"not just X, it's Y"` / `"bukan sekadar X, melainkan Y"`, participial tack-ons (`", ensuring peace of mind"`), em-dash clusters, rating exclamations (`"Four stars!"`).
- **Gemini tells:** Symmetrical pros-and-cons padding, demographic audience formulas (`"students and busy workers"`), repeated `"Additionally / Moreover"`, smooth moral endings.
- **Claude tells:** Nuanced qualifiers (`"multifaceted"`, `"nuanced"`, `"interplay"`, `"delicate balance"`), gentle editorial hedging (`"arguably"`).

### Step 5: Break Monolithic Blocks & Spoken Compression (Non-Academic)
- Split 6-8 sentence uniform story blocks into **short uneven paragraphs** (e.g., 2 lines + 3 lines, or short abrupt observations mixed with longer details).
- In casual Indonesian/English, use natural spoken compression (`pakai` / `bikin` / `cuma` / `nggak`, `it's` / `didn't`) instead of pristine formal textbook relative clauses (`"...yang agak redup"`, `"...yang harganya dua belas ribuan"`).
- Note honestly: whenever an entire passage is invented cleanly from scratch by an LLM, mixing in at least 1 unedited phrasing/real observation from the human author remains the strongest safeguard against neural probability detectors.

---

## Pre-Finish Check (v2.2.0)
1. **Logical macro order intact:** Intro -> Core -> Caveat -> Ending (not awkwardly scrambled)?
2. **Zero story glue, zero literary similes, zero neat closing bow?**
3. **Real proper nouns kept verbatim & symmetrical `A, B, and C` triads broken?**
4. **Zero translationese, zero corporate buzzwords, zero em-dashes?**
