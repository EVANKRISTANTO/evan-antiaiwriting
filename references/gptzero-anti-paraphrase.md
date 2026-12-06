# Anti-GPTZero & Anti-Paraphrase Structural Protocol

Use this reference when rewriting **AI-generated drafts (ChatGPT, Gemini, Claude)** OR **paraphrased drafts** across articles, reviews, reports, and general prose so detectors (**GPTZero Model 5.0b English** and **Model 4.2m Indonesian/Multilingual**) stop flagging 1-to-1 paraphrasing or AI phrasing.

---

## Why Clean Prose Can Score `100% AI Paraphrased` vs `89% Human`

Real A/B testing on **GPTZero (`Model 5.0b`)** exposed a critical trap that causes **`100% chance AI Paraphrased`**:
1. **Over-Compressed "Humanizer Tool" Style Triggers Paraphrase Detection:** Dropping grammatical subjects into cryptic fragments (`"Grabbed a pack..."`, `"Still a solid four out of five."`) and replacing ordinary verbs with flashy synonyms (`"leans deeper"`, `"sells for"`, `"down the road"`) is the exact statistical signature of automated paraphrasing tools.
2. **What Passed at `89% Human` (`0% AI Paraphrased`):** Full, normal grammatical sentences keeping natural first-person `"I"` subjects, plain high-frequency verbs (`bought`, `costs`, `takes`, `tastes`), conversational starters (`So,`, `After all,`), asymmetric modifiers (`quick and tasty as well as budget-friendly`), and real named entities (`PT. Indofood CBP Sukses Makmur`) kept verbatim in their natural flow.

---

## Forensic Findings: What Scored `89% Human` vs What Stayed Flagged (`11% AI`)

Real side-by-side GPTZero testing (`Model 5.0b`) proved which exact sentence shapes get marked **High Human Impact** vs **High AI Impact**:

### Patterns GPTZero Flagged AI (`11% AI` Triggers to Ban Across All Topics)
1. **`"I think this product/app/tool is super [adj1] and [adj2] because it only costs ... and takes just ... to prepare and serve."`** (Highest AI impact)
2. **`"Compared to the other brands/options/apps, it offers a much richer and more balanced ..."`** (Formulaic comparison starter + `offers a much [A] and more [B]`)
3. **`"Four out of five stars, love it!"` / `"Five stars!"` / `"Empat bintang!"`** (Standalone rating exclamations)
4. **`"I recently bought [X] from ..., and it remains one of my favorite [Y]."`** (Generic recent-purchase opener + `"remains one of my favorite"`)

### Patterns GPTZero Scored Human (`89% Human` Signals to Preserve)
1. **Conversational Discourse Stances:** Plain spoken linkers at the start of casual clauses (`So,`, `After all,`, `Still,`, `Plus,`).
2. **Exact Real Named Entities:** Keeping specific formal/local entities verbatim (`PT. Indofood CBP Sukses Makmur`, exact shop streets, exact model codes like `Philips MyCare 9W` or `80-gram` + `five signature seasoning sachets`) raises legitimate token perplexity.
3. **Asymmetric Modifier Joining Over Oxford Triads:** Joining qualities unevenly (`quick and tasty as well as budget-friendly`, `cheap, works in three minutes`) scores far more human than crisp textbook triads (`quick, tasty, and budget-friendly`).
4. **Compact Participial / Reduced Adverbial Clauses Where Natural:** Patterns like `if consumed too often` or `Produced by [Real Company], [item specs]...` break uniform `[Subject] + [verb] + [object]` rhythm.

---

## 5-Step Structural Rewrite Recipe (v2.4.0)

