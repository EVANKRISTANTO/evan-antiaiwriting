# evan-antiaiwriting

Skill penulisan alami berbahasa **Indonesia & Inggris** untuk menghasilkan tulisan yang terbebas dari sidik jari AI (ChatGPT, Gemini, Claude), aman untuk **Tugas Kuliah S1-S3 / Skripsi**, tahan deteksi **AI Generated & AI Paraphrase** (seperti GPTZero), serta otomatis aktif di setiap percakapan.

Dikembangkan dan disempurnakan oleh **evankristanto** untuk pasangan langsung bersama web checker lokal [Telisik AI Detector](https://aidetector.rapticov.net/).

---

## Fitur Utama (v2.8.2)

1. **Auto-Trigger di Setiap Chat**
   Langsung bekerja otomatis pada setiap obrolan, tanya jawab, penjelasan teknis, draf artikel, hingga revisi naskah tanpa perlu dipanggil ulang secara manual. Jawaban langsung ke inti masalah tanpa pembuka basa-basi chatbot (*"Tentu saja!"*, *"Great question!"*, *"Semoga membantu!"*).
2. **Mode Tugas Kuliah S1-S3 (`references/academic-humanization.md`)**
   Menjaga ragam ilmiah formal **EYD V** / bahasa Inggris akademik tanpa bahasa gaul, mengunci seluruh sitasi `(Penulis, Tahun)`, `et al.`, dan angka statistik agar tidak berubah, serta melarang pengulangan pembuka paragraf mekanis (*"Selain itu"*, *"Oleh karena itu"*, *"Berdasarkan uraian di atas"*).
3. **Research-Backed Anti-Paraphrase (`v2.8.2`)**
   Disusun dari temuan riset **GPTZero (`Model 5.0b` & `4.2m`)**, **`DivEye` (`arXiv:2509.18880`)**, **`SICO`**, **`PADBen`**, **`PASTED`**, riset bias **RLHF**, serta **8 uji forensik langsung**: memblokir jebakan *"Manufactured Casualness"* RLHF (`"Honestly,"`, `"To be fair,"`, `"Jujur ya,"`) yang memicu **`100% AI Generated`**, menjaga *Zero-Seam Register Lock* (`0% AI Paraphrased`), menerapkan **`TTR Guard` + `Burstiness Lock`** (terbukti mengembalikan skor **`Human 89%`** dan memutihkan kalimat tengah di GPTZero), mengganti slogan rating & pembuka klise, serta melarang properti fiktif ala LLM pada teks Indonesia `Model 4.2m`.
4. **Mode Kejelasan Bersyarat (Perumpamaan & "Bahasa Bayi")**
   - **Perumpamaan Harian:** Otomatis memberi analogi kehidupan sehari-hari yang konkret (`1-3` kalimat) ketika Anda bertanya *"contohnya apa?"*, *"kasih perumpamaan"*, atau *"maksudnya gimana?"*.
   - **Mode Bahasa Bayi (Khusus Saat Diminta):** Hanya aktif bila Anda meminta secara eksplisit (*"bahasa bayi"*, *"jelasin kayak ke anak kecil"*, *"versi paling gampang"*, *"ELI5"*). Memakai kalimat pendek di bawah `12` kata dan istilah rumah tangga yang mudah dicerna tanpa kesan menggurui.
5. **Bebas Tanda Pisah Panjang (Zero Em-Dash) & Zero Fakta Palsu**
   Tidak mengarang statistik, testimonial, atau sitasi fiktif, serta menandai klaim tak berdasar dengan `[lengkapi rujukan spesifik]`.

---

## Cara Pakai di Google Gemini Browser (`gemini.google.com`)

Gemini Web mendukung fitur **Custom Skills** melalui unggahan folder. Seluruh file di dalam rilis `.zip` paket ini sudah berisi format `.md` murni sehingga langsung diterima oleh Gemini Browser.

### Langkah Pemasangan (Upload Folder Setelah Extract)
1. Buka halaman [Releases](https://github.com/EVANKRISTANTO/evan-antiaiwriting/releases/latest) dan unduh file **`evan-antiaiwriting-v2.8.2.zip`**.
2. **Extract / Unzip** file tersebut di komputer Anda (misalnya memakai klik kanan **Extract All...** di Windows Explorer) hingga terbentuk folder bernama **`evan-antiaiwriting`** yang di dalamnya terdapat `SKILL.md` dan folder `references/`.
3. Buka [https://gemini.google.com/customize/skills](https://gemini.google.com/customize/skills) di browser.
4. Klik tombol **Create** -> pilih unggah/impor skill hingga muncul jendela **Upload skill** (*Drag, or select files or a folder*).
5. Klik tulisan **`folder`** (jangan pilih file `.zip`-nya langsung), lalu pilih folder **`evan-antiaiwriting`** hasil ekstrak tadi.
6. Pastikan tidak ada peringatan error (nama `evan-antiaiwriting` sudah berformat *kebab-case* dan seluruh isinya `.md`), lalu klik **Continue** dan aktifkan skill-nya.

### Contoh Perintah Siap Pakai di Chat Gemini
- **Obrolan Normal (Otomatis Aktif):**
  Tanya apa saja seperti biasa; balasan akan langsung ke inti tanpa gaya robot.
- **Minta Contoh / Perumpamaan:**
  > *"Kenapa parafrase ganti sinonim masih ketahuan GPTZero? Contohnya apa pakai perumpamaan?"*
- **Minta Penjelasan Sangat Sederhana ("Bahasa Bayi"):**
  > *"Jelasin apa itu reverse proxy pakai bahasa bayi yang paling gampang."*
- **Revisi Tugas Kuliah / Skripsi (Mode Akademik):**
  > *"Rapikan paragraf bab 2 skripsi berikut agar bebas pola AI dan parafrase, jaga EYD V formal, jangan ubah sitasi maupun angkanya: [tempel paragraf]"*
- **Revisi Ulasan / Artikel / Blog (Anti-GPTZero):**
  > *"Tulis ulang naskah ini pakai protokol anti-parafrase di skill evan-antiaiwriting. Tambahkan detail nyata ini: [isi 1 pengalaman Anda]."*

---

## Cara Pakai di Platform Lain

### 1. Antigravity / Gemini CLI / Claude Code / Codex / OpenClaw
Salin folder `evan-antiaiwriting` ke direktori skills agen Anda, atau clone langsung dari GitHub:
```bash
git clone https://github.com/EVANKRISTANTO/evan-antiaiwriting.git ~/.gemini/config/skills/evan-antiaiwriting
```
*(Untuk cross-runtime CLI seperti Codex / Copilot CLI / Gemini CLI, dapat juga ditempatkan di `~/.agents/skills/evan-antiaiwriting`.)*

### 2. ChatGPT / Claude Web Projects
1. Buat Project / Custom GPT baru.
2. Unggah **`SKILL.md`** bersama **`references/academic-humanization.md`** dan **`references/gptzero-anti-paraphrase.md`** ke bagian *Project Knowledge / Instructions*.
3. Gunakan prompt singkat: *"Ikuti instruksi di SKILL.md dan file referensi yang sesuai untuk setiap respons atau revisi teks."*

### 3. Uji Lokal dengan Telisik Web Checker
Setelah menulis atau merevisi draf menggunakan skill ini, Anda bisa memeriksanya langsung secara lokal dan gratis di [https://aidetector.rapticov.net/](https://aidetector.rapticov.net/) untuk melihat skor kemiripan pola AI, risiko *Parafrase AI*, variasi panjang kalimat, dan saran kata pengganti tanpa mengirim teks ke server luar.

---

## Struktur Isi Paket

```text
evan-antiaiwriting/
├── SKILL.md                               # Instruksi utama, auto-trigger, mode bersyarat & Mode Router
├── README.md                              # Dokumentasi pemasangan & pemakaian lengkap
├── CHANGELOG.md                           # Riwayat pembaruan versi
└── references/
    ├── academic-humanization.md           # Panduan Tugas Kuliah S1-S3, Skripsi & Makalah (ID & EN)
    ├── gptzero-anti-paraphrase.md         # Protokol 5 langkah bypass GPTZero AI & Paraphrase
    ├── humanizer-and-lynote-matrix.md     # Gabungan Humanizer + Lynote + Antislop + Local ID Voice
    ├── research-backed-anti-paraphrase.md # Riset GPTZero 5.0b/4.2m, DivEye, SICO, PADBen & PASTED
    ├── web-and-ui-copy.md                 # Panduan copywriting website, SaaS & microcopy UI
    ├── sticky-sentences-expanded.md       # Teknik ritme & penguatan kalimat utama
    ├── justin-mikolay-style.md            # Referensi esai ringkas (Discovery by Deletion)
    ├── one-thing-better-style.md          # Referensi analisis keputusan & trade-off
    ├── packy-mccormick-style.md           # Referensi ulasan bisnis/teknologi mendalam
    ├── pirate-wires-style.md              # Referensi opini tajam/editorial (non-akademik)
    └── pirate-wires-examples.md           # Contoh kalimat editorial
```

---

## Credits

Improved and maintained by **evankristanto** ([github.com/EVANKRISTANTO](https://github.com/EVANKRISTANTO)).
