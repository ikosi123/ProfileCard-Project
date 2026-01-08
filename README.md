# Link In Bio — Dark

## Ringkasan
- File utama: `Card-Project.html`
- Fitur: melihat detail proyek, ikon SVG pada tiap proyek, responsive design.

## Menjalankan secara lokal
Buka `Card-Project` langsung di browser, atau jalankan server statis (mis. `http-server`).

## Deploy ke Vercel
Pilihan A — lewat antarmuka web:
1. Push folder proyek ke repository Git (GitHub/GitLab/Bitbucket).
2. Buka https://vercel.com, klik "New Project", lalu pilih repository.
3. Vercel akan mendeteksi situs statis dan langsung melakukan deploy.

Pilihan B — lewat Vercel CLI:

```bash
npm i -g vercel
cd /path/to/porto
vercel
```
Ikuti instruksi pada prompt.

## Kustomisasi cepat
- Ubah warna aksen di variabel `--accent-color` pada `:root`.
- Edit teks berjalan di elemen `.scrolling-text__inner` pada file HTML.

## Kredit
Lihat `CREDITS.md` untuk atribusi.
