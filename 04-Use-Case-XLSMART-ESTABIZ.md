---
tags:
  - martech-hackathon
  - use-case
  - xlsmart
  - estabiz
  - b2b
  - umkm
---

# 04 — Use Case Pilihan: XLSMART (`ESTABIZ`)

> Dokumen bedah mendalam use case resmi tim **0xAlpha** (`SMH26-QLU3WG`): **ESTABIZ by XLSMART**. Lihat juga riset korporasi & harga aktual di [[09-Riset-Mendalam-XLSMART-dan-ESTABIZ]].

## 1. Profil Bisnis & Produk (`ESTABIZ by XLSMART`)

- **Website:** https://estabiz.xlsmart.co.id/id
- **Platform:** Marketplace digital B2B terintegrasi milik **XLSMART for Business** yang memungkinkan pemilik usaha menemukan, membeli, dan mengelola produk telekomunikasi serta solusi operasional bisnis dalam satu tempat.
- **Kategori Produk (2 Jalur Delivery yang Berbeda):**
  1. **Digital Products (Instant):** Paket data bisnis dan lisensi layanan digital/SaaS produktivitas *(dalam Kick Off disebut pula contoh produk operasional digital B2B untuk mendukung kerja bisnis)* yang **aktif seketika setelah pembayaran**.
  2. **Physical Products (Logistics):** Kartu SIM korporat (*corporate SIM cards*) dan **XLSMART Starter Packs** yang harus **dikirim secara fisik melalui logistik** ke alamat usaha pelanggan.

---

## 2. Target Segmen Pelanggan

- **Who:** Pemilik usaha lintas skala di Indonesia: **UMKM (SMEs)**, bisnis menengah (*medium*), dan korporasi besar (*large enterprises*).
- **Core High-Volume Segment:** **UMKM / SMEs** — segmen dengan volume tertinggi yang perilaku komunikasinya sangat **`WhatsApp-first`**.
- **Needs:** Solusi telekomunikasi dan digital yang cepat, andal, praktis, dan tidak menyita waktu operasional harian pemilik usaha.

---

## 3. Problem Statement Resmi & Pain Points

> **Challenge Statement Resmi (Guidebook):**
> *"How might ESTABIZ use an AI-powered Meta Business Agent on WhatsApp to give preference-based product recommendations and guide B2B customers through the entire 6-stage loop?"*

### Dua Pain Point Utama dari Guidebook
1. **Decision Fatigue (Kelelahan Memilih):**
   - Pemilik usaha yang membuka katalog web tradisional bingung membandingkan banyak SKU paket data, lisensi digital, dan paket korporat.
   - Mereka tidak punya waktu membaca spesifikasi panjang dan menginginkan **rekomendasi cepat yang disesuaikan dengan ukuran usaha, jumlah karyawan, serta kebutuhan operasional harian mereka**.
2. **Fragmented Channels (Kanal Terpecah Antara Digital & Fisik):**
   - Pembelian/top-up paket digital yang bersifat instan dan pemesanan SIM fisik yang butuh pengisian alamat & pelacakan logistik sering terpisah atau menimbulkan friksi di web.
   - Akibatnya: **friksi alur belanja, *abandoned carts* (keranjang ditinggalkan), dan hilangnya *repeat purchase* (pembelian berulang / perpanjangan paket)**.

### Penekanan Tambahan dari Sesi Kick Off (Indra Alamsyah)
- Tantangan paling berat ada pada **UMKM yang belum *go digital*** atau belum terbiasa menggunakan tools digital B2B: bagaimana membuat kampanye dan alur konsultasi di WhatsApp sehingga mereka **paham manfaat produk digital ESTABIZ** dan **mau bertransaksi langsung di WhatsApp** tanpa harus belajar UI web marketplace yang kompleks.

---

## 4. Pemetaan Solusi ke 6-Stage Customer Engagement Loop (Wajib!)

> Challenge statement ESTABIZ secara eksplisit meminta solusi mencakup **seluruh 6 tahap Customer Engagement Loop**. Di bawah ini rancangan pemetaan yang sangat kuat untuk **Bab 3** dan **Bab 4** proposal:

