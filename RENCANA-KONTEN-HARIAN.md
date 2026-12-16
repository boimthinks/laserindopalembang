# RENCANA KONTEN HARIAN SEO LASERINDO PALEMBANG
> Strategi Dominasi Keyword Berdasarkan Riset `KEYWORD-CUTTING-PLAT.md`  
> Target: 1 Hari 1 Artikel (Total 32 Artikel Terstruktur)

File ini adalah **pelacak progres harian (tracker)** dan panduan eksekusi otomatis. Setiap kali pengguna meminta *"buat artikel apa kita hari ini"*, AI Agent akan merujuk ke file ini, mengambil antrean artikel belum selesai berikutnya, dan mengeksekusinya.

---

## SOP Eksekusi Harian untuk AI Agent

Setiap kali menjalankan tugas penulisan harian:
1. **Cek Antrean:** Cari artikel pertama dengan status `- [ ]` (belum selesai) pada daftar antrean.
2. **Tahap 1 (Riset & Arsitektur):** Gunakan skill `pakar-entity-seo` untuk melakukan:
   - LANGKAH 1: Ekstraksi Keyword (Primary, Secondary, Long-Tail, Entity Keywords).
   - LANGKAH 2: Pemetaan Entitas Schema.org dan Knowledge Graph Table (`[Subject]` -> `*Predicate*` -> `[Object]`).
   - LANGKAH 3: Outline Artikel E-E-A-T mendalam (analisis masalah lokal, mitigasi material, tabel komparasi/RAB, checklist evaluasi).
3. **Tahap 2 (Eksekusi Penulisan):** Passing hasil riset dan outline ke skill `penulis-ahli`:
   - Tulis artikel utuh dengan gaya natural, human-centric, tanpa klise AI, bebas em-dash (—) dan en-dash (–).
   - Frontmatter wajib lengkap (`title` maks 5 kata, `titleSeo` 50-60 karakter tanpa titik dua, `excerpt` 110-160 karakter, `date` hari ini, `topik`, `imgurl`, `imgalt`, `imgPrompt`, `pengantar`, `kesimpulan` + CTA WA, `published: true`, `faq` 5 item semantis).
   - Dilarang keras aksara Hanzi/non-Latin, dilarang emoji, dilarang titik dua atau penomoran angka pada heading (H1/H2).
   - Minimal 2-3 internal links (ke halaman layanan/material terkait dan `/harga/`). WAJIB menggunakan trailing slash `/` di setiap link internal (misal `/material/acp-pvc/`, `/harga/`, `/layanan/pagar/`) untuk menghindari 301 redirect.
4. **Simpan File:** Tulis atau perbarui file markdown di `src/content/blog/<slug>.md`.
5. **Update Tracker:** Ubah status `- [ ]` menjadi `- [x]` di file ini.
6. **Update SUMBER-PENGETAHUAN:** Tambahkan baris baru pada tabel `## 7.1 Topik yang Sudah Ditulis` di `SUMBER-PENGETAHUAN.md`.

---

## Daftar Antrean Artikel Harian (32 Hari)

### Kluster A: CNC Router & Non-Logam (ACP, MDF, Plywood, PVC)
- [x] **Hari 01:** `Jasa CNC Router Palembang untuk Potong ACP, Plywood, dan MDF Presisi` (Terbit: 20 Oktober 2026, Slug: `jasa-cnc-router-palembang-acp-mdf-plywood`)
  - *Target Keyword:* jasa CNC router Palembang, jasa CNC cutting, CNC router multiplek, jasa potong MDF
  - *Fokus:* Kapasitas mesin CNC router Talang Jambe (122x244 cm), ragam mata spindle router, hasil potong rapi tanpa gerigi, dan jenis material non-logam lembaran.
  
- [x] **Hari 02:** `Panduan Jasa Cutting ACP Palembang untuk Fasad Toko dan Reklame` (Terbit: 21 Oktober 2026, Slug: `jasa-cutting-acp-palembang-fasad-reklame`)
  - *Target Keyword:* jasa cutting ACP Palembang, CNC cutting ACP, cutting ACP motif, jasa lubang ACP
  - *Fokus:* ACP Seven/Marks untuk fasad ruko dan neon box, ketebalan 3mm vs 4mm, motif perforated/ornamen, dan tarif potong per lembar.

