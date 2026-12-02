# Luahan Rasa — Ruang Luah MRSM Taiping

Ruang untuk pelajar meluahkan emosi dengan menulis, dan dashboard untuk guru/kaunselor memahami emosi pelajar.

- `index.html` — halaman pelajar: pilih emosi, tulis, lepaskan dengan animasi (Bakar / Belon / Hanyut / Ronyok). Disimpan **tanpa nama** (tiada nama, kelas atau ID peranti).
- `guru.html` — dashboard guru (perlu log masuk): taburan emosi, trend harian, punca/tema, perkataan kerap, luahan "Perlu perhatian" (risiko diri / buli), senarai penuh, eksport CSV.
- `ruang-luah-data.js` — senarai emosi, kata kunci risiko/buli dan tema. Ubah kata kunci di sini.
- `firebase-config.js` — config Firebase (projek `libat-urus-mrsm`).
- `database.rules.json` — Firebase Rules.

## Setup Firebase (sekali sahaja)
1. **Log masuk guru:** Firebase Console → Build → **Authentication** → Get started → Sign-in method → **Email/Password** → Enable.
2. **Akaun guru:** tab **Users** → Add user → emel & kata laluan guru/kaunselor yang dibenarkan.
3. **Tutup pendaftaran awam:** Authentication → Settings → User actions → **nyahtanda "Enable create (sign-up)"**.
4. **Rules:** Realtime Database → Rules → tampal isi `database.rules.json`, emel guru yang dibenarkan sudah dimasukkan (tambah/buang ikut keperluan) → **Publish**.
   - Rules ini juga mengekalkan laluan `libatUrus` untuk dashboard sesi libat urus (pangkalan data yang sama). Jangan buang bahagian itu selagi dashboard tersebut masih digunakan.
   - Pelajar hanya boleh **menghantar** luahan; tak boleh membaca atau memadam. Hanya emel guru yang disenaraikan boleh membaca, menanda "sudah disemak" dan memadam.

## GitHub Pages
Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
- Pelajar: `https://aizuddin13.github.io/luahan-rasa/`
- Guru: `https://aizuddin13.github.io/luahan-rasa/guru.html`

## Penting
- Pelajar dimaklumkan di skrin awal bahawa luahan disimpan tanpa nama dan dibaca oleh cikgu/kaunselor. Jangan buang notis ini.
- Bincang dengan unit kaunseling & pentadbir: siapa membaca data, tindakan bila ada luahan berisiko, dan berapa lama data disimpan. Padam data lama secara berkala.
- Pengesanan kata kunci hanya alat bantu: ada luahan berisiko yang tak dikesan, ada yang tersalah tanda. Baca juga senarai penuh.
- Skrin akhir memaparkan talian bantuan bila ada frasa berisiko: Talian HEAL 15555 (8 pagi–12 malam), Befrienders KL 03-7627 2929 (24 jam), Talian Kasih 15999 (24 jam), 999 untuk kecemasan.
