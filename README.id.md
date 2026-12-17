<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.png">
  <img src="assets/lockup-light.png" width="260" alt="QShield">
</picture>

# Tinjau TLS hibrida per koneksi

[![npm version](https://img.shields.io/npm/v/qshield?color=00EBC4&label=npm)](https://www.npmjs.com/package/qshield)
[![npm total downloads](https://img.shields.io/npm/dt/qshield?label=downloads)](https://www.npmjs.com/package/qshield)
[![npm monthly downloads](https://img.shields.io/npm/dm/qshield?label=monthly)](https://www.npmjs.com/package/qshield)
[![GitHub stars](https://img.shields.io/github/stars/SeOne-Labs/qshield?style=flat)](https://github.com/SeOne-Labs/qshield/stargazers)
[![GitHub release](https://img.shields.io/github/v/release/SeOne-Labs/qshield)](https://github.com/SeOne-Labs/qshield/releases)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/SeOne-Labs/qshield/releases)

[English](README.md) &middot; **Indonesia** &middot; [中文](README.zh-CN.md) &middot; [AI Agent (`llms.txt`)](llms.txt) &middot; [Skill (`SKILL.md`)](skills/qshield/SKILL.md) &middot; [Contoh laporan](REPORT.md) &middot; [Peta jalan](ROADMAP.md) &middot; [Keamanan](SECURITY.md)

QShield membantu tim web memeriksa di mana bukti pertukaran kunci hibrida pasca-kuantum sudah tersedia dan di mana pengukuran masih diperlukan.

**Stabil (`v1.0.0`)** &middot; Hanya mode pantau (*monitor-only*) &middot; Apache-2.0

## Instalasi

Memerlukan **Node.js 24.18.0+** atau **26.14.0+**.

```sh
npm install qshield
```

Atau jalankan langsung dengan `npx`:

```sh
npx qshield doctor
```

## Panduan cepat

Periksa kemampuan runtime, audit penggunaan kriptografi di JavaScript/TypeScript, dan evaluasi snapshot sintetis secara offline:

```sh
# Periksa dukungan WebCrypto runtime untuk ML-KEM-768
npx qshield doctor

# Audit statis AST panggilan kriptografi (tidak mengeksekusi kode proyek)
npx qshield audit --format json

# Validasi konfigurasi dan tampilkan laporan snapshot
npx qshield validate --input examples/qshield.config.json
npx qshield report --input examples/report.json

# Simulasi kebijakan dan uji skenario secara offline
npx qshield simulate --config examples/qshield.config.json --input examples/request.json
npx qshield rehearse --config examples/qshield.config.json
```

Semua perintah mendukung `--format text` atau `--format json`.

## Integrasi framework (Pratinjau & Terapkan)

QShield mendukung integrasi minimal yang dapat dibatalkan untuk proyek **Next.js 15 / 16** (`app/` dan `src/app/`), **Express 4 / 5** (ESM dan CommonJS), **Fastify 4 / 5** (ESM), **Hono 4** (ESM), serta **Cloudflare Worker** (`wrangler.toml` / `wrangler.jsonc` / `wrangler.json`) tertentu. Selalu pratinjau sebelum menerapkan:

```sh
# Pratinjau tanpa mengubah berkas
npx qshield init --target apps/web --dry-run

# Terapkan integrasi
npx qshield init --target apps/web --apply

# Hapus berkas integrasi sebelum mencopot paket
npx qshield eject --target apps/web --dry-run
npx qshield eject --target apps/web --apply
```

## Cara membaca hasil

| Koneksi | Hibrida | Klasik | Tidak diketahui |
|---|---:|---:|---:|
| Browser ke CDN | 970 | 20 | 10 |
| CDN ke server asal | 0 | 0 | 1.000 |

Pada [contoh laporan](examples/report.json), 970 dari 1.000 observasi antara browser dan CDN menggunakan pertukaran kunci hibrida. Sebanyak 20 menggunakan metode klasik dan 10 belum diketahui.

Semua observasi antara CDN dan server asal masih berstatus **unknown**. Artinya, bukti yang tersedia belum cukup untuk menilai koneksi tersebut. Periksa sumber data pada titik terminasi TLS di server asal sebelum memperketat kebijakan.

[Pelajari rincian angka](REPORT.md) atau [lihat contoh JSON](examples/report.json).

## Batasan & Cakupan

- Memeriksa dukungan runtime ML-KEM-768 (`doctor`) dan menginventarisasi panggilan kriptografi di JavaScript/TypeScript (`audit`).
- Mendukung pemantauan pada tata letak Next.js 15/16, Express 4/5, Fastify 4/5, Hono 4, dan Cloudflare Worker tertentu (`init` / `eject`).
- Mensimulasikan keputusan kebijakan secara offline (`simulate` / `rehearse`). Aksi efektif tetap `observe`.

QShield tidak mengubah pengaturan TLS atau memblokir trafik. Dukungan algoritma pada runtime saja belum membuktikan algoritma yang digunakan koneksi.

## Masukan

Gunakan [Issues](https://github.com/SeOne-Labs/qshield/issues/new/choose) untuk masukan umum dengan data sintetis. Untuk temuan sensitif, ikuti [kebijakan keamanan](SECURITY.md).

Nama dan aset visual QShield mengidentifikasi proyek ini. Harap hindari penggunaan yang menyiratkan afiliasi atau dukungan resmi.