- [x] **Hari 03:** `Partisi Ruangan Minimalis dari MDF dan PVC Board Menggunakan Mesin CNC Router` (Terbit: 22 Oktober 2026, Slug: `partisi-ruangan-mdf-pvc-board-cnc-router`)
  - *Target Keyword:* CNC PVC board, jasa potong PVC board, cutting MDF, jasa cutting partisi ruangan
  - *Fokus:* Perbandingan PVC board (tahan air/lembab) vs MDF (ekonomis) untuk partisi interior rumah dan cafe di iklim lembap Palembang.

- [x] **Hari 04:** `Jasa Potong Multiplek dan Plywood dengan CNC Router untuk Pengrajin Furniture` (Terbit: 23 Oktober 2026, Slug: `jasa-potong-multiplek-plywood-cnc-router-furniture`)
  - *Target Keyword:* CNC router multiplek, jasa potong multiplek CNC, jasa CNC router plywood, cutting panel dinding
  - *Fokus:* Solusi efisiensi waktu untuk workshop mebel & interior Palembang, pemotongan kisi-kisi kabinet, ambalan, dan wall panel dekoratif presisi.

- [x] **Hari 05:** `Biaya Jasa CNC Router Per Lembar di Palembang — Rincian Bahan dan Tanpa Bahan` (Terbit: 24 Oktober 2026, Slug: `biaya-jasa-cnc-router-per-lembar-palembang`)
  - *Target Keyword:* harga jasa CNC router per lembar, harga cutting ACP per lembar, jasa CNC router tanpa bahan
  - *Fokus:* Transparansi sistem harga jasa potong per keping lembaran utuh (122x244 cm) sesuai daftar harga resmi Sriwijaya Grafika.

---

### Kluster B: Laser CO2 & Spesialis Akrilik / Advertising
- [x] **Hari 06:** `Jasa Laser Cutting Akrilik Presisi di Palembang dengan Mesin Laser CO2` (Terbit: 26 Oktober 2026, Slug: `jasa-laser-cutting-akrilik-palembang-laser-co2`)
  - *Slug Rencana:* `jasa-laser-cutting-akrilik-palembang-laser-co2`
  - *Target Keyword:* jasa laser cutting akrilik, jasa potong akrilik, jasa laser CO2, laser cutting akrilik Palembang
  - *Fokus:* Keunggulan tepi potongan bening mengkilap (*flame-polished*), beda hasil laser CO2 vs pisau cutter manual, toleransi detail rumit.

- [x] **Hari 07:** `Pembuatan Huruf Timbul dan Logo Kantor Custom dari Akrilik Laser Cutting` (Terbit: 27 Oktober 2026, Slug: `huruf-timbul-logo-kantor-akrilik-laser-cutting`)
  - *Slug Rencana:* `huruf-timbul-logo-kantor-akrilik-laser-cutting`
  - *Target Keyword:* jasa cutting huruf akrilik, huruf timbul akrilik, potong huruf akrilik, cutting logo akrilik
  - *Fokus:* Standardisasi akurasi huruf kecil font lekuk, kombinasi akrilik solid dan spon eva untuk signage instansi/perusahaan di Palembang.

- [x] **Hari 08:** `Cara Hitung Tarif Jasa Potong Laser Akrilik Per Menit di Palembang` (Terbit: 29 Oktober 2026, Slug: `tarif-jasa-potong-laser-akrilik-per-menit-palembang`)
  - *Slug Rencana:* `tarif-jasa-potong-laser-akrilik-per-menit-palembang`
  - *Target Keyword:* harga cutting akrilik, tarif laser CO2 per menit, jasa cutting akrilik tanpa bahan
  - *Fokus:* Simulasi sistem hitung durasi kerja mesin (Rp 4.000/menit), tips optimasi alur vektor agar waktu potong efisien dan hemat biaya.

