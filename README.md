# Portfolio Dummy Template (GitHub Pages)

Template portofolio statis sederhana (HTML, CSS, JavaScript murni tanpa build step), siap langsung di-deploy ke **GitHub Pages**.

## Struktur File
- `index.html` — Struktur halaman (Hero, About, Projects, Skills, Contact)
- `style.css` — Styling responsif + dukungan Dark/Light mode
- `script.js` — Toggle tema (tersimpan di `localStorage`) & menu mobile

## Cara Deploy ke GitHub Pages (Akun `kiabid0017`)

1. Buat repository baru di GitHub dengan nama `kiabid0017.github.io` (atau nama lain).
2. Inisialisasi git di folder ini dan set identitas lokal:
   ```powershell
   git init
   git config user.name "kiabid0017"
   git config user.email "kiabid0017@gmail.com"
   git config user.signingkey "C:\Users\azier\.ssh\id_ed25519_kiabid0017.pub"
   ```
3. Commit dan push menggunakan SSH host `github.com-kiabid0017`:
   ```powershell
   git add .
   git commit -m "Initial portfolio template"
   git branch -M main
   git remote add origin git@github.com-kiabid0017:kiabid0017/kiabid0017.github.io.git
   git push -u origin main
   ```
4. Buka **Settings → Pages** di repository GitHub, pastikan source diset ke branch `main` (`/ (root)`).