### Step 1: Keep Natural Subject Grammar & Plain Literal Verbs (Anti-Paraphrase Lock)
Preserve logical macro flow (`Context -> Core Value -> Caveat -> Wrap-Up`) AND natural grammar:
- **Do NOT drop subjects into fragments** across multiple lines (`"Grabbed..."`, `"Built well..."`, `"Still a..."`). Keep ordinary grammatical sentences (`"I bought..."`, `"It costs..."`).
- **Use plain literal verbs (`costs`, `boils`, `tastes`), NOT paraphraser thesaurus verbs (`sells for`, `leans deeper`, `delivers`, `boasts`)**.
- **Surgical Edit Rule:** If a paragraph already has natural lines, proper entities (`PT. Indofood CBP Sukses Makmur`), and spoken pivots (`So,`, `After all,`), keep those intact and fix ONLY the templated phrases.

### Step 2: Strip the 4 Proven AI Templates & Story Glue
- Replace `"I recently bought X... remains one of my favorite Y"` -> state concrete pickup/usage directly (`Grabbed a pack of Indomie Mi Goreng at the corner minimarket down the block; still ends up in my pantry most weeks.`).
- Replace `"I think this product is super [A] and [B] because..."` -> drop the wrapper and state real numbers/usage plainly (`Costs Rp3,500 a pack and boils in three minutes.`).
- Replace `"Compared to the other brands, it offers a much..."` -> compare grounded specifics (`Next to most brands on that shelf, the sweet-savory soy sauce hits deeper.`).
- Delete standalone `"Four out of five stars, love it!"` / `"Empat bintang!"` -> fold personal verdict naturally or end on the last concrete detail.
- Cut Indonesian causal story-telling glue (`Padahal -> Akhirnya -> Ternyata -> Untungnya`), literary LLM similes (`"seperti ruang tunggu klinik"`), and tidy closing tips (`"harusnya aman asal..."`).

### Step 3: Kill Translationese & Symmetrical Triads
| Template / Calque to Eliminate (EN / ID) | Natural Replacement Strategy |
|---|---|
| `toko serba ada` / generic `convenience store` | Name real shop types (`minimarket`, `warung`, `corner minimarket`). |
| `this product/app/tool is super [A] and [B]` / `produk ini sangat [A] dan [B]` | Name the concrete item and pick one direct upside or concrete price/time spec. |
| Symmetrical Oxford triads (`quick, tasty, and budget-friendly`) | Break symmetry (`quick and tasty as well as budget-friendly` / `enak, murah juga`). |
| `memasaknya hanya membutuhkan waktu` / `memiliki kandungan natrium` | Use plain action verbs and everyday nouns (`rebus tiga menit beres`, `garamnya tinggi`). |

### Step 4: Eliminate Model-Specific LLM Fingerprints
- **ChatGPT tells:** `"not just X, it's Y"` / `"bukan sekadar X, melainkan Y"`, participial tack-ons (`", ensuring peace of mind"`), em-dash clusters, rating exclamations.
- **Gemini tells:** Forced pros-and-cons symmetry, `"students and busy workers"` demographic boilerplate, repeated `"Additionally / Moreover"`, smooth moral endings.
- **Claude tells:** Abstract qualifiers (`"multifaceted"`, `"nuanced"`, `"interplay"`), editorial hedging (`"arguably"`).

### Step 5: Break Monolithic Blocks & Indonesian Neural Sensitivity (`Model 4.2m`)
- Split 6-8 sentence story walls into uneven short paragraphs.
- For casual Indonesian prose, drop textbook verbs (`menghemat`, `bertahan`, `memadai`) and staged openers (`"Soal bentuk,"`). Anchor with real user-supplied phrasing or notes whenever drafting longer Indonesian text for strict `Model 4.2m` checks.

---

## Pre-Finish Check (v2.4.0)
1. **Logical macro order intact:** Intro -> Core -> Caveat -> Ending (not awkwardly scrambled)?
2. **All 4 proven GPTZero AI triggers gone:** No `"this product is super..."`, no `"Compared to the other brands, it offers..."`, no `"remains one of my favorite"`, no `"Four out of five stars, love it!"`?
3. **High-perplexity signals kept:** Real named companies/brands, specific specs, conversational stance starters (`So,`, `After all,`) where natural, and broken `A, B, and C` triads?
4. **Zero story glue, zero literary similes, zero tidy wrap-up bow, zero em-dashes?**
