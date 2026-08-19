# PRD — AI Reminder Assistant ("Memoria")

> **Product Requirements Document**
> Versi: 1.0 (Draft) · Tanggal: 19 Agustus 2026 · Status: For Review
> Owner: Product · Referensi pembanding: [Memoris](https://memoris.id/)

---

## 0. Catatan Sumber & Asumsi

Dokumen ini adalah PRD untuk produk sejenis **Memoris** — asisten AI pribadi yang diakses lewat chat (WhatsApp/Telegram).

Halaman `memoris.id` tidak dapat diakses langsung dari lingkungan penyusunan dokumen ini (diblokir network egress), sehingga profil produk pembanding disusun dari deskripsi resmi yang muncul di hasil pencarian dan artikel liputan pihak ketiga.

Fakta pembanding yang terverifikasi dari sumber publik:

| Aspek | Temuan |
| --- | --- |
| Positioning | "Asisten AI Pribadi Lewat Chat" |
| Kanal | WhatsApp dan Telegram |
| Fitur disebutkan | reminder, to-do list, simpan kontak, brankas catatan terenkripsi, integrasi Google Drive & Calendar, persona chat, rangkum dokumen AI |
| Use case | Personal (reminder, dokumen, jadwal harian) dan kerja (task, assign anggota tim, jadwal meeting, pantau progres) |
| Antarmuka pendukung | Dashboard web |
| Monetisasi | Langganan berjenjang; promo launching Rp19.000/bulan |

Semua angka target, harga selain promo di atas, ukuran pasar, dan detail teknis dalam dokumen ini adalah **asumsi perencanaan internal**, bukan data Memoris. Ditandai dengan _(asumsi)_ bila relevan.

---

## 1. Ringkasan Eksekutif

**Memoria** adalah asisten pribadi berbasis AI yang hidup di dalam aplikasi chat yang sudah dipakai pengguna setiap hari (WhatsApp dan Telegram). Pengguna cukup mengetik dengan bahasa sehari-hari — "ingetin bayar listrik tiap tanggal 5", "besok jam 9 meeting sama Pak Budi", "simpen nomor Rina 0812xxxx" — dan Memoria menyimpan, merapikan, lalu mengingatkan tepat waktu lewat chat.

Inti tesis produk: **hambatan terbesar aplikasi produktivitas bukan fiturnya, melainkan ongkos membuka aplikasinya.** Dengan memindahkan seluruh interaksi ke kanal chat yang sudah dibuka puluhan kali sehari, ongkos mencatat turun mendekati nol, sehingga retensi berpeluang jauh lebih tinggi dibanding aplikasi to-do konvensional.

Model bisnis: langganan bulanan/tahunan (freemium dengan kuota), dengan jalur ekspansi ke paket Tim.

---

## 2. Latar Belakang & Masalah

### 2.1 Problem statement

Pengguna produktif di Indonesia mengelola janji, tagihan, tugas, dan informasi penting lintas banyak tempat: catatan HP, screenshot, chat ke diri sendiri, kalender, sampai kertas. Akibatnya:

1. **Friksi pencatatan tinggi.** Membuka aplikasi khusus, memilih tanggal lewat date picker, mengetik judul — 20–40 detik untuk hal yang terpikir 3 detik. Banyak hal akhirnya tidak dicatat sama sekali.
2. **Informasi tercerai-berai.** Nomor rekening di chat, jadwal di kalender, catatan di Notes, dokumen di Drive. Saat dibutuhkan, waktu habis untuk mencari.
3. **Aplikasi to-do ditinggalkan.** Pola umum: dipakai antusias 1–2 minggu, lalu berhenti karena tidak ada pemicu untuk membukanya kembali.
4. **Pengingat pasif tidak cukup.** Notifikasi yang bisa di-swipe hilang jarang menghasilkan tindakan; pengingat yang datang sebagai *pesan chat* lebih sulit diabaikan dan bisa dibalas langsung.

### 2.2 Kenapa sekarang

- Penetrasi WhatsApp di Indonesia nyaris universal; chat adalah antarmuka default, bukan antarmuka sekunder.
- LLM modern sudah cukup andal untuk parsing bahasa natural Indonesia campur (formal, informal, singkatan, Inggris-Indonesia) menjadi data terstruktur — kunci teknis yang beberapa tahun lalu belum tersedia.
- Biaya inferensi turun signifikan sehingga langganan di bawah Rp50k/bulan tetap dapat bermargin sehat.
- WhatsApp Business Platform (Cloud API) tersedia luas untuk pengiriman pesan proaktif berbasis template.

### 2.3 Lanskap kompetitif

| Kategori | Contoh | Kelemahan yang kita serang |
| --- | --- | --- |
| To-do app native | Todoist, TickTick, Google Tasks | Harus buka aplikasi; friksi input tinggi; retensi rendah |
| Asisten AI umum | ChatGPT, Meta AI di WhatsApp | Tidak punya memori terstruktur & penjadwalan proaktif; tidak mengirim pesan lebih dulu |
| Bot reminder sederhana | Bot Telegram reminder | Sintaks kaku (`/remind 10m ...`), tidak memahami bahasa natural, tanpa dashboard |
| Asisten chat AI sejenis | **Memoris**, Rental AI | Kompetitor langsung; pembeda kita ada di §2.4 |

### 2.4 Diferensiasi

1. **Reliability-first.** Pengingat yang meleset = produk gagal. Ketepatan pengiriman diperlakukan sebagai SLA produk (§9.1), bukan best-effort.
2. **Konfirmasi yang bisa dikoreksi.** Setiap hasil parsing dibalas dengan ringkasan + koreksi cepat, sehingga kesalahan AI tidak menjadi kegagalan senyap.
3. **Recall lintas entitas.** "Nomor rekening yang aku simpen bulan lalu apa ya?" harus terjawab — bukan sekadar reminder, tapi memori pribadi yang bisa ditanyai.
4. **Privasi eksplisit.** Brankas terenkripsi, kontrol retensi data, dan pernyataan jelas soal penggunaan data untuk training (default: tidak).

---

## 3. Tujuan & Non-Tujuan

### 3.1 Tujuan produk (12 bulan pertama)

| # | Tujuan | Metrik keberhasilan _(asumsi target)_ |
| --- | --- | --- |
| G1 | Pencatatan hampir tanpa friksi | Median waktu pesan masuk → konfirmasi tersimpan < 3 detik |
| G2 | Pengingat yang dipercaya | ≥ 99,5% pengingat terkirim dalam ±60 detik dari jadwal |
| G3 | Retensi jangka panjang | D30 retention ≥ 35%; M6 retention ≥ 20% |
| G4 | Konversi berbayar | Free → Paid ≥ 8% dalam 30 hari; churn bulanan < 6% |
| G5 | Akurasi pemahaman | Intent + slot accuracy ≥ 92% pada eval set berbahasa Indonesia |

### 3.2 Non-tujuan (eksplisit di luar cakupan v1)

- Bukan chatbot serbaguna untuk tanya jawab pengetahuan umum tanpa batas.
- Bukan project management tool penuh (tanpa Gantt, sprint, burndown, dependency).
- Tidak membangun aplikasi mobile native di v1 — dashboard web responsif dianggap cukup.
- Tanpa voice call assistant di v1 (transkripsi voice note tetap masuk cakupan).
- Belum menyasar enterprise dengan kebutuhan SSO/SAML dan on-premise.

---

## 4. Target Pengguna

### 4.1 Persona

**P1 — "Rani", Profesional Muda (25–35) · primary**
Karyawan di kota besar; WhatsApp adalah pusat harinya. Punya tagihan berulang, jadwal meeting, janji dokter, cicilan. Pernah mencoba tiga aplikasi to-do dan berhenti semua.
*Job to be done:* "Aku mau lempar apa pun yang terpikir ke satu tempat, dan yakin akan diingatkan tepat waktu."

**P2 — "Adi", Pemilik Usaha Kecil (28–45) · primary**
Punya 2–8 karyawan; operasional berjalan lewat grup WhatsApp. Perlu menugaskan pekerjaan dan menagih progres tanpa memaksa tim belajar Trello/Asana.
*Job to be done:* "Aku mau kasih tugas di kanal yang tim sudah pakai, dan tahu mana yang belum selesai."

**P3 — "Sinta", Mahasiswa/Fresh Grad (18–24) · secondary**
Deadline tugas, jadwal kuliah, kegiatan organisasi. Sensitif harga; kandidat kuat untuk tier gratis dan promo.
*Job to be done:* "Aku sering lupa deadline dan butuh pengingat yang benar-benar sampai."

**P4 — "Pak Hendra", Non-Tech Savvy (45+) · secondary**
Tidak nyaman dengan aplikasi baru, tapi lancar mengetik dan mengirim voice note di WhatsApp.
*Job to be done:* "Aku cuma mau ngomong, lalu diingatkan."

### 4.2 Skenario penggunaan utama

- Pengingat berulang untuk tagihan dan cicilan.
- Jadwal meeting & janji temu, tersinkron ke Google Calendar.
- Menyimpan kontak, nomor rekening, kode, dan info kecil yang mudah hilang.
- To-do harian/mingguan dengan ringkasan pagi.
- Menyimpan & merangkum dokumen (PDF/DOCX) yang dikirim lewat chat.
- Delegasi tugas ke anggota tim beserta pemantauan progres.

---

## 5. Prinsip Desain Produk

1. **Chat dulu, dashboard kemudian.** Setiap fitur harus bisa dijalankan penuh lewat chat. Dashboard adalah pelengkap untuk melihat & mengelola massal, bukan syarat.
2. **Selalu konfirmasi, selalu bisa dibatalkan.** Tidak ada aksi yang tidak dapat dikoreksi dalam satu balasan.
3. **Jangan cerewet.** Asisten yang terlalu banyak mengirim pesan akan di-mute; di-mute berarti mati. Balasan singkat, pengingat seperlunya.
4. **Gagal dengan jujur.** Jika parsing tidak yakin, ajukan satu pertanyaan spesifik — bukan menebak diam-diam.
5. **Waktu adalah kontrak.** Zona waktu (WIB/WITA/WIT) dan jadwal berulang harus benar 100%. Ini area nol toleransi bug.

---

## 6. Cakupan Fitur

Prioritas MoSCoW: **M** = Must (MVP), **S** = Should (v1.1), **C** = Could (v2), **W** = Won't (v1).

### 6.1 F1 — Pengingat (Reminder) · **M**

Membuat, melihat, mengubah, menunda, dan menghapus pengingat lewat bahasa natural.

- Waktu absolut: "besok jam 9", "5 Sep jam 14.30", "tanggal 17 pagi".
- Waktu relatif: "30 menit lagi", "2 jam lagi", "minggu depan".
- Berulang: harian, mingguan (multi-hari), bulanan (tanggal ke-N / hari kerja ke-N), tahunan, interval custom.
- Pra-pengingat: "ingatkan juga 1 jam sebelumnya".
- Aksi pada pesan pengingat: **Selesai**, **Tunda 10 menit / 1 jam / besok**, **Hapus**.
- Eskalasi _(S)_: jika pengingat penting tidak direspons dalam N menit, kirim ulang satu kali.

### 6.2 F2 — To-Do List & Tugas · **M**

- Tambah tugas dengan/tanpa due date, prioritas, dan label.
- "Apa aja todo aku hari ini?" → daftar ringkas bernomor; balas "selesai 2" untuk menandai tuntas.
- Ringkasan harian terjadwal (default 07.00 waktu pengguna, dapat diubah/dimatikan).
- Sub-tugas dan checklist _(S)_.

### 6.3 F3 — Memori & Catatan · **M**

- Simpan potongan informasi bebas: "simpan: wifi rumah pass-nya bebek123".
- Pencarian semantik: "password wifi rumah apa?" → ketemu meski kata tidak persis sama.
- Tag otomatis dan kategori (kontak, finansial, akun, umum).

### 6.4 F4 — Brankas Terenkripsi · **S**

- Catatan sensitif (PIN, nomor rekening, kredensial) disimpan **encrypted-at-rest dengan kunci per-pengguna**; plaintext tidak pernah masuk log.
- Membuka isi brankas memerlukan verifikasi kedua (PIN 6 digit atau OTP); hasil dikirim sebagai pesan yang dihapus otomatis bila kanal mendukung.
- Isi brankas **tidak** dikirim ke penyedia LLM pihak ketiga; pencarian brankas hanya atas metadata/judul.

### 6.5 F5 — Buku Kontak · **S**

- Simpan kontak dari teks atau vCard yang di-forward.
- "Nomor Rina berapa?" → mengembalikan kartu kontak.
- Kaitkan kontak ke pengingat: "ingetin telepon Rina Senin pagi".

### 6.6 F6 — Dokumen & Ringkasan AI · **S**

- Terima PDF, DOCX, gambar, dan voice note lewat chat.
- Voice note ditranskripsi lalu diperlakukan seperti pesan teks (mendukung P4).
- Ringkasan dokumen dan tanya-jawab atas isinya.
- Simpan dokumen ke penyimpanan Memoria atau ke Google Drive pengguna.
- Batas _(asumsi)_: 20 MB dan 100 halaman per dokumen.

### 6.7 F7 — Integrasi Kalender & Drive · **S**

- OAuth Google Calendar dua arah: event dari chat masuk ke kalender, event kalender memicu pengingat Memoria.
- Google Drive: simpan/ambil dokumen; "cari file kontrak di Drive".
- Deteksi bentrok jadwal saat membuat event baru.

### 6.8 F8 — Mode Tim · **C** (v2)

- Workspace dengan anggota yang diundang lewat nomor telepon.
- Assign tugas ke anggota; penerima mendapat pesan di kanal chat-nya sendiri.
- Status progres (To Do / In Progress / Done) diubah lewat chat.
- Ringkasan progres harian/mingguan ke pemilik workspace.
- Penjadwalan meeting dengan undangan ke semua anggota.

### 6.9 F9 — Persona Chat · **C**

- Gaya balasan pilihan: Formal, Santai, Ringkas, Penyemangat.
- Panggilan nama pilihan pengguna dan pengaturan tingkat verbositas.

### 6.10 F10 — Dashboard Web · **M** (versi minimal)

- Login via OTP ke nomor terdaftar.
- Kelola pengingat, tugas, catatan, kontak dalam tampilan tabel/kalender.
- Kelola langganan, pembayaran, invoice.
- Pengaturan: zona waktu, jam ringkasan harian, persona, kanal aktif, ekspor & hapus data.

### 6.11 F11 — Onboarding & Billing · **M**

- Alur daftar: buka tautan `wa.me` → sapaan → set nama & zona waktu → buat pengingat pertama dipandu.
- Kuota tier gratis terlihat jelas; upsell muncul saat kuota tersisa 20%.
- Pembayaran lokal: QRIS, virtual account, e-wallet, kartu (via payment gateway).

### 6.12 Won't (v1)

Panggilan suara masuk/keluar; integrasi Outlook/Apple Calendar; SSO enterprise; aplikasi mobile native; marketplace integrasi pihak ketiga.

---

## 7. Kebutuhan Fungsional & Kriteria Penerimaan

Format: `REQ-<area>-<n>`. Setiap requirement punya acceptance criteria yang dapat diuji.

### 7.1 Reminder

**REQ-RMD-1 — Membuat pengingat dari bahasa natural**
*User story:* Sebagai pengguna, saya ingin mengetik satu kalimat bebas agar pengingat langsung dibuat.
*Acceptance criteria:*
- Diberikan pesan "ingetin bayar listrik tiap tanggal 5 jam 9 pagi", sistem membuat pengingat berulang bulanan pada tanggal 5 pukul 09.00 di zona waktu pengguna.
- Balasan konfirmasi memuat judul, waktu berikutnya dalam format lengkap ("Sab, 5 Sep 2026, 09.00 WIB"), pola pengulangan, serta opsi **Ubah** / **Batal**.
- Jika tanggal yang disebut sudah lewat hari ini, sistem menjadwalkan ke kemunculan berikutnya, bukan ke masa lalu.
- Jika waktu tidak disebutkan, sistem memakai default 09.00 dan menyatakannya eksplisit di konfirmasi.

**REQ-RMD-2 — Klarifikasi saat ambigu**
- Jika confidence parsing < ambang (default 0,75), sistem mengajukan **tepat satu** pertanyaan klarifikasi dengan maksimal 3 opsi cepat.
- Contoh: "Jumat depan" saat hari ini Jumat → tawarkan "Hari ini" / "7 hari lagi".
- Sistem tidak boleh membuat entri sebelum ambiguitas waktu terselesaikan.

**REQ-RMD-3 — Pengiriman tepat waktu**
- Pengingat terkirim dalam ±60 detik dari jadwal untuk p99 pengiriman.
- Jika kanal utama gagal (error WhatsApp atau window 24 jam habis), sistem fallback ke template message atau kanal alternatif yang tertaut, dan mencatat kegagalan.
- Pengingat yang terlewat akibat outage dikirim dengan penanda "(tertunda)" bila keterlambatan < 6 jam; lebih dari itu dikirim sebagai ringkasan terlewat.

**REQ-RMD-4 — Snooze & selesai**
- Membalas "tunda 1 jam", menekan tombol Tunda, atau mengetik "besok aja" menjadwalkan ulang dan mengonfirmasi waktu baru.
- Menandai selesai pada pengingat berulang hanya menutup kemunculan saat ini, tidak menghapus serinya.

**REQ-RMD-5 — Ubah & hapus**
- "Ganti reminder listrik jadi tanggal 10" mengubah seri yang ada, bukan membuat entri baru.
- Penghapusan seri berulang meminta konfirmasi dengan opsi "hapus kemunculan ini" vs "hapus seluruh seri".

### 7.2 Task & To-Do

- **REQ-TSK-1** — Tugas tanpa due date masuk daftar "Kapan-kapan" dan tidak memicu notifikasi.
- **REQ-TSK-2** — "todo hari ini" menampilkan maksimal 10 item bernomor, diurutkan due date lalu prioritas, dengan indikator jumlah sisa.
- **REQ-TSK-3** — Balasan "selesai 1,3" menandai item nomor 1 dan 3 dari daftar terakhir yang ditampilkan pada sesi tersebut.
- **REQ-TSK-4** — Ringkasan harian dikirim pada jam yang diatur pengguna, hanya bila ada minimal 1 item; jika kosong, tidak mengirim apa pun.

### 7.3 Memori & Pencarian

- **REQ-MEM-1** — Perintah berawalan "simpan"/"catat"/"inget ya" menyimpan konten mentah beserta timestamp dan sumber kanal.
- **REQ-MEM-2** — Pertanyaan recall mengembalikan maksimal 3 kandidat teratas dengan tanggal simpan; bila skor kemiripan tertinggi di bawah ambang, balas "belum ketemu" dan tawarkan pencarian kata kunci — **dilarang mengarang jawaban**.
- **REQ-MEM-3** — Setiap jawaban recall menyertakan kapan informasi itu disimpan.

### 7.4 Brankas

- **REQ-VLT-1** — Konten brankas dienkripsi at-rest dengan kunci per-pengguna (envelope encryption via KMS); kunci tidak disimpan bersama ciphertext.
- **REQ-VLT-2** — Membaca isi brankas memerlukan PIN/OTP yang berlaku 5 menit untuk satu sesi baca.
- **REQ-VLT-3** — Isi brankas tidak pernah dikirim ke penyedia model pihak ketiga dan tidak muncul di log aplikasi (redaksi pada level logger).
- **REQ-VLT-4** — Tiga kali PIN salah mengunci brankas 15 menit dan memicu notifikasi keamanan.

### 7.5 Kanal & Sesi

- **REQ-CHN-1** — Satu akun dapat menautkan WhatsApp dan Telegram; data identik di kedua kanal.
- **REQ-CHN-2** — Pengiriman proaktif di WhatsApp memakai template message yang telah disetujui bila berada di luar customer service window 24 jam.
- **REQ-CHN-3** — Pengguna dapat mengetik "stop" untuk menghentikan seluruh pesan proaktif; efektif < 1 menit dan dikonfirmasi.
- **REQ-CHN-4** — Idempotensi: webhook yang dikirim ulang dengan message id sama tidak boleh membuat entri ganda.

### 7.6 Onboarding & Billing

- **REQ-ONB-1** — Pengguna baru menyelesaikan setup (nama, zona waktu) dalam ≤ 3 pesan.
- **REQ-ONB-2** — Zona waktu ditebak dari nomor/negara lalu dikonfirmasi; dapat diubah kapan saja.
- **REQ-BIL-1** — Saat kuota tier gratis habis, pengingat yang sudah terjadwal tetap dikirim, tetapi pembuatan baru ditolak sambil menawarkan upgrade.
- **REQ-BIL-2** — Pembayaran berhasil mengaktifkan fitur dalam < 60 detik dan mengirim konfirmasi lewat chat.
- **REQ-BIL-3** — Pembatalan langganan mempertahankan akses hingga akhir periode; data disimpan 90 hari setelahnya sebelum dihapus, dengan dua kali pemberitahuan.

### 7.7 Data & Privasi

- **REQ-PRV-1** — Pengguna dapat mengekspor seluruh datanya (JSON + lampiran) lewat dashboard; tersedia < 24 jam.
- **REQ-PRV-2** — Perintah "hapus akun saya" memicu konfirmasi ganda dan penghapusan permanen dalam 30 hari.
- **REQ-PRV-3** — Data pengguna tidak dipakai untuk melatih model pihak ketiga; perubahan kebijakan memerlukan opt-in eksplisit.
- **REQ-PRV-4** — Retensi riwayat percakapan mentah default 90 hari, dapat diatur pengguna (30/90/tanpa batas).

---

## 8. Rancangan Interaksi

### 8.1 Pembuatan pengingat

```
Pengguna : ingetin bayar listrik tiap tgl 5 jam 9 pagi
Memoria  : Oke, sudah dicatat.
           📌 Bayar listrik
           🔁 Setiap tanggal 5, 09.00 WIB
           ➡️ Berikutnya: Sabtu, 5 Sep 2026
           [Ubah waktu] [Batal]
```

### 8.2 Ambiguitas

```
Pengguna : ingetin meeting jumat depan
Memoria  : Hari ini Jumat — maksudmu yang mana?
           [Hari ini] [Jumat 28 Agu] [Ketik tanggal]
```

### 8.3 Recall

```
Pengguna : password wifi rumah apa ya
Memoria  : Yang kamu simpan 12 Juli 2026:
           "wifi rumah pass-nya bebek123"
           Mau aku pindahkan ke Brankas biar aman? [Ya] [Nanti]
```

### 8.4 Pengingat terkirim

```
Memoria  : ⏰ Bayar listrik
           Jatuh tempo hari ini.
           [Selesai] [Tunda 1 jam] [Tunda ke besok]
```

### 8.5 Aturan gaya balasan

- Maksimal 4 baris untuk konfirmasi standar; emoji sebagai penanda struktur, bukan hiasan.
- Selalu tampilkan waktu lengkap dengan hari dan zona waktu pada konfirmasi pertama.
- Bahasa mengikuti bahasa pengguna (ID/EN) yang terdeteksi per pesan, dengan default dari pengaturan akun.
- Tidak menyapa ulang di setiap pesan; sapaan hanya pada sesi pertama hari itu.

---

## 9. Kebutuhan Non-Fungsional

### 9.1 Keandalan (paling kritis)

| Metrik | Target |
| --- | --- |
| Ketepatan pengiriman pengingat | p99 dalam ±60 detik dari jadwal |
| Uptime layanan penjadwalan | 99,9% bulanan |
| Kehilangan pengingat terjadwal | 0 — scheduler harus durable & idempoten |
| RPO / RTO | RPO ≤ 5 menit; RTO ≤ 30 menit |

### 9.2 Performa

- p95 latensi balasan chat untuk perintah sederhana: ≤ 2 detik.
- p95 latensi ringkasan dokumen: ≤ 20 detik (dengan pesan "sedang diproses" bila > 5 detik).
- Mendukung 100.000 pengguna aktif dan 2 juta pengingat terjadwal tanpa perubahan arsitektur _(asumsi kapasitas)_.

### 9.3 Keamanan

- TLS in transit; AES-256 at rest; envelope encryption untuk brankas.
- Rahasia dikelola lewat secret manager, tidak pernah masuk repo.
- Rate limiting per nomor untuk mencegah abuse dan pembengkakan biaya LLM.
- Audit log untuk akses admin ke data pengguna; akses produksi butuh justifikasi tercatat.
- Kepatuhan UU PDP (Indonesia): dasar pemrosesan, hak akses/koreksi/penghapusan, notifikasi insiden.

### 9.4 Kualitas AI

- Eval set minimal 500 ucapan berbahasa Indonesia (formal, informal, singkatan, campur Inggris, typo) untuk intent + slot extraction.
- Gate rilis: akurasi intent ≥ 92%, akurasi ekstraksi datetime ≥ 95%, halusinasi pada recall = 0 pada eval set.
- Regression suite dijalankan pada setiap perubahan prompt maupun model.

### 9.5 Observability

- Tracing end-to-end: webhook masuk → parsing → penjadwalan → pengiriman.
- Alert: lonjakan kegagalan pengiriman, backlog scheduler, penurunan confidence parsing, lonjakan biaya per pengguna.
- Dashboard biaya LLM per pengguna per hari untuk menjaga margin.

---

## 10. Arsitektur Tingkat Tinggi (indikatif)

```
WhatsApp Cloud API ─┐
                    ├─► Channel Gateway ─► Message Queue ─► NLU/Agent Service ─► Domain Services
Telegram Bot API ───┘     (webhook,          (durable)        (LLM + tools)       (reminder, task,
                           idempotensi)                                            note, contact,
                                                                                   vault, doc)
                                                                                        │
                    Scheduler (durable timers) ◄───────────────────────────────────────┘
                            │
                            └─► Delivery Worker ─► Channel Gateway ─► pengguna

Penyimpanan: PostgreSQL (data domain) · Vector store (recall semantik) · Object storage (dokumen)
Integrasi  : Google Calendar/Drive OAuth · Payment gateway · KMS
```

Catatan desain penting:

- **Scheduler harus durable dan idempoten.** Timer disimpan di database, bukan di memori proses. Setiap pengiriman punya `delivery_key` unik agar retry tidak menghasilkan pesan ganda.
- **Zona waktu disimpan sebagai IANA tz** (`Asia/Jakarta`), bukan offset. Perhitungan pengulangan dilakukan di zona waktu pengguna, lalu dikonversi ke UTC untuk penjadwalan.
- **LLM sebagai orchestrator dengan tool-calling**, bukan penulis bebas untuk data faktual. Data faktual selalu berasal dari database.
- **Guardrail biaya**: caching, model kecil untuk klasifikasi intent, model besar hanya untuk parsing kompleks dan ringkasan dokumen.

---

## 11. Model Data (ringkas)

| Entitas | Field inti |
| --- | --- |
| `user` | id, nama, phone_e164, timezone, locale, persona, plan, status |
| `channel_link` | user_id, channel (wa/tg), external_id, verified_at |
| `reminder` | id, user_id, title, notes, start_at_utc, rrule, timezone, pre_alerts[], status, next_fire_at |
| `delivery` | id, reminder_id, scheduled_at, sent_at, channel, delivery_key, status, attempts |
| `task` | id, user_id, workspace_id?, title, due_at, priority, labels[], assignee_id?, status |
| `note` | id, user_id, content, embedding_id, tags[], is_vault, created_at |
| `vault_item` | id, user_id, ciphertext, key_id, label, last_accessed_at |
| `contact` | id, user_id, name, phones[], emails[], meta |
| `document` | id, user_id, storage_ref, mime, pages, summary_ref, source |
| `workspace` / `member` | id, owner_id, name · user_id, role |
| `subscription` | user_id, plan, period, status, renew_at, provider_ref |
| `usage_counter` | user_id, period, reminders_created, ai_tokens, docs_processed |

---

## 12. Paket & Harga _(usulan; hanya promo Rp19k yang bersumber dari referensi)_

| | **Gratis** | **Personal** | **Pro** | **Tim** |
| --- | --- | --- | --- | --- |
| Harga | Rp0 | Rp29.000/bln | Rp59.000/bln | Rp39.000/pengguna/bln |
| Promo launching | — | **Rp19.000/bln** | — | — |
| Pengingat aktif | 15 | Tak terbatas | Tak terbatas | Tak terbatas |
| To-do & catatan | 50 item | Tak terbatas | Tak terbatas | Tak terbatas |
| Kanal | WhatsApp | WA + Telegram | WA + Telegram | WA + Telegram |
| Brankas terenkripsi | — | ✓ | ✓ | ✓ |
| Google Calendar & Drive | — | ✓ | ✓ | ✓ |
| Ringkasan dokumen | 3/bulan | 30/bulan | Tak terbatas (fair use) | Tak terbatas (fair use) |
| Persona chat | Default | ✓ | ✓ | ✓ |
| Workspace & assign tugas | — | — | — | ✓ |
| Laporan progres tim | — | — | — | ✓ |
| Dukungan | Komunitas | Email | Prioritas | Prioritas + onboarding |

Diskon tahunan: 2 bulan gratis (bayar 10 bulan). Metode bayar: QRIS, VA bank, e-wallet, kartu.

---

## 13. Metrik Keberhasilan

**North Star Metric:** jumlah **pengingat yang berhasil ditindaklanjuti per pengguna aktif per minggu** (terkirim *dan* mendapat respons Selesai/Tunda). Metrik ini menangkap nilai nyata, bukan sekadar volume input.

| Kategori | Metrik | Target awal _(asumsi)_ |
| --- | --- | --- |
| Aktivasi | % pengguna baru membuat pengingat pertama dalam 5 menit | ≥ 70% |
| Aktivasi | % pengguna baru menerima pengingat pertama yang terkirim | ≥ 60% |
| Engagement | Pesan aktif per pengguna per minggu | ≥ 12 |
| Retensi | D7 / D30 / M6 | 55% / 35% / 20% |
| Kualitas | Tingkat koreksi setelah konfirmasi (proxy error parsing) | < 8% |
| Kualitas | Kegagalan pengiriman | < 0,5% |
| Monetisasi | Free → Paid (30 hari) | ≥ 8% |
| Monetisasi | Churn bulanan | < 6% |
| Ekonomi unit | Biaya LLM per pengguna berbayar per bulan | < 15% dari ARPU |
| Kepuasan | CSAT setelah 14 hari | ≥ 4,3/5 |

---

## 14. Rencana Rilis

| Fase | Cakupan | Durasi _(asumsi)_ | Exit criteria |
| --- | --- | --- | --- |
| **M0 — Foundation** | Channel gateway WA, akun & onboarding, scheduler durable | 4 minggu | Pengingat sederhana terkirim tepat waktu di staging |
| **M1 — MVP (private beta)** | F1 Reminder, F2 To-do, F3 Memori, F10 dashboard minimal, F11 billing | 6 minggu | 100 beta user; ketepatan kirim ≥ 99%; akurasi parsing ≥ 90% |
| **M2 — Public Launch** | Telegram, F9 persona, promo Rp19k, referral | 4 minggu | 1.000 pengguna terdaftar; konversi berbayar ≥ 5% |
| **M3 — Depth** | F4 brankas, F5 kontak, F6 dokumen & voice note, F7 Google Calendar/Drive | 8 minggu | Fitur berbayar dipakai ≥ 40% pelanggan; churn < 8% |
| **M4 — Team** | F8 workspace, assign tugas, laporan progres | 8 minggu | 50 workspace aktif; rata-rata ≥ 3 anggota per workspace |

---

## 15. Risiko & Mitigasi

| # | Risiko | Dampak | Mitigasi |
| --- | --- | --- | --- |
| R1 | Kebijakan/biaya WhatsApp Business API berubah atau nomor diblokir | Kritis — kanal utama mati | Telegram sebagai kanal kedua sejak awal; multi-number failover; patuhi aturan template & opt-in secara ketat |
| R2 | Salah parsing waktu menyebabkan pengingat meleset | Tinggi — kepercayaan hilang | Konfirmasi wajib dengan waktu lengkap; eval suite datetime; ambang klarifikasi |
| R3 | Biaya LLM melebihi ARPU pada pengguna berat | Tinggi — margin negatif | Routing model berjenjang, caching, fair-use cap, monitoring biaya per pengguna |
| R4 | Insiden kebocoran data pribadi/brankas | Kritis — hukum & reputasi | Enkripsi per-pengguna, redaksi log, akses produksi terbatas & teraudit, pentest sebelum GA |
| R5 | Pengguna menganggap bot spam lalu memblokir | Sedang | Batas frekuensi pesan, kontrol "stop"/mute, digest alih-alih banyak pesan terpisah |
| R6 | Kompetitor (termasuk Memoris) bergerak lebih cepat | Sedang | Fokus pada keandalan & recall lintas entitas sebagai pembeda, bukan perlombaan jumlah fitur |
| R7 | Retensi turun setelah kebaruan hilang | Tinggi | Ringkasan harian yang bernilai, pengingat berulang yang lengket, laporan mingguan pencapaian |
| R8 | Ketergantungan pada satu penyedia LLM | Sedang | Abstraksi provider; eval lintas model; kemampuan gagal-alih |

---

## 16. Pertanyaan Terbuka

1. Apakah tier gratis dibatasi oleh **jumlah pengingat aktif** atau **jumlah pesan AI per bulan**? Batas berbasis pengingat lebih mudah dipahami; batas berbasis pesan lebih melindungi margin.
2. Mode Tim dijual per pengguna atau per workspace dengan kuota anggota? Per pengguna lebih standar; per workspace lebih menarik untuk UMKM Indonesia.
3. Brankas memakai kunci turunan PIN pengguna (zero-knowledge, tidak bisa dipulihkan bila PIN hilang) atau kunci terkelola (bisa dipulihkan, tapi operator secara teknis mampu membuka)? Perlu keputusan eksplisit sebelum M3.
4. Nomor WhatsApp: satu nomor bersama untuk semua pengguna, atau nomor terdedikasi untuk pelanggan Pro? Berpengaruh pada biaya dan risiko pemblokiran.
5. Seberapa jauh Memoria boleh proaktif tanpa diminta (mis. menyarankan pengingat dari isi dokumen)? Perlu batasan agar tidak terasa mengintip.
6. Apakah bahasa daerah (Jawa, Sunda) perlu didukung di eval set v1?

---

## 17. Lampiran

### 17.1 Glosarium

- **Pre-alert** — pengingat tambahan sebelum waktu utama.
- **CS window** — jendela 24 jam WhatsApp di mana pesan bebas template dapat dikirim.
- **RRULE** — standar iCalendar untuk mendeskripsikan pengulangan.
- **Recall** — kemampuan menjawab pertanyaan atas informasi yang pernah disimpan pengguna.

### 17.2 Sumber

- [Memoris — Asisten AI Pribadi Lewat Chat](https://memoris.id/)
- [Blog Seakun — Sulap WhatsApp Jadi Asisten Pribadi Cerdas Bareng Memoris](https://blog.seakun.id/detail/sulap-whatsapp-jadi-asisten-pribadi-cerdas-bareng-memoris-02062026-080246)
- [IDN Times — Asisten Pribadi Berbasis AI Hadir di WhatsApp](https://www.idntimes.com/tech/trend/rifki-wuda-sudirman/asisten-pribadi-berbasis-ai-hadir-di-whatsapp)

### 17.3 Riwayat revisi

| Versi | Tanggal | Perubahan |
| --- | --- | --- |
| 1.0 | 2026-08-19 | Draft awal |
