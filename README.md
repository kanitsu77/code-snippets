# 🚀 Snippet Web

Web untuk browse dan share code snippet, dengan admin panel untuk kelola konten.

---

## ⚙️ Setup Awal

### 1. Install dependencies
```bash
npm install
```

### 2. Buat GitHub Repo
- Buat repo baru di GitHub bernama `code-snippets`
- Set sebagai **Public** (agar API bisa diakses)
- Inisialisasi dengan README

### 3. Buat GitHub Token
- Buka https://github.com/settings/tokens
- Klik "Generate new token (classic)"
- Centang scope: **repo** (full control)
- Copy token yang dihasilkan

### 4. Isi `.env.local`
```env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxx
GITHUB_USERNAME=username_github_kamu
GITHUB_REPO=code-snippets
ADMIN_PASSWORD=password_rahasia_kamu
```

### 5. Buat struktur repo GitHub
Di repo `code-snippets`, buat file berikut:

**`snippets.json`** (isi dengan array kosong dulu):
```json
[]
```

**Folder `codes/`** — buat file placeholder `.gitkeep` di dalamnya

### 6. Jalankan lokal
```bash
npm run dev
```

Buka http://localhost:3000

---

## 🌐 Deploy ke Vercel

1. Push project ini ke GitHub repo baru (bukan `code-snippets`)
2. Buka https://vercel.com dan import repo
3. Di bagian **Environment Variables**, tambahkan semua variabel dari `.env.local`
4. Deploy!

---

## 📁 Struktur Repo `code-snippets`

```
code-snippets/
├── snippets.json     ← metadata semua snippet
└── codes/
    ├── 1234567890.js
    ├── 1234567891.py
    └── ...
```

---

## 🔐 Admin Panel

Akses di `/admin` — masukkan `ADMIN_PASSWORD` yang sudah kamu set.

Fitur:
- ✅ Tambah snippet baru
- ✅ Edit snippet existing
- ✅ Hapus snippet
- ✅ Preview langsung

---

## 📌 Catatan

- Snippet disimpan di GitHub, bukan database
- Setiap perubahan lewat admin panel = commit baru di repo GitHub
- Rate limit GitHub API: 5000 request/jam (lebih dari cukup)