- [x] **Hari 09:** `Laser Cutting Akrilik untuk Neon Box dan Signage Usaha Kekinian` (Terbit: 30 Oktober 2026, Slug: `laser-cutting-akrilik-neon-box-signage`)
  - *Slug Rencana:* `laser-cutting-akrilik-neon-box-signage`
  - *Target Keyword:* laser cutting akrilik untuk neon box, akrilik signage, cutting akrilik susu, jasa cutting akrilik reklame
  - *Fokus:* Penggunaan akrilik susu sebagai diffuser lampu LED yang merata, teknik sambungan interlocking box akrilik tanpa paku.

- [x] **Hari 10:** `Jasa Pembuatan Nomor Rumah dan Plakat Akrilik Custom Laser Cutting` (Terbit: 31 Oktober 2026, Slug: `nomor-rumah-plakat-akrilik-custom-laser-cutting`)
  - *Slug Rencana:* `nomor-rumah-plakat-akrilik-custom-laser-cutting`
  - *Target Keyword:* jasa cutting akrilik untuk nomor rumah, jasa laser cutting plakat akrilik, cutting akrilik custom satuan
  - *Fokus:* Permintaan pasar ritel cluster perumahan Palembang untuk plat nomor rumah estetik, souvenir, dan plakat wisuda/penghargaan.

---

### Kluster C: Fiber Laser Logam Khusus (Stainless, Galvanis, Aluminium & Plat Tebal)
- [x] **Hari 11:** `Jasa Laser Cutting Stainless Steel di Palembang — Pilih Grade 201 atau 304` (Terbit: 01 November 2026, Slug: `laser-cutting-stainless-steel-palembang-201-304`)
  - *Slug Rencana:* `laser-cutting-stainless-steel-palembang-201-304`
  - *Target Keyword:* jasa laser cutting stainless, laser cutting stainless steel, harga laser cutting stainless per meter
  - *Fokus:* Analisis ketahanan karat di Palembang, perbedaan potongan gas nitrogen (bersih) vs oksigen, ketebalan 0,8 – 3 mm.

- [x] **Hari 12:** `Keunggulan Plat Galvanis dan Aluminium untuk Laser Cutting Eksterior` (Terbit: 02 November 2026, Slug: `plat-galvanis-aluminium-laser-cutting-eksterior`)
  - *Slug Rencana:* `plat-galvanis-aluminium-laser-cutting-eksterior`
  - *Target Keyword:* jasa laser cutting galvanis, jasa laser cutting aluminium, jasa cutting plat galvanis
  - *Fokus:* Plat galvanis anti karat hemat biaya vs plat aluminium bobot ringan, karakteristik pemotongan fiber laser berdaya tinggi.

- [x] **Hari 13:** `Jasa Potong Plat Besi Tebal hingga 12 mm dengan Mesin Fiber Laser` (Terbit: 05 November 2026, Slug: `potong-plat-besi-tebal-12mm-fiber-laser-palembang`)
  - *Slug Rencana:* `potong-plat-besi-tebal-12mm-fiber-laser-palembang`
  - *Target Keyword:* laser cutting plat tebal, laser cutting plat tipis, jasa potong plat laser presisi
  - *Fokus:* Kemampuan potong plat mild steel tebal untuk base plate tiang gedung, flange pipa, komponen mesin, dan ornamen gerbang besar.

- [x] **Hari 14:** `Jasa Laser Cutting Tanpa Bahan — Solusi Bawa Plat Sendiri di Palembang` (Terbit: 09 November 2026, Slug: `jasa-laser-cutting-tanpa-bahan-bawa-plat-sendiri`)
  - *Slug Rencana:* `jasa-laser-cutting-tanpa-bahan-bawa-plat-sendiri`
  - *Target Keyword:* jasa laser cutting tanpa bahan, jasa potong plat per meter, jasa potong plat bahan sendiri
  - *Fokus:* Syarat membawa material sendiri (bebas karat berlebih, plat tidak melengkung), verifikasi file, dan tarif murni jasa potong per m².

---

### Kluster D: Elemen Arsitektural & Ornamen Bangunan
- [x] **Hari 15:** `Railing Tangga dan Balkon Laser Cutting — Inspirasi Desain dan Ketebalan Plat` (Terbit: 11 November 2026, Slug: `railing-tangga-balkon-laser-cutting-palembang`)
  - *Slug Rencana:* `railing-tangga-balkon-laser-cutting-palembang`
  - *Target Keyword:* jasa cutting plat untuk railing tangga, ornamen plat besi, railing balkon laser cut
  - *Fokus:* Standar keamanan railing anak tangga (tebal plat minimal 1.5mm, kerapatan motif), finishing cat powder coating tahan gores.

