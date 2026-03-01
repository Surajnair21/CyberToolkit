# 🔐 CipherKit — Cybersecurity Toolkit

🌐 **Live Demo → [surajnair21.github.io/CyberToolkit]((https://surajnair21.github.io/CyberToolkit/cybersec-toolkit.html))**

A feature-rich, single-file cybersecurity toolkit that runs entirely in your browser. No server, no dependencies, no data leaves your device.

![HTML](https://img.shields.io/badge/HTML-Single%20File-orange?style=flat-square&logo=html5)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![Client Side](https://img.shields.io/badge/Client--Side-Only-green?style=flat-square)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen?style=flat-square)

---

## ✨ Features

| Tool | Description |
|------|-------------|
| ⚡ **Password Generator** | Generate secure passwords with configurable length (6–128), character sets, and ambiguous character exclusion. Supports batch generation of 5 at once. |
| 🔍 **Strength Checker** | Live password analysis with entropy calculation, 7-point criteria scoring, and an animated strength bar. |
| 🔒 **Hash Generator** | Generate SHA-1, SHA-256, SHA-384, and SHA-512 hashes using the browser's native Web Crypto API. |
| 🔐 **Classic Ciphers** | Caesar cipher (any shift 0–25) and Vigenère cipher — encrypt and decrypt with ease. |
| 📦 **Base64** | Encode and decode any text to/from Base64. |
| 🛡️ **AES-256-GCM** | Industry-standard 256-bit encryption using the Web Crypto API with PBKDF2 key derivation and a random IV per encryption. |
| ⚙️ **DES** | Full DES implementation in pure JavaScript supporting ECB and CBC modes with PKCS7 padding. Included for educational purposes. |

---

## 🚀 Getting Started

No installation needed. Just open the file.

```bash
# Clone the repo
git clone https://github.com/Surajnair21/CyberToolkit.git

# Open in browser
open cipherkit.html
```

Or simply **download `cipherkit.html`** and double-click it — it runs entirely offline.

---

## 🛡️ AES-256-GCM Details

- Key derivation: **PBKDF2** with SHA-256, 100,000 iterations
- Mode: **AES-GCM** (authenticated encryption — detects tampering)
- IV: 12-byte random IV generated fresh for every encryption
- Output: **Base64-encoded** string with IV prepended
- To decrypt, paste the Base64 output back and use the same key

---

## ⚙️ DES Details

> ⚠️ **DES is cryptographically broken** and should never be used for real security. It is included here purely for learning how block ciphers work.

- Key: exactly **8 characters**
- Modes: **ECB** (Electronic Codebook) and **CBC** (Cipher Block Chaining)
- Padding: **PKCS7**
- Encrypt output is **hex**; decrypt expects hex input

---

## 🔒 Privacy

- **100% client-side** — all operations run in your browser
- **Zero network requests** (except loading Google Fonts on first open)
- **No tracking, no analytics, no data collection**
- Works fully **offline** after the first load

---

## 🧰 Tech Stack

- Vanilla **HTML + CSS + JavaScript** — single file, zero build step
- [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) for AES-256-GCM, SHA hashing, and secure random number generation
- Custom **DES implementation** in pure JS (no libraries)
- Fonts: [Share Tech Mono + Syne](https://fonts.google.com/) via Google Fonts

---

## 📁 Project Structure

```
cipherkit.html   ← The entire app (HTML + CSS + JS in one file)
README.md        ← This file
```

---

## 🖥️ Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome 60+ | ✅ Full |
| Firefox 57+ | ✅ Full |
| Edge 79+ | ✅ Full |
| Safari 11+ | ✅ Full |

> Requires a browser with Web Crypto API support. All modern browsers qualify.

---

## 📜 License

MIT License — free to use, modify, and distribute.

---

## 🙌 Contributing

Pull requests are welcome! If you'd like to add a new tool or improve an existing one, feel free to open an issue or PR at [github.com/Surajnair21/CyberToolkit](https://github.com/Surajnair21/CyberToolkit).

---

<p align="center">Made with 🔐 for fun and learning</p>
