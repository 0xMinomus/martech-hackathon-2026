---
tags:
  - martech-hackathon
  - proposal
  - scoring
  - strategy
  - jury-tips
---

# 05 — Struktur Proposal & Strategi Penilaian Juri

> Panduan langsung untuk menulis **Proposal Phase 1 (8–10 halaman A4)** agar selaras 100% dengan rubrik juri dan *insight* eksplisit dari **AIBI (Indra Purnama)**, **1ENGAGE (Steven Shih & Indra Alamsyah)**, dan **Meta (Putra Arians)**.

## 1. Bobot Penilaian Resmi (Total 100%)

| No | Kriteria Penilaian | Bobot | Bab Proposal Terkait | Target Bukti yang Dicari Juri |
| :---: | :--- | :---: | :--- | :--- |
| 1 | **Problem & User Insight** | **15%** | Bab 2 & Bab 4 | Pain point berbasis data + bukti riset/interview user nyata, bukan asumsi |
| 2 | **Solution & Value Proposition** | **20%** | Bab 1 & Bab 3 | *Bobot terbesar!* Solusi tajam menjawab masalah + manfaat nyata bagi user & bisnis |
| 3 | **Meta Technology Implementation** | **15%** | Bab 3 & Bab 5 | Kedalaman pakai WhatsApp + Meta Business Agent (bukan sekadar notifikasi tempelan) |
| 4 | **Market Opportunity** | **10%** | Bab 2 | Ukuran pasar B2B/UMKM & potensi skalabilitas di luar 1 unit bisnis |
| 5 | **Business Model & Measurable Impact** | **15%** | Bab 7 | KPI jelas, sebelum vs sesudah, dampak non-finansial dikonversi ke nilai Rupiah |
| 6 | **Adoption Strategy** | **10%** | Bab 6 | Strategi Go-To-Market, pilot MVP, mitigasi risiko migrasi staf & user |
| 7 | **Feasibility & Implementation Plan** | **10%** | Bab 5 & Bab 6 | Arsitektur teknis masuk akal, *grounded KB* anti-halusinasi, tahapan eksekusi jelas |
| 8 | **Team & Proposal Quality** | **5%** | Cover, Seluruh Bab, Bab 8 | Penulisan orisinal, diagram jelas, rapi, patuh format 8–10 halaman |

---

## 2. Blueprint 8 Bagian Proposal & Panduan Isi

> **Aturan Format Wajib:** A4 Portrait · **8–10 halaman** (*tidak termasuk Cover & Appendix*) · Font min. **10 pt** · Spasi **1.5** · PDF maks. **10 MB** · Nama file: `SMH26-QLU3WG_Universitas Udayana_XLSMART.pdf`.

### 1. Executive Summary *(Tulis paling akhir!)*
- Memosisikan **Meta Business Agent di WhatsApp** sebagai mesin pertumbuhan AI untuk **ESTABIZ (XLSMART)** dengan *value proposition* yang tegas.
- Merangkum masalah inti (*decision fatigue* & kanal digital-fisik terpecah), solusi 6-stage loop, arsitektur singkat, GTM pilot, dan proyeksi dampak bisnis (KPI/ROI).
- *Tips Indra Purnama (AIBI):* Meskipun diletakkan di halaman 1, **tulis bab ini paling terakhir** setelah Bab 2–7 selesai agar konsisten dan padat.

### 2. Problem Statement & Market Opportunity
- Paparkan masalah nyata pelanggan B2B/UMKM di ESTABIZ dengan data pendukung (mengapa katalog web tradisional & kanal terpisah gagal menyelesaikan kebutuhan UMKM yang *WhatsApp-first*).
- Jelaskan mengapa **AI native di WhatsApp** unggul (penetrasi WhatsApp >230 juta user di Indonesia, open rate **98%** vs email **20%**, tanpa perlu unduh aplikasi baru).
- Hitung **Market Opportunity** (TAM/SAM/SOM UMKM & B2B digital Indonesia) dan tunjukkan bahwa model solusi ini **skalabel ke unit bisnis/sektor B2B lain**, bukan hanya berhenti di satu produk.

### 3. Strategic Solution: The Meta Business Agent
- Jelaskan konsep solusi untuk **6-stage Customer Engagement Loop** ESTABIZ secara hiper-personal, 24/7, *conversational commerce*, dan pemecahan masalah otomatis.
- **Jangan hanya daftar fitur!** Untuk setiap fitur, wajib jelaskan **Value Proposition & Benefit** bagi dua pihak: pelanggan (waktu pilih lebih singkat, 1 thread digital+fisik) dan bisnis XLSMART (konversi naik, *cart abandonment* turun, *cost-to-serve* turun).
- Jaga cakupan agar **realistis** untuk diimplementasikan bertahap (MVP hingga *full scale*).

### 4. Target Persona & User Journey Blueprint
- Buat **Dual Persona** *(poin penting dari Indra Purnama AIBI)*:
  1. **Customer Persona:** Pemilik UMKM / penanggung jawab operasional B2B (mis. pemilik kedai kopi / distributor lokal dengan 5–25 karyawan).
  2. **Internal Staff Persona:** Account Executive / Customer Support B2B XLSMART yang menerima *warm handoff* saat kasus kompleks atau deal enterprise.
- Lampirkan **bukti validasi lapangan** (hasil wawancara/survei UMKM yang dilakukan tim `0xAlpha`) — **juri menghargai validasi nyata jauh di atas asumsi**.
- Gambarkan **End-to-End WhatsApp User Journey** melintasi 6 tahap + alur **Human Escalation / Handoff** yang mulus (termasuk titik *touchpoint* fisik/eksternal bila ada).