- [x] **Hari 16:** `Secondary Skin Fasad Laser Cutting untuk Meredam Panas Gedung dan Ruko` (Terbit: 14 November 2026, Slug: `secondary-skin-fasad-laser-cutting-gedung-ruko`)
  - *Slug Rencana:* `secondary-skin-fasad-laser-cutting-gedung-ruko`
  - *Target Keyword:* secondary skin motif, panel fasad bangunan, laser cutting fasad Palembang
  - *Fokus:* Efisiensi pendinginan ruangan (turun 3-5°C), pereduksi sinar matahari langsung ke kaca ruko di Palembang, tampilan futuristik.

- [x] **Hari 17:** `Ornamen Plat Perforasi Custom untuk Dekorasi Dinding dan Plafon Modern` (Terbit: 17 November 2026, Slug: `ornamen-plat-perforasi-custom-dinding-plafon`)
  - *Slug Rencana:* `ornamen-plat-perforasi-custom-dinding-plafon`
  - *Target Keyword:* plat perforasi motif custom, ornamen besi custom, panel dekoratif besi
  - *Fokus:* Pola lubang bergradasi (perforated sheet) vs pola artistik bebas untuk ceiling hotel, partisi lobi kantor, dan fasad modern.

- [x] **Hari 18:** `Pagar dan Partisi Motif Islami untuk Masjid dan Mushola di Palembang` (Terbit: 18 November 2026, Slug: `pagar-partisi-motif-islami-masjid-palembang`)
  - *Slug Rencana:* `pagar-partisi-motif-islami-masjid-palembang`
  - *Target Keyword:* cutting plat motif Islami, cutting motif kaligrafi laser cutting, jasa laser cutting partisi masjid
  - *Fokus:* Kaidah pembuatan sambungan huruf kaligrafi Arab agar kokoh saat dipotong laser, pemilihan plat galvanis anti karat untuk area ibadah.

- [x] **Hari 19:** `Plat Nama Usaha dan Logo Perusahaan Berbahan Plat Besi Finishing Doff`
  - *Slug Rencana:* `plat-nama-usaha-logo-besi-finishing-doff`
  - *Target Keyword:* jasa potong plat nama, plat nama custom, logo plat besi
  - *Fokus:* Gaya industrial rustic vs modern minimalis, kombinasi plat potong laser dengan lampu warm white backlight.

---

### Kluster E: Kemitraan B2B & Kompatibilitas File Desain
- [x] **Hari 20:** `Kemitraan Jasa Potong Plat Laser Cutting untuk Bengkel Las se-Palembang` (Terbit: 24 November 2026, Slug: `kemitraan-jasa-potong-plat-bengkel-las-palembang`)
  - *Slug Rencana:* `kemitraan-jasa-potong-plat-bengkel-las-palembang`
  - *Target Keyword:* jasa cutting plat untuk bengkel las, jasa potong besi custom, cutting plat per lembar
  - *Fokus:* Sinergi B2B: bengkel las tidak perlu investasi mesin mahal, cukup subkontrak motif ke Laserindo Palembang untuk menambah portofolio pagar mewah.

- [x] **Hari 21:** `Subkontrak Cutting ACP dan Akrilik untuk Kontraktor Reklame dan Advertising` (Draft: 4 Desember 2026, Slug: `subkontrak-cutting-acp-akrilik-advertising-palembang`)
  - *Slug Rencana:* `subkontrak-cutting-acp-akrilik-advertising-palembang`
  - *Target Keyword:* jasa cutting ACP untuk kontraktor reklame, jasa potong akrilik huruf timbul, jasa cutting akrilik partai besar
  - *Fokus:* Kecepatan produksi deadline ketat tender advertising, toleransi presisi tinggi, dan skema harga khusus rekanan bisnis.

