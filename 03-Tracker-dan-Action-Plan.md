---
tags:
  - martech-hackathon
  - tracker
  - action-plan
  - phase-1
---

# 03 — Tracker & Action Plan Tim `0xAlpha`

> Rencana eksekusi konkret menuju deadline **31 Desember 2026, 23.59 WIB** (Proposal Phase 1) dan persiapan Phase 2–3. Hari ini: **20 Desember 2026** (sisa waktu **11 hari**).

## Status Milestone Besar

- [x] Registrasi Tim `0xAlpha` (`SMH26-QLU3WG`, Universitas Udayana)
- [x] Mengikuti / mengarsipkan Kick Off, Martech Business 101, dan Meta Tech Intro
- [x] Pemilihan & Pengumuman Use Case: **XLSMART (ESTABIZ)**
- [ ] **Phase 1: Riset, Validasi & Submit Proposal PDF** *(Deadline: 31 Des 2026, 23.59 WIB)*
- [ ] Phase 1: Pengumuman Top 24 *(10 Jan 2027)*
- [ ] Phase 2: Mentorship + Video Unlisted Max 15 Menit *(13–18 Jan 2027)*
- [ ] Phase 2: Live Q&A Top 12 *(21–24 Jan 2027)*
- [ ] Phase 3: Hackathon Day Top 6 *(28–29 Jan 2027, Jakarta/BSD)*
- [ ] Phase 4: Grand Finale Pitching Day *(4 Feb 2027, Jakarta)*

---

## Sprint Plan 11 Hari Menuju 31 Desember 2026

### Sprint 1 (20–22 Des) — Riset Lapangan, Audit ESTABIZ & Validasi UMKM (Wajib untuk Skor 15% + 15%)
- [ ] Audit langsung website live `https://estabiz.xlsmart.co.id/id` (katalog paket data bisnis, lisensi SaaS, SIM korporat, Starter Pack, alur pembelian saat ini, celah/friksi UX).
- [ ] Lakukan **mini-riset & interview/survei cepat ke 5–15 pemilik UMKM / pengelola toko / kantor di Bali/Indonesia** (bisa via Google Form + 3–5 wawancara singkat via WA/tatap muka) untuk membuktikan:
  - Berapa lama waktu mereka mencari paket internet/tools bisnis? (*Decision fatigue*)
  - Kanal apa yang paling sering dipakai sehari-hari? (*WhatsApp-first*)
  - Seberapa sering bingung membedakan produk digital instan vs pengiriman fisik SIM/Starter Pack?
  - Apakah mereka lebih nyaman konsultasi & checkout langsung di WhatsApp vs web marketplace?
- [ ] Dokumentasikan temuan wawancara/survei (kutipan anonim, persentase hasil survei, foto/screenshot bukti jika ada) untuk dimasukkan ke **Bab 4 (Target Persona)** dan **Bab 8 (Appendix)** — *poin krusial dari Indra Purnama (AIBI)*.
- [ ] Cek apakah ada **Martech Mentor Video Challenge** yang masih dibuka untuk klaim poin tambahan (`200 poin` tim) + pantau pengumuman catch-up meeting di grup WA.

### Sprint 2 (23–25 Des) — Desain Solusi, Arsitektur Teknis & Model Dampak KPI
- [ ] Finalisasi **Target Persona 2 Sisi** (Pembeli UMKM/Enterprise + Staf Sales/CS/Logistik B2B XLSMART).
- [ ] Petakan **End-to-End Customer Engagement Loop (6 Tahap)** spesifik untuk ESTABIZ (lihat [[04-Use-Case-XLSMART-ESTABIZ]]).
- [ ] Rancang **Arsitektur Sistem & Integrasi** (WhatsApp Business API + Meta Business Agent + WhatsApp Flows + Catalog + Connector Hub ke ESTABIZ Order/CRM + Payment Gateway/QRIS + 3PL Tracking + Grounded RAG/KB + Human Handoff).
- [ ] Buat perhitungan **Business Impact (KPI & Estimasi Finansial Rupiah)**: asumsi terukur berbasis data publik UMKM Indonesia & benchmark open rate WhatsApp (`98%` vs email `20%`), pengurangan *cart abandonment*, kenaikan *repeat purchase*, dan efisiensi *cost-to-serve*.

### Sprint 3 (26–28 Des) — Penulisan Draft Bab 2–7 & Pembuatan Diagram Visual
- [ ] Tulis **Bab 2: Problem Statement & Market Opportunity** (berbasis data + riset lapangan + potensi perluasan ke ekosistem B2B Telco/UMKM nasional).
- [ ] Tulis **Bab 3: Strategic Solution (Meta Business Agent)** (fitur + *value proposition* jelas).
- [ ] Tulis **Bab 4: Target Persona & User Journey Blueprint** (sertakan bukti validasi wawancara/survei & skenario *escalation* ke manusia).
- [ ] Tulis **Bab 5: Technical Feasibility & Ecosystem Architecture** (narasi + diagram arsitektur + guardrails anti-halusinasi + kepatuhan ISO 27001/AI Disclosure).
- [ ] Tulis **Bab 6: Seamless GTM & Customer Journey** (fase pilot/MVP UMKM Bali/Jabodetabek → mitigasi risiko adopsi staf & user → full scale).
- [ ] Tulis **Bab 7: Business Impact (KPIs)** (tabel KPI sebelum vs sesudah + konversi ke nilai Rupiah/ROI).
- [ ] Buat minimal **3 diagram bersih & terbaca**:
  1. ESTABIZ 6-Stage WhatsApp Customer Engagement Loop
  2. Dual-Persona User Journey & Human Handoff Blueprint
  3. Technical & Ecosystem Integration Architecture (termasuk Connector Hub & Grounded KB)
- [ ] Susun **Bab 8: Appendix** (UI mockup percakapan WhatsApp/Flows, tabel data riset/kuesioner UMKM, asumsi perhitungan KPI, daftar pustaka/referensi).

### Sprint 4 (29–30 Des) — Executive Summary, Polishing & Quality Control
- [ ] Tulis **Bab 1: Executive Summary** paling akhir setelah Bab 2–7 selesai.
- [ ] Review orisinalitas bahasa (pastikan tidak berbau AI generik; gunakan bahasa Indonesia atau Inggris yang tajam, ringkas, berbasis bukti).
- [ ] Audit terhadap **8 Kriteria Penilaian** di [[05-Struktur-Proposal-dan-Strategi-Penilaian]].
- [ ] Audit teknis format PDF:
  - [ ] Ukuran **A4 Portrait**
  - [ ] Jumlah halaman isi utama (Bab 1–7) tepat **8–10 halaman** (tidak termasuk Cover & Appendix)
  - [ ] Font isi **>= 10 pt**, line spacing **1.5**
  - [ ] Cover mencantumkan logo Martech Hackathon, 1ENGAGE, Meta + identitas `0xAlpha` / `SMH26-QLU3WG` / `Universitas Udayana` / `XLSMART`
  - [ ] Ukuran file PDF **<= 10 MB**
  - [ ] Nama file persis: **`SMH26-QLU3WG_Universitas Udayana_XLSMART.pdf`**

### Submit Day (Maks. 31 Des 2026, Pagi/Siang — Jangan Mepet 23.59 WIB!)
- [ ] Upload `SMH26-QLU3WG_Universitas Udayana_XLSMART.pdf` ke https://event.1engage.ai/martechhack2026 sebelum sore hari 31 Desember 2026 untuk menghindari kendala server malam tahun baru.
- [ ] Simpan bukti konfirmasi submission.
