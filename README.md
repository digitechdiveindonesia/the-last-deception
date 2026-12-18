# THE LAST DECEPTION — The Awakening

Game FPS web berdasarkan script film Cinora Originals Season 1 (60 episode),
dikompres jadi 5 chapter berurutan mengikuti petualangan Elias Kane di dunia
checkpoint biometrik / chip 666 tahun 2049.

- **Main:** https://the-last-deception.vercel.app
- **Repo:** https://github.com/digitechdiveindonesia/the-last-deception
- Satu file `index.html` (±2,8 MB, semua aset ter-inline), tanpa build step.
  Push ke branch `main` memicu deploy production otomatis di Vercel
  (project `the-last-deception` terhubung ke repo ini).

## Isi game

1. **The Ghost System** — fasilitas Axiom, node hantu, robot keamanan menyerang
2. **Blackout / The Hunt** — kota gelap, tentara bayaran + drone, Mara sekutu
3. **Safe Zone — PROTOCOL 666** — checkpoint chip, status NO CHIP — DETAIN, siaran Herald
4. **False Peace / Empty Shelves** — distrik ransum untuk Maya & Lily
5. **Operation: Armageddon** — kompleks komando, unit berat, ending
   "You thought the war had begun. It hasn't." → PART II — THE FALSE GOD

Dialog kunci script masuk persis + terjemahan. Catatan: script menyebut
sistem/checkpoint biometrik terpusat; framing chip 666 dari Ferry dipakai
sebagai mekanik game (Elias menolak chip, diburu scanner).

## Kontrol

- Desktop: WASD + mouse pointer-lock, Shift sprint, Space lompat, klik tembak,
  klik kanan ADS, R reload, E interaksi
- HP: joystick + tombol TEMBAK dan tombol aksi. Upgrade kontrol HP
  (18 Desember 2026): joystick floating muncul di titik jempol kiri
  menyentuh (area 45% kiri layar) dengan deadzone 0,12 biar nggak drift,
  dorong joystick penuh ke depan = sprint (pakai stamina yang sama dengan
  Shift di desktop), dan semua tombol aksi anti-nyangkut (touchcancel
  ditangani, tembakan nggak nyala terus kalau sentuhan kepotong
  gesture/notifikasi)
- HUD: objektif, kompas, penanda jarak, status CHIP: NONE — UNREGISTERED,
  HP regenerasi, suara synth WebAudio

## Grafik (putaran kedua RATA KANAN, 18 Desember 2026)

- 4 tekstur fotorealistik tileable (aspal basah retak, beton kotor, panel metal
  berkarat, tanah puing) sebagai map + bump + roughness
- Material PBR/clearcoat (senjata, kendaraan, kaca gedung, genangan),
  bayangan PCFSoft hingga 4096 mengikuti pemain
- Langit senja berawan + burung jauh + kilat sesekali, hujan abu
- Dunia padat: puing/kertas/semak kering/pecahan kaca instanced, kabel
  menjuntai, tong api berlampu, manhole
- Detail model robot/tentara/Mara/drone/kendaraan/gedung naik kelas
- Efek perang: bullet-hole decal, selongsong kuningan terpental, cahaya ledakan
- Post-processing sinematik Ultra: bloom terkalibrasi, chromatic aberration,
  motion/ADS blur, sharpen, color grade teal-orange, lens dirt, vignette, grain
- Pemilih kualitas RATA KANAN (Ultra, default desktop) / TINGGI (default HP,
  bisa dinaikkan ke Ultra) / SEDANG, FPS meter, auto-scale resolusi/partikel

Penilaian Ferry (18 Desember 2026): grafiknya masih terasa kotak-kotak
kayak Roblox — diterima apa adanya untuk deploy pertama ini; upgrade visual
berikutnya menyusul. Jujur: ini plafon FPS web prosedural satu file, bukan
fotorealistik sekelas Call of Duty asli.

## Status verifikasi

- Audit desktop + mobile lolos tanpa console error; probe terverifikasi:
  layar judul, kartu cerita, masuk gameplay Chapter 1, tembak, HUD terbaca,
  FPS meter terbaca (31 FPS di renderer software audit).
- Belum terverifikasi probe: playthrough penuh Chapter 2–5 sampai ending,
  pointer-lock/drag-look, joystick ditahan, audio.
- Bloom/post/shadow 4096/kepadatan penuh hanya aktif di GPU asli perangkat;
  di renderer software game auto-degrade agar tetap jalan.

## Serah-terima

Game ini bisa dilanjutkan dari akun Muse mana pun yang terhubung ke GitHub
Ferry (`digitechdiveindonesia`): edit `index.html`, push ke `main`, Vercel
deploy production otomatis ke alamat yang sama. Space Muse asal:
`the-last-deception-the-awakening` (belum dibagikan publik).

Deploy pertama: 18 Desember 2026, project Vercel `the-last-deception`
(`prj_kwbUjfMM6Edt23XSSBvYZyTJPPbW`) terhubung ke repo ini, production
https://the-last-deception.vercel.app dari commit game pertama di `main`.