- [x] **Hari 22:** DIGANTI. Topik file DXF, DWG, dan CorelDRAW sudah ditulis lengkap di sriwijayagrafika.com (`standar-format-file-dxf-laser-cutting`). Menulis topik sama di sini akan membuat dua situs sendiri berebut kueri yang sama.
  - *Pengganti:* `Pagar Geser Motif Laser Cutting dan Rel yang Kuat` (`pagar-geser-motif-laser-cutting-rel-palembang`)
  - *Target Keyword:* pagar geser laser cutting, sliding gate besi motif, harga pagar geser besi

- [x] **Hari 23:** DIGANTI karena alasan yang sama dengan Hari 22.
  - *Pengganti:* `Teralis Jendela Minimalis Laser Cutting` (`teralis-jendela-minimalis-laser-cutting-palembang`)
  - *Target Keyword:* teralis jendela minimalis, teralis laser cutting, teralis besi motif

- [x] **Hari 24:** `Potong Plat dari Foto dan Sketsa via Redraw Vektor` (Draft: 28 November 2026, Slug: `potong-plat-dari-foto-sketsa-redraw-desain`)
  - *Slug Rencana:* `potong-plat-dari-foto-sketsa-redraw-desain`
  - *Target Keyword:* jasa laser cutting desain dari foto, jasa cutting plat gambar sendiri, cutting plat sesuai desain
  - *Fokus:* Solusi bagi customer atau desainer yang hanya membawa foto contoh dari Pinterest/Instagram; proses konversi foto ke file vector siap potong.

---

### Kluster F: Transaksi, Estimasi Biaya & Geo-Targeting Sumsel
- [x] **Hari 25:** `Biaya Pagar Laser Cutting Terima Jadi Per Meter` (Draft: 27 November 2026, Slug: `biaya-pagar-laser-cutting-terima-jadi-per-meter-palembang`)
  - *Target Keyword:* harga laser cutting motif per meter, harga laser cutting plat besi, biaya jasa cutting plat custom
  - *Fokus:* Rincian komponen harga terima jadi (plat besi motif + rangka pipa hollow galvanis + engsel/kunci + cat epoxy/PU + ongkos pasang).

- [x] **Hari 26:** DIGANTI. Topik bahan sendiri sudah ditulis di artikel `jasa-laser-cutting-tanpa-bahan-bawa-plat-sendiri`.
  - *Pengganti:* `Grafir Akrilik Laser untuk Plakat dan Signage` (`grafir-akrilik-laser-plakat-souvenir-palembang`)
  - *Target Keyword:* jasa grafir akrilik, ukir akrilik laser, plakat akrilik Palembang

- [x] **Hari 27:** `Jasa Laser Cutting Sukarami Palembang Dekat Talang Jambe` (Draft: 29 November 2026, Slug: `jasa-laser-cutting-cnc-router-sukarami-palembang`)
  - *Slug Rencana:* `jasa-laser-cutting-cnc-router-sukarami-palembang`
  - *Target Keyword:* jasa laser cutting Sukarami, jasa laser cutting Palembang, workshop laser cutting Talang Jambe
  - *Fokus:* Aksesibilitas workshop di Talang Jambe Sukarami, kemudahan bongkar muat plat lembaran besar tanpa hambatan jalan kota.

- [x] **Hari 28:** `Layanan Laser Cutting Plat Besi dan Kanopi untuk Wilayah Banyuasin dan Sekitarnya` (Draft: 5 Desember 2026, Slug: `layanan-laser-cutting-plat-kanopi-banyuasin`)
  - *Slug Rencana:* `layanan-laser-cutting-plat-kanopi-banyuasin`
  - *Target Keyword:* jasa CNC router Banyuasin, laser cutting plat besi Banyuasin, kanopi laser cutting
  - *Fokus:* Jangkauan survey dan pemasangan ke perumahan Talang Kelapa, Kenten Laut, Tanjung Lago, hingga Pangkalan Balai.

- [x] **Hari 29:** `Jasa Laser Cutting Plat Pagar dan Ornamen untuk Wilayah Prabumulih` (Draft: 6 Desember 2026, Slug: `jasa-laser-cutting-pagar-ornamen-prabumulih`)
  - *Slug Rencana:* `jasa-laser-cutting-pagar-ornamen-prabumulih`
  - *Target Keyword:* jasa laser cutting Prabumulih, pagar laser cutting Prabumulih, jasa potong plat motif
  - *Fokus:* Solusi fabrikasi panel ornamen dan pagar potong laser siap rakit dengan pengiriman aman ke Kota Prabumulih.

