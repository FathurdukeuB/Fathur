# visi-misi.html — slide-by-slide spec

Satu aksen: **kuning #f3c63f = "ini yang penting"**. Hanya dipakai untuk highlight kata kunci dan kata visi yang sedang aktif.

| # | Deliverable | Langkah klik | Motion & apa yang di-encode | Sources |
|---|---|---|---|---|
| 1 | Nama pemapar | — | Karakter pixel melambai sekali (sapaan); nama muncul per huruf (pixel typing) | pemilik |
| 2 | Siapa pemapar | kartu identitas (Nama, Alamat kos, Hobi, Moto hidup) | Kartu "dicetak" turun — menandai identitas resmi | placeholder |
| 3 | Tiga kata visi | 1–3: tiap kata disorot berurutan | Sorotan kuning ber-step = urutan penekanan | teks visi pemilik |
| 4–7 | Misi n melayani kata visi X | 1: judul+deskripsi, 2: frasa kunci disorot, 3: bottom line | Bar visi di atas: kata yang dilayani menyala → hubungan misi↔visi | teks misi pemilik |
| 8 | Ringkasan visi + 4 misi | 1: empat kartu misi, 2: kesimpulan | Kartu muncul berurutan = urutan misi | teks pemilik |
| 9 | Terima kasih | — | Karakter lompat senang sekali | — |

Transisi 1→2: karakter lari dari sampul dan lompat masuk ke kartu, lalu pose. Transisi 2→3: karakter lompat keluar dari kartu dan berjalan ke posisinya di slide visi. Transisi lain: wipe blok pixel diagonal ±500 ms (menandai pergantian bab). `prefers-reduced-motion`: semua instan.

## Open — needs a decision
- Isi perkenalan (nama, panggilan, kelas, alamat kos, hobi, moto hidup) — **placeholder**, diganti pemilik di blok `DATA` di atas script.
- Penampilan karakter (jilbab/kacamata/topi) — diset di `DATA.karakter`.
- Pemetaan misi 02 → "Terstruktur" adalah tafsiran; bisa diganti ke kata lain di `data-visi`.
