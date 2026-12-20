---
tags:
  - martech-hackathon
  - meta-docs
  - meta-business-agent
  - whatsapp-api
  - whatsapp-flows
  - developer-hub
---

# 08 — Dokumentasi Resmi Meta Business Agent & WhatsApp Business Platform

> Konsolidasi dari 3 tautan resmi di [[Guidebook_Martech_Hackathon_2026]] (`whatsappbusiness.com/products/business-platform/`, `business-app-ai-agent/`, `developers/developer-hub/`) serta dokumentasi teknis **Meta for Developers** (`developers.facebook.com/documentation/meta-business-agent/` dan `whatsapp/flows/`).

---

## 1. Gambaran Produk Resmi Meta

1. **WhatsApp Business Platform (Enterprise API):**
   - Ditujukan untuk bisnis menengah hingga enterprise untuk menjangkau 2+ miliar pengguna WhatsApp di seluruh dunia.
   - 6 use case inti resmi: **Notifications** (konfirmasi order & pengiriman), **Promotions** (upsell, cross-sell, *cart abandonment recovery*), **Commerce** (katalog & order di dalam WhatsApp), **Customer Care** (otomasi + *smart routing* ke live agent + integrasi CRM), **Verifications** (OTP/MFA), dan **Custom Flows** (interaksi terstruktur).
2. **Meta Business Agent (MBA):**
   - Agen AI enterprise dari Meta yang bekerja 24/7 di WhatsApp (serta Messenger/IG) dengan suara merek (*brand voice*), grounded pada konten bisnis, terhubung ke API eksternal via **Connectors**, dan mendukung *seamless handoff* ke manusia/aplikasi.
3. **WhatsApp Developer Hub:**
   - Menyediakan test number gratis, code samples, webhooks, sandbox, dokumentasi Cloud API, messaging limits, error codes, dan status API.

---

## 2. Syarat Kelayakan Nomor (*Phone Number Eligibility*)

Sebelum mengaktifkan Meta Business Agent (`GET /{entity_id}/agent_eligibility`, `X-API-Version: 2.0.0`), nomor telepon dan portofolio bisnis wajib memenuhi:
1. **Vertikal Bisnis Didukung (Penting!):** Semua vertikal didukung **KECUALI** *Finance (Keuangan), Government, Healthcare, Alcohol, Gambling, Obat bebas/resep, dan Layanan Perkawinan*.
   - *Keunggulan Tim `0xAlpha`:* **XLSMART ESTABIZ** (Telekomunikasi & B2B SaaS Marketplace) **100% eligible**, berbeda dengan sektor keuangan yang memiliki pembatasan vertikal pada MBA standar.
2. **Dikelola via WhatsApp Business Platform:** Nomor milik akun WhatsApp Business Platform (direct atau Solution Partner/Embedded Signup), bukan WhatsApp Business App konsumen biasa.
3. **Reputasi Baik & Terverifikasi:** Akun bisnis memenuhi syarat *trust & business verification* serta tidak dibatasi/diblokir.
4. **Belum Menjalankan Agen AI Lain:** Integrasi agen AI resmi lain yang aktif pada nomor tersebut memblokir MBA.
5. **Izin Aplikasi Meta:** `whatsapp_business_messaging` (autentikasi & operasi agen) dan `whatsapp_business_management` (membaca konfigurasi & data evaluasi), serta `business_management` untuk endpoint tagihan (`business_agent_usage_insights`).

---

## 3. Kemampuan Input & Output MBA (*Multimodal & Batasan Nyata*)

Menurut dokumentasi `capabilities.md`, berikut apa yang **bisa** dan **tidak bisa** dibaca oleh Meta Business Agent dari pesan pelanggan:

| Input Pelanggan | Dibaca Agen? | Mekanisme & Catatan Teknis |
| :--- | :---: | :--- |
| **Teks** | Ya | Diproses langsung dengan *multi-turn context* & *multi-topic* |
| **Gambar (+ caption)** | Ya | Agen memahami isi gambar secara langsung dan menjawab pertanyaan tentang gambar tersebut |
| **Voice Note** | Opsional | Aktif per nomor telepon (perlu diaktifkan perwakilan Meta). Agen membaca **transkrip teks**, bukan audio mentah |
| **Sticker / Reaction / Location** | Ya | Agen menerima reaksi, sticker, atau **koordinat lokasi** yang dibagikan user |
| **Reply Tombol / List / Interaktif** | Ya | Agen membaca opsi yang dipilih pelanggan |
| **Order dari Katalog** | Ya | Agen membaca daftar SKU yang diorder pelanggan |
| **Shared Contact** | Ya | Saat pelanggan mengirim kontak sebagai respons permintaan kontak |
| **File Audio Non-Voice-Note** | **Tidak** | Agen diberi tahu tipe pesan tidak terbaca → membalas sopan & menyarankan alternatif |
| **Video** | **Tidak** | Tidak dibaca → agen menyarankan cara lain |
| **Dokumen (PDF, CSV, Office)** | **Tidak** | Dokumen yang dikirim user di chat **tidak dibaca** dan tidak masuk ke knowledge base. Untuk upload PDF/dokumen perusahaan ke otak agen, gunakan **Agent Knowledge Files API** |