- [x] **Hari 30:** `Pengiriman Panel Laser Cutting dan Ornamen ke Muara Enim dan Lahat` (Draft: 7 Desember 2026, Slug: `pengiriman-panel-laser-cutting-muara-enim-lahat`)
  - *Slug Rencana:* `pengiriman-panel-laser-cutting-muara-enim-lahat`
  - *Target Keyword:* jasa cutting plat Muara Enim, jasa laser cutting Sumatera Selatan
  - *Fokus:* Proteksi kemasan packing kayu khusus untuk ekspedisi plat logam jarak jauh ke kawasan industri/pertambangan Muara Enim & Lahat.

- [x] **Hari 31:** `Plat Nama dan Nomor Rumah Akrilik untuk Cluster Perumahan` (Draft: 30 November 2026, Slug: `plat-nama-nomor-rumah-akrilik-cluster-perumahan-palembang`)
  - *Slug Rencana:* `laser-cutting-plat-nama-nomor-rumah-perumahan-palembang`
  - *Target Keyword:* jasa cutting plat nomor rumah, jasa potong akrilik untuk nomor rumah, ornamen pagar custom
  - *Fokus:* Paket pemesanan massal untuk developer cluster perumahan baru di Seberang Ulu, Jakabaring, Alang-Alang Lebar, dan Gandus.

- [x] **Hari 32:** `Mengapa Memilih Sriwijaya Grafika & Laserindo Palembang — Dedikasi Sejak 2008` (Draft: 8 Desember 2026, Slug: `mengapa-memilih-sriwijaya-grafika-laserindo-palembang`)
  - *Slug Rencana:* `mengapa-memilih-sriwijaya-grafika-laserindo-palembang`
  - *Target Keyword:* jasa laser cutting Palembang, cutting laser Palembang, jasa CNC router Palembang
  - *Fokus:* Otoritas brand, rekam jejak 16+ tahun sejak 2008, workshop 3 jenis mesin terpadu, garansi 1 tahun, dan misi sosial pemberdayaan tenaga kerja inklusif.

---

### Tambahan Batch Draft Desember 2026

- [x] **Hari 33:** `Pagar Lipat Motif Laser Cutting untuk Ruko Palembang` (Draft: 9 Desember 2026, Slug: `pagar-lipat-motif-laser-cutting-ruko-palembang`)
  - *Target Keyword:* pagar lipat laser cutting, folding gate motif besi, pagar lipat ruko Palembang
  - *Fokus:* Jumlah daun dan rel atas sebagai penentu utama, ketebalan plat 1,4 mm untuk getaran harian, serta perawatan rel agar tidak macet.

- [x] **Hari 34:** `Gapura Perumahan Motif Laser Cutting` (Draft: 10 Desember 2026, Slug: `gapura-perumahan-motif-laser-cutting-palembang`)
  - *Target Keyword:* gapura perumahan laser cutting, gerbang cluster besi motif, gapura perumahan Palembang
  - *Fokus:* Gerbang masuk cluster dihitung per unit karena lebar bukaan 6 sampai 8 meter, beban ditumpu rel dan roda, tiang serta pondasi rel menjadi penentu umur gerbang, dan nama perumahan dipotong plat agar tidak ada huruf lepas.

- [x] **Hari 35:** `Display Akrilik Custom untuk UMKM` (Draft: 11 Desember 2026, Slug: `display-akrilik-custom-umkm-palembang`)
  - *Target Keyword:* display akrilik custom, jasa potong akrilik display, rak akrilik UMKM Palembang
  - *Fokus:* Ketebalan akrilik menurut ukuran rak (3 mm, 5 mm, 8 sampai 10 mm), beda akrilik cast dan extruded saat dipotong laser CO2, sambungan lidah alur untuk display bongkar pasang bazar, serta simulasi biaya Rp 4.000 per menit.

