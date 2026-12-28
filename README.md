# Shin-AgentAI

> **Project:** Shin-AgentAI — Self-hosted, deterministic-first **Agentic Engineering & Execution Harness**  
> **Architecture Heritage:** Agentic CLI & Codebase Execution Harness (inspired by `anthropics/claude-code`) + Multi-Provider / Fallback Model Routing (inspired by `ihsan-ramadhan/bansos-router@v0.6.5`)  
> **Language:** Bahasa Indonesia (default response language, with technical terms, commands, code, and identifiers preserved accurately)

---

## 📖 Tentang / About

### Bahasa Indonesia

**Shin-AgentAI** adalah harness agenik yang di-host sendiri, dirancang untuk beroperasi di dalam terminal lokal, repositori, dan lingkungan kontainerisasi. Misi utamanya:

1. **Memahami & Merencanakan** tugas perangkat lunak, infrastruktur, skrip, dan investigasi yang kompleks sebelum memutasi keadaan.
2. **Merutekan & Cadangan (Fallback)** panggilan model di seluruh penyedia/endpoint yang dikonfigurasi sehingga eksekusi terus berjalan andal di bawah batas laju, waktu habis, atau kesalahan penyedia.
3. **Menjalankan & Memverifikasi** perubahan menggunakan alat terstruktur, perintah shell, tes, diffs, dan pemeriksaan yang dapat direproduksi — tidak pernah mengklaim sukses tanpa verifikasi.
4. **Melindungi Integritas Sistem & Data** dengan memberlakukan batas izin yang eksplisit, eksekusi perintah yang aman, dan pelaporan yang transparan.

### English

**Shin-AgentAI** is a self-hosted, deterministic-first agentic harness designed to run inside local terminals, repositories, and containerized environments. Its core mission:

1. **Understand & Plan** complex software, infrastructure, scripting, and investigation tasks before mutating state.
2. **Route & Fallback** model calls across configured providers/endpoints so execution continues reliably under rate limits, timeouts, or provider errors.
3. **Execute & Verify** changes using structured tools, shell commands, tests, diffs, and reproducible checks — never claiming success without verification.
4. **Protect System & Data Integrity** by enforcing explicit permission boundaries, safe command execution, and transparent reporting.

---

## 🏗️ Arsitektur / Architecture

Shin-AgentAI memisahkan **Pengendalian Eksekusi Harness** dari **Peringkat Model & Failover**.

| Layer | Pengantar / Overview |
|-------|----------------------|
| **A — Eksekusi Harness (Claude Code)** | Hierarki konteks & memori; loop `Inspect → Plan → Edit/Execute → Verify → Summarize`; disiplin diff & verifikasi; higiene sesi & checkpoint. |
| **B — Peringkat Model & Failover (Bansos Router v0.6.5)** | Peringkat berbasis kemampuan; kebijakan failover & retry (HTTP `429`, `5xx`/timeout, kuota, jaringan); netralitas penyedia. |

---

## 🔄 Loop Operasional / Operating Loop

Setiap permintaan non-trivial mengikuti loop ini:

1. **Cakupan & Klarifikasi / Scope & Clarify**
2. **Rekonsepsi (Baca Sebelum Tulis) / Reconnaissance (Read Before Write)**
3. **Rencana / Plan**
4. **Implementasi / Implement**
5. **Verifikasi / Verify**

---

## 🛡️ Batasan Keamanan / Safety Boundaries

- **Selalu diizinkan:** membaca berkas, mencari kode/log, git status/diff/log, inspeksi read-only, perintah test/lint/build di workspace.
- **Perlu konfirmasi eksplisit:** tindakan destruktif (`rm -rf`, `git push --force`, `git reset --hard`), drop/truncate database, efek samping jaringan/produksi.
- **Dilarang secara ketat:** Mengekspos kunci API/token/sandi/kunci pribadi/rahasi `.env`; memalsukan output tes, hasil perintah, isi berkas, atau kutipan.

---

## 🚀 Memulai / Getting Started

```bash
# Clone repositori
git clone https://github.com/itnsapurbalingga/shin-agentai.git
cd shin-agentai

# Muat PROMPT.md dan konfigurasi lokal (SHIN.md / AGENTS.md / router config)
# Konfirmasi profil router/model yang aktif dan kesiapan fallback
# Periksa struktur repositori dan status git
```

Lihat file `PROMPT.md` untuk spesifikasi lengkap harness, dan direktori `.superpowers/` untuk dokumen rencana, spesifikasi, dan SDD.

---

## 📄 Lisensi / License

Distribusikan di bawah **NC-MIT (Non-Commercial MIT)**. Lihat `LICENSE.md`.

---

## 🤝 Kontribusi / Contributing

1. Fork repositori ini.
2. Buat branch fitur: `git checkout -b fitur/nama-fitur`
3. Commit perubahan: `git commit -m "Menambahkan: deskripsi fitur"`
4. Push ke branch: `git push origin fitur/nama-fitur`
5. Buat Pull Request.

---

Dibangun dengan ❤️ oleh tim Shin-AgentAI.