> **Implikasi Arsitektur untuk `0xAlpha`:** Jika membutuhkan unggah dokumen/identitas B2B (mis. NPWP/NIB atau form order), gunakan **foto/gambar** atau komponen `media_upload` di dalam **WhatsApp Flows**, bukan meminta user mengirim file PDF langsung di chat.

### Dukungan Bahasa Otomatis
- MBA mendeteksi bahasa pesan pelanggan secara otomatis (*auto-detect*) dan membalas dalam bahasa yang sama (mendukung Bahasa Indonesia maupun Inggris).
- **Sumber pengetahuan tidak perlu diterjemahkan:** Agen membaca Knowledge Base dalam bahasa aslinya dan tetap **menjaga nama produk serta istilah bisnis tidak berubah/tidak diterjemahkan paksa**.

---

## 4. Peta API Inti Meta Business Agent (`api.facebook.com`)

Header standar: `Authorization: Bearer <SUAT_OR_BISU_TOKEN>`, `X-API-Version: 2.0.0` (`3.0.0` untuk Usage Insights, `1.0.0` untuk Thread Control Cloud API).

### A. Onboarding, Pengaturan & Pengujian
- `GET /{entity_id}/agent_eligibility` — Cek kelayakan nomor telepon.
- `POST /{entity_id}/agent_onboarding` — Membuat agen pada `entity_id` (opsional menyertakan `catalog_id` untuk menautkan katalog produk).
- `GET/PUT /{entity_id}/agent_config/settings` — Mengatur status aktif, `ai_audience` (`ALLOWLISTED_ONLY` untuk uji coba tanpa billing vs `EVERYONE` saat produksi dengan metode pembayaran aktif), serta kebijakan `handoff` (`enabled`, `message_selection`: `DEFAULT` / `AGENT` / `CUSTOM`).
- `POST /{entity_id}/agent_test` — Endpoint pengujian sinkron multi-turn (`user_msg`, `conversation_id`) **gratis (tidak menagih token)** untuk menguji pipeline agen sebelum live.
- `Agent Eval API` — Evaluasi kualitas respons agen terhadap skenario uji.

### B. Knowledge Sources (Anti-Halusinasi)
- **Business Info** (`agent-knowledge-business-info`): Metode pembayaran, info pengiriman, kebijakan retur.
- **FAQs** (`agent-knowledge-faqs`): Pasangan tanya-jawab terstruktur.
- **Files** (`agent-knowledge-files`): Dokumen bisnis tidak terstruktur (PDF, spreadsheet, dll.).
- **Websites** (`agent-knowledge-websites`): URL website (mis. `estabiz.xlsmart.co.id`) yang di-crawl & di-ingest secara berkala oleh agen.

### C. Instructions & Interactive UI Skills (`/{entity_id}/agent-ui-skills`)
- **Agent Instructions:** Mengatur nada (*brand voice*), prioritas, dan alur kerja agen.
- **UI Instructions / Skills** *(rate limit 1.000 req/jam)*: Menginstruksikan agen kapan harus mengirim komponen UI native WhatsApp:
  - `cta_url` (tombol link checkout/web), `image`, `document`, `video`
  - `interactive list` & `reply buttons`
  - `location` & `location_request`
  - `media carousel` (`carousel_quick_reply`, `carousel_url`, `carousel_multi_quick_reply`)
  - `multi-product messages` & `catalog messages`
  - `flow` (menghubungkan `flow_id` **WhatsApp Flows**)

### D. Connectors & Connector Tools (Integrasi Sistem Eksternal)
- `https://api.facebook.com/{entity_id}/agent_connectors`: Mendefinisikan API eksternal (Base URL + Auth: `OAUTH2_CLIENT_CREDENTIALS`, `API_KEY`, atau `NONE`, serta error logs 7 hari terakhir).
- `https://api.facebook.com/{entity_id}/agent_connectors/{connector_id}/tools`: Mendefinisikan operasi/endpoint terstruktur (`request_definition` bertipe ketat agar AI mengekstrak parameter akurat dari percakapan).
  - *Contoh resmi Meta:* Commerce (katalog, inventori, status order), Customer (riwayat, tiket, kontak), Productivity, Scheduling.

