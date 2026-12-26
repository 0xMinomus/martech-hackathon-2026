---
tags:
  - martech-hackathon
  - 0xAlpha
  - core-idea
  - problem-statement
status: locked
updated: 2026-12-26
---

# 01 — Ide Utama & Problem Statement Resmi (`0xAlpha`)

> Dokumen pengunci arah solusi tim **0xAlpha** (`SMH26-QLU3WG`) untuk Use Case **ESTABIZ by XLSMART**. Seluruh penulisan Bab 1–8 proposal wajib mengacu ke kerangka ini.

---

## Judul Proposal & Nama Solusi Resmi

- **Nama Solusi:** **BizGuide by ESTABIZ**
- **Judul Proposal (Cover):**
  > **BizGuide by ESTABIZ: Konsultasi, Transaksi, dan Retensi B2B Terpadu di WhatsApp untuk UMKM Indonesia**

---

## 1. Kalimat Inti Problem Statement (*Core Framing*)

> **Bagaimana ESTABIZ (XLSMART) dapat memanfaatkan Meta Business Agent di WhatsApp sebagai konsultan dan kanal transaksi utama agar pelaku UMKM dan B2B terbebas dari *decision fatigue* serta fragmentasi layanan digital–fisik, sehingga mampu bertransaksi dan melakukan pembelian berulang secara mulus di seluruh 6 tahap *Customer Engagement Loop*?**

---

## 2. Rincian 3 Akar Masalah (Fondasi Bab 2)

1. ***Decision Fatigue* & Risiko Salah Pilih SKU pada Katalog Web Self-Service**
   - Pemilik UMKM (terutama yang belum *go digital*) tidak punya waktu membandingkan puluhan paket konektivitas dan SaaS di web.
   - **Bukti audit live `estabiz.xlsmart.co.id`:** Banyak aturan tersembunyi antar-SKU — mis. risiko salah beli *Kaspersky Plus* (Rp 329rb, khusus pribadi) padahal butuh *KSOS* (Rp 5,425jt, khusus bisnis), syarat minimal 10 lisensi pada *GajiHub*, serta SLA aktivasi 48 jam kerja pada *Zoom Workplace*. Tanpa panduan konsultatif, pembeli bingung atau batal checkout.
   - **Bukti lapangan (diisi setelah wawancara):** *"[X dari Y pemilik UMKM mengaku bingung memilih paket internet/SaaS bisnis lewat web tanpa dibantu chat langsung]."*

2. **Kanal Terpecah Antara Produk Digital (Instan) dan Produk Fisik (Logistik)**
   - ESTABIZ menjual dua tipe delivery berbeda: produk digital aktif instan/provisioning email (*eSIM, kuota, Google Workspace, Kledo, GajiHub*) dan produk fisik butuh alamat serta kurir (*Corporate SIM & Starter Pack*).
   - Alur terpisah di web memicu friksi checkout, tingginya **abandoned cart**, serta putusnya pengalaman pascabeli (harus bolak-balik kanal untuk aktivasi lisensi vs cek resi pengiriman SIM).

3. **Kesenjangan Perilaku Kanal (*Web-First* vs *WhatsApp-First*) & Hilangnya *Repeat Purchase***
   - Mayoritas dari 64–65+ juta UMKM Indonesia (~25,2 juta baru masuk ekosistem digital) berbisnis di **WhatsApp** (>230 juta pengguna, *open rate* 98% vs email 20%), bukan memantau marketplace web B2B.
   - Saat masa aktif kuota/lisensi tahunan hampir habis atau tim usaha bertambah, ketiadaan interaksi proaktif di kanal harian membuat **repeat purchase & potensi upsell hilang**, sementara penanganan manual membuat *cost-to-serve* tinggi.

---

## 3. Konsep Solusi Utama: **BizGuide by ESTABIZ** di WhatsApp

### Inti MVP (Diferensiator Utama)
1. **Konsultan Bundling 3-Pertanyaan (Anti-Decision-Fatigue & Anti-Salah-SKU):**
   - MBA menanyakan 3 hal singkat (jenis usaha, jumlah karyawan, kebutuhan utama) → merekomendasikan 1–2 paket bundling terkurasi + simulasi hemat biaya.
   - *Guardrail Grounded KB:* Mencegah salah beli SKU (membedakan paket personal vs bisnis, cek minimal lisensi, info SLA aktivasi sejak awal).
2. **One-Thread Hybrid Checkout (Digital Instan + Logistik Fisik 1 Keranjang):**
   - Pelanggan mengisi data usaha/alamat via **WhatsApp Flows** dan bayar **QRIS/VA** tanpa pindah kanal.
   - *Connector Hub* memecah order di backend: aktivasi instan + invoice PDF untuk produk digital, sekaligus pelacakan resi kurir 3PL *real-time* untuk SIM/Starter Pack dalam thread yang sama.

### Pilar Pelengkap 6-Stage Loop
3. **Sinergi `ESTA geo` × `ESTA ads` → Click-to-WhatsApp (Stage 1 Awareness):** Akuisisi klaster UMKM potensial langsung ke chat WhatsApp verified.
4. **Smart B2B Lead Qualifier + Warm Human Handoff (Stage 3 & 5):** UMKM kecil ditangani end-to-end oleh AI; prospek menengah/enterprise atau kendala kompleks di-handoff mulus ke *Account Executive* XLSMART dengan ringkasan konteks penuh.
5. **Proactive Renewal & Growth Upsell Radar (Stage 6 Re-Engagement):** Memanfaatkan *Cross-Session Memory* untuk pengingat perpanjangan H-3/H-1 (*1-tap renewal*) dan *cross-sell* saat tim usaha tumbuh, sesuai *anti-spam guardrails* Meta.

---

## 4. Aturan Saring Temuan Wawancara Baru
- **Masih di domain ESTABIZ + bisa di WhatsApp** (mis. butuh invoice PDF pembukuan, panduan aktivasi) → masukkan ke fitur MVP Bab 3 & 5.
- **Relevan ke ESTABIZ tapi berat untuk MVP** (mis. bayar tempo/kredit B2B, integrasi ERP penuh) → masukkan ke Roadmap Fase 2–3 (Bab 6) / Human Handoff.
- **Di luar domain ESTABIZ/MarTech** → catat hanya sebagai konteks kesibukan UMKM.