| Tahap Loop | Mekanisme di WhatsApp + Meta Business Agent (MBA) untuk ESTABIZ | Fitur Meta / Ekosistem yang Dipakai |
| :--- | :--- | :--- |
| **1. Awareness** | Pelaku UMKM/B2B melihat iklan *Click-to-WhatsApp* (IG/FB) atau QR di kemasan Starter Pack / acara UMKM, lalu masuk ke akun WhatsApp resmi **centang biru (Verified)** ESTABIZ. MBA menyapa dengan *brand storytelling* singkat + *AI transparency notice*. | Click-to-WhatsApp Ads, Blue Tick Verified Business Account, In-thread rich media |
| **2. Discovery** | MBA melakukan **profiling cepat berbasis preferensi** (skala usaha: mikro/kecil/menengah, jumlah karyawan, butuh internet kantor/SIM karyawan/tools digital). Lalu menyajikan **rekomendasi SKU terkurasi** (bukan daftar katalog mentah) agar *decision fatigue* hilang. | Meta Business Agent (conversational profiling), WhatsApp Product Catalog / Multi-Product Message |
| **3. Consideration** | Pelaku usaha bisa bertanya bebas 24/7 dalam bahasa natural (*"Kalau tim lapangan 8 orang lebih hemat paket A atau B?"*). MBA menjawab akurat dari *grounded knowledge base* (harga, kuota, syarat korporat), membuat simulasi hemat biaya, dan mengirim **nudge lembut jika keranjang ditinggalkan (*abandoned cart*)**. | MBA Grounded FAQ/KB, Interactive Comparison Cards, Cross-session Memory, Cart Reminder |
| **4. Purchase** | **Hybrid Checkout (Digital + Fisik dalam 1 Thread):**<br>• *Produk Digital:* pilih SKU → verifikasi nomor/NPWP/data bisnis via **WhatsApp Flows** → bayar via **QRIS / Payment Gateway** → aktivasi instan + invoice PDF di chat.<br>• *Produk Fisik (SIM/Starter Pack):* input/pin alamat usaha via **Send Location / Flows** → pilih kurir → bayar → order logistik otomatis dibuat. | WhatsApp Flows (native form tanpa tanya satu-satu), Payment Gateway / QRIS in-thread, Send Location |
| **5. Post Purchase** | Penyatuan kanal pascabeli dalam 1 thread: notifikasi status aktivasi lisensi/paket data instan sekaligus **pelacakan resi pengiriman SIM fisik secara real-time**; plus bantuan aktivasi/onboarding penggunaan paket/tools dan **eskalasi mulus ke Human Account Manager/CS** untuk kasus kompleks atau deal enterprise bernilai besar. | Order/3PL Tracking Webhook, Interactive CSAT, Intelligent Human Handoff (dengan ringkasan konteks penuh) |
| **6. Re-Engagement** | MBA menyimpan **cross-session memory** masa aktif paket dan riwayat order. Menjelang masa habis paket (mis. H-3/H-1) atau saat bisnis bertumbuh, MBA mengirim pengingat perpanjangan **1-tap renewal** dan **upsell/cross-sell** (mis. sudah beli SIM Starter Pack → tawarkan paket data tim atau lisensi digital tambahan) dengan mematuhi *guardrails* frekuensi pesan Meta. | Cross-session Memory, Proactive Template Messages (Utility/Marketing), Opt-out/Mute control |

---

## 5. Celah Diferensiasi agar Proposal `0xAlpha` Menonjol

1. **Menjawab Problem Unik Hybrid (Instant Digital + Physical Logistics) dalam Satu Thread:** Banyak peserta hanya fokus ke chatbot FAQ; `0xAlpha` harus menunjukkan bagaimana 1 transaksi keranjang campuran (mis. *5 Corporate SIM fisik + 5 Paket Data Bisnis instan*) dipecah otomatis di *backend Connector Hub* menjadi **instant provisioning** + **3PL delivery tracking**, namun di mata pelanggan tetap terasa sebagai **1 pengalaman mulus di WhatsApp**.
2. **Anti-Decision-Fatigue Engine ("3 Pertanyaan → 1 Rekomendasi Bundling"):** Gunakan *conversational recommender* berbasis profil usaha (jumlah staf, jenis usaha: F&B/ritel/jasa/lapangan, budget) sehingga UMKM tidak tenggelam di puluhan SKU.
3. **B2B Lead Qualification & Human Handoff Cerdas:** Untuk UMKM kecil (<10 seat), MBA menangani *end-to-end* 100% otomatis (menekan *cost-to-serve*). Untuk prospek menengah/enterprise (>20 seat / butuh kontrak khusus), MBA melakukan *lead scoring* dan langsung melakukan *warm handoff* ke Account Executive XLSMART lengkap dengan ringkasan kebutuhan.
4. **Kepatuhan & Kepercayaan B2B:** Cantumkan mekanisme verifikasi akun bisnis (e-KYC/NIB/NPWP ringan lewat WhatsApp Flows bila perlu untuk SIM korporat), keamanan ISO 27001, serta kontrol *opt-in/mute* AI.

---

## 6. Kebutuhan Riset & Validasi Mandiri Tim `0xAlpha`

Sebelum menulis Bab 2 & Bab 4, kumpulkan bukti nyata berikut (bisa dilakukan di Bali/sekitar kampus & jaringan kenalan UMKM):
1. **Audit `estabiz.xlsmart.co.id/id`:** Catat jumlah kategori produk, langkah klik dari halaman awal hingga checkout, apa yang terjadi saat ingin tanya sales, dan di mana titik friksi terbesarnya.
2. **Survei Singkat / Mini-Interview (Target 5–15 Pelaku UMKM):**
   - Tanyakan: *"Kalau butuh beli paket internet kantor, nomor karyawan, atau tools bisnis, lebih pilih buka website marketplace B2B atau chat WhatsApp yang langsung merekomendasikan paket + bisa bayar/lacak di chat?"*
   - Tanyakan kendala mereka saat memilih paket bisnis (*decision fatigue*) dan saat mengurus pembelian berulang (*repeat purchase*).
3. **Sertakan angka asli** dari survei kecil tersebut di Bab 2 & Bab 4 (mis. *"Dari 12 pemilik UMKM yang disurvei di Bali, X% mengaku..."*) dan lampirkan instrumen/rekapnya di Appendix.