### E. Agent Events (`POST /{entity_id}/agent_event`)
- Mengirim **event asinkron dari backend bisnis ke agen** (mis. `payment_confirmed`, `esim_activated`, `shipment_dispatched`) agar MBA proaktif mengabari pelanggan di chat yang sedang berjalan.
- **Penting:** Gunakan **BSUID (`user_id`)** (Business-Scoped User ID, mis. `US.123...`) selain nomor telepon E.164 agar tetap bisa menjangkau pengguna yang menyembunyikan nomor telepon dengan WhatsApp Username.

### F. Conversation Routing, Standby & Thread Control
- Di Meta Business Suite → **Conversation routing**, tetapkan **Business Agent** sebagai primary untuk titik masuk pesan, sementara sistem CS/CRM internal ditetapkan sebagai **Escalation Partner** (dan opsional **Standby Visibility** untuk menerima feed pesan secara pasif).
- Panggilan suara (**Calls with customers**) dirutekan terpisah karena MBA hanya menangani pesan teks/interaktif.
- **Handoff Otomatis:** Terpicu saat *low confidence*, pelanggaran integritas, atau user minta bicara dengan manusia.
- **Thread Control (`POST /business/whatsapp/phone_numbers/{phone_number_id}/thread_control`):**
  - `action: "pass"` dengan `target_role: "escalation"` (oper ke CS/AE manusia) atau `"ai_agent"` (kembalikan ke MBA setelah manusia selesai).
  - `action: "take"` (CS mengambil alih paksa).
  - `action: "release"` (kembalikan thread ke status idle).

---

## 5. WhatsApp Flows: Fitur & Batasan Kritis

- Memungkinkan pembuatan form/layar multi-langkah native di dalam WhatsApp (`Flow JSON` + komponen input teks, dropdown, date picker, `media_upload`, dan `Endpoint` terenkripsi dinamis ke backend bisnis).
- **Batasan Platform Wajib Diingat:**
  - Didukung di **Android OS 6.0+** dan **iPhone iOS 12+**.
  - **TIDAK didukung di companion devices (seperti WhatsApp Web / Desktop companion)!**
  - *Solusi Desain untuk `0xAlpha`:* Jika pemilik UMKM membuka WhatsApp via WhatsApp Web di laptop kantor, berikan fallback otomatis berupa **Interactive List / Reply Buttons** atau **CTA URL micro-form** agar alur checkout tetap berjalan mulus.

---

## 6. Model Harga & Unit Economics WhatsApp + MBA (Update H2 2026)

Berdasarkan dokumen resmi `non-template-messages.md` (berlaku efektif **1 Agustus 2026** untuk MBA dan **1 Oktober 2026** untuk Service/Utility in-window):

| Kategori Pesan | Kapan Bisa Dikirim | Cara Penagihan Meta | Catatan Biaya & Free Entry Point (FEP) |
| :--- | :--- | :--- | :--- |
| **Template (Marketing / Utility / Auth)** | Kapan saja (proaktif / di luar 24 jam) | Per pesan terkirim (tarif per pasar) | **Gratis** di dalam *Free Entry Point Window* (mis. dari iklan Click-to-WhatsApp) |
| **Service Message** (CS manusia / AI pihak ke-3) | Dalam *24-hour Customer Service Window* | Per pesan terkirim (tarif sama dengan Utility, efektif 1 Okt 2026) | AI pihak ke-3 dikenai biaya terpisah dari vendor AI + biaya pesan Meta |
| **Meta Business Agent (MBA)** | Dalam *24-hour Customer Service Window* | **Per token** (mencakup pemrosesan AI + pengiriman pesan) | **Rate global: $2.00 USD / 1 juta token** (input + output; cache token gratis). Rata-rata ~20k–25k token/pesan ≈ **$0.04–0.05 (~Rp 650–800) per pesan terkirim**. **Tidak gratis di FEP**. |

> **Insight Finansial untuk Bab 7 Proposal:** Rata-rata 1 sesi konsultasi + checkout UMKM (mis. 6–8 pesan balasan MBA) hanya memakan biaya **~$0.25–0.40 (~Rp 4.000–6.500) per transaksi tuntas** — jauh lebih murah dibandingkan biaya *tele-sales* / CS manusia atau CAC iklan yang bocor karena *abandoned cart*!