- [x] **Hari 36:** `Pintu Besi Motif Laser Cutting` (Draft: 12 Desember 2026, Slug: `pintu-besi-motif-laser-cutting-palembang`)
  - *Target Keyword:* pintu besi motif laser cutting, pintu laser cutting Palembang, pintu besi minimalis motif
  - *Fokus:* Pintu bukan pagar yang diberi engsel, area motif dibatasi 20 sampai 30 persen dan dijauhkan dari kunci serta handle, rangka hollow 4x4 dengan penguat diagonal, tiga sampai empat engsel bearing, dan karat sisi dalam yang sering tidak dicat.

- [x] **Hari 37:** `Kanopi Atap Transparan Polycarbonate` (Draft: 13 Desember 2026, Slug: `kanopi-atap-transparan-polycarbonate-palembang`)
  - *Target Keyword:* atap kanopi transparan Palembang, polycarbonate kanopi carport, kanopi bening milky
  - *Fokus:* Beda bening dan milky terhadap silau serta panas, ketebalan 5 sampai 10 mm menurut jarak gording, kemiringan minimal lima derajat, dan sisi lapisan UV yang wajib menghadap ke atas.

- [x] **Hari 38:** `Renovasi Pagar Besi Lama` (Draft: 14 Desember 2026, Slug: `renovasi-pagar-besi-lama-palembang`)
  - *Target Keyword:* renovasi pagar besi Palembang, cat ulang pagar besi, ganti panel pagar laser
  - *Fokus:* Cara menilai karat dengan ketukan dan tusukan, kapan cat ulang cukup, kapan rangka harus diganti, serta opsi ganti panel motif tanpa membongkar rangka.

- [x] **Hari 39:** `Bangku Taman dan Planter Plat` (Draft: 15 Desember 2026, Slug: `bangku-taman-planter-plat-laser-cutting-palembang`)
  - *Target Keyword:* bangku taman plat laser cutting, planter besi custom Palembang, furnitur luar ruang besi
  - *Fokus:* Ketebalan plat dan rusuk dudukan, motif yang tidak boleh memutus area tumpu, drainase serta lapisan dalam planter, dan finishing yang menjangkau bagian dalam.

- [x] **Hari 40:** `Jasa Tekuk dan Rol Plat` (Draft: 16 Desember 2026, Slug: `jasa-tekuk-rol-lipat-plat-besi-palembang`)
  - *Target Keyword:* jasa tekuk plat besi Palembang, rol plat besi, lipat tepi plat laser cutting
  - *Fokus:* Radius minimal menurut ketebalan, pengaruh arah serat, urutan potong motif versus tekuk, dan arah hadap lipatan yang menentukan umur komponen.

- [x] **Hari 41:** `Plafon PVC dan Ornamen CNC` (Draft: 17 Desember 2026, Slug: `ornamen-plafon-laser-cutting-pvc-acp-palembang`)
  - *Target Keyword:* ornamen plafon PVC board, CNC cutting plafon Palembang, jasa potong ACP plafon
  - *Fokus:* Beda PVC foam board vs ACP untuk panas atap Palembang, ketebalan panel sesuai jarak rangka, penataan backlight LED tanpa hotspot, dan tarif potong CNC router per lembar.

- [x] **Hari 42:** `Wall Panel Dinding WPC CNC` (Draft: 18 Desember 2026, Slug: `wall-panel-dinding-wpc-hmr-cnc-router-palembang`)
  - *Target Keyword:* wall panel CNC router Palembang, jasa potong HMR dinding, WPC PVC panel dinding
  - *Fokus:* Perbandingan MDF biasa, HMR hijau, dan WPC/PVC untuk dinding lembap Palembang, batas kedalaman alur maksimal sepertiga ketebalan, pemasangan dengan reng belakang, dan tarif per lembar.

- [x] **Hari 43:** `Kanopi Rangka Hollow Galvanis` (Draft: 19 Desember 2026, Slug: `kanopi-laser-cutting-rangka-hollow-galvanis-wf-palembang`)
  - *Target Keyword:* rangka kanopi hollow galvanis Palembang, kanopi laser cutting WF, tebal hollow kanopi
  - *Fokus:* Pemilihan hollow galvanis vs profil baja WF sesuai bentang carport, ketebalan riil vs besi banci, jarak reng, pengelasan dynabolt ke balok beton, dan perlindungan las epoxy zinc-rich.