### 5. Technical Feasibility & Ecosystem Architecture
- Gabungkan narasi dengan **Diagram Arsitektur Ekosistem** yang jelas.
- Jelaskan integrasi dengan:
  - **Meta Business Agent & WhatsApp Business Platform** (Catalog, WhatsApp Flows, Template Messages, Interactive Messages).
  - **Backend ESTABIZ** (CRM, Product & Pricing Engine, Provisioning Paket Digital Instan, OMS & 3PL Logistik untuk SIM fisik) melalui **Connector Hub** (tanpa membongkar sistem existing / *no rip-and-replace*).
  - **Payment Gateway** (QRIS, VA, Kartu).
  - **Grounded Knowledge Base (RAG / Katalog Terstruktur)** + *guardrails* untuk **mencegah halusinasi harga/spesifikasi produk**.
  - **Keamanan & Kepatuhan:** ISO 27001, enkripsi data, *AI disclosure*, opt-in/mute user, serta kepatuhan guardrails anti-spam Meta.

### 6. Seamless Go-To-Market (GTM) & Customer Journey
- Rancang rollout bertahap agar risiko implementasi rendah:
  - **Fase 1 (MVP & Pilot):** Uji coba terbatas pada segmen UMKM tertentu + produk prioritas (mis. paket data + Starter Pack), validasi akurasi KB dan tingkat konversi.
  - **Fase 2 (Expansion & Campaign):** Aktivasi iklan Click-to-WhatsApp, QR di kemasan/outlet, integrasi penuh 3PL & CRM.
  - **Fase 3 (Full-Scale Engagement Loop):** Otomasi *cross-sell/upsell* & *renewal* berbasis *cross-session memory*.
- Jelaskan **strategi adopsi internal (Change Management)**: bagaimana staf CS/sales XLSMART bermigrasi menggunakan dashboard handoff tanpa hambatan.

### 7. Business Impact (KPIs)
- Sajikan tabel KPI yang terukur (**Baseline / Before vs Target / After**):
  - *Marketing & Conversion:* Funnel conversion rate, Average Order Value (AOV), Cart Recovery Rate, Repeat Purchase Rate.
  - *Operational & Cost-to-Serve:* Response time (jam → detik), Call/Ticket Deflection Rate, Cost-to-Serve per order/tiket, CSAT.
- **Konversikan dampak non-finansial ke angka finansial (Rupiah)** *(instruksi eksplisit Indra Purnama AIBI)* — misalnya penghematan jam kerja agen CS × biaya per tiket, atau tambahan GMV dari pemulihan *abandoned cart*.

### 8. Appendix *(Di luar batas 8–10 halaman)*
- UI/UX Mockup percakapan WhatsApp (rekomendasi produk, WhatsApp Flows, checkout QRIS, pelacakan resi SIM fisik, *human handoff*).
- Peta integrasi teknis / alur data / skema webhook detail.
- Hasil mentah / ringkasan instrumen validasi (kuesioner & catatan interview UMKM).
- Rumus & asumsi detail perhitungan KPI finansial + daftar referensi sumber data.

---

## 3. Checklist "Hal-Hal Kecil Penentu Skor Tinggi" (Dari 3 Sesi Video)

1. **Marketing adalah Sains yang Terukur (Steven Shih, 1ENGAGE):** Setiap ide kampanye wajib punya metrik funnel & *conversion ratio*, bukan sekadar ide kreatif tanpa cara ukur.
2. **Real-Life Human Experience adalah "Premium Luxury" (Steven Shih):** Jangan desain bot yang terasa kaku/robotik 100%; pastikan *tone* empatik dan jalur **eskalasi ke manusia** terasa alami agar pelanggan tetap merasakan sentuhan manusia.
3. **WhatsApp = Main Channel, bukan Last-Mile Notification (Steven Shih & Indra Alamsyah):** Hindari arsitektur di mana seluruh logika terjadi di luar lalu WhatsApp hanya dipakai mengirim pengingat tagihan/resi di akhir.
4. **Struktur Narasi Problem → Solution → Result (Putra Arians, Meta):** Gunakan pola ini saat menyajikan skenario maupun studi kasus di proposal.
5. **Dual-Persona + Bukti Validasi (Indra Purnama, AIBI):** Juri langsung mencari apakah tim turun ke lapangan memvalidasi masalah ke user nyata atau sekadar mengarang di kamar.
6. **Kuantifikasi Non-Finansial ke Rupiah (Indra Purnama, AIBI):** Juri eksekutif Sinar Mas & VC (SMDV, East Ventures) menilai seberapa besar nilai bisnis nyata dalam Rupiah/ROI.
7. **Narasi + Diagram Seimbang (Indra Purnama, AIBI):** Halaman penuh teks padat menyulitkan juri; tiap bab strategis sebaiknya dibantu diagram/tabel ringkas yang tajam.
8. **Orisinalitas Tulisan (Indra Purnama, AIBI):** Jangan copy-paste keluaran AI mentah. Tulis dengan argumen spesifik ke konteks ESTABIZ dan data riset tim sendiri.
9. **Kreativitas Cover Jangan Menutupi Substansi (Indra Alamsyah):** Desain bersih dan profesional lebih baik daripada layout terlalu ramai sampai teks inti susah dibaca.
10. **Pemanfaatan Fitur Asli Ekosistem Meta (Steven Shih & Putra Arians):** Sebutkan secara akurat penggunaan *Blue Tick Verified*, *Product Catalog*, *WhatsApp Flows*, *Cross-Session Memory*, *Connector Hub*, *AI Disclosure & Mute Control*, serta *Meta Anti-Spam Guardrails*.
