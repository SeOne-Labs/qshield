# QShield

[English](README.md) &middot; [Contoh laporan](REPORT.md) &middot; [Peta jalan](ROADMAP.md)

QShield membantu tim web memeriksa penggunaan pertukaran kunci hibrida pada setiap koneksi TLS. Produk masih dalam beta privat. Repositori ini berisi dokumentasi dan data sintetis. Belum ada paket untuk instalasi publik.

## Cara membaca hasil

Pada [contoh laporan](examples/report.json), 970 dari 1.000 observasi antara browser dan CDN menggunakan pertukaran kunci hibrida. Sebanyak 20 menggunakan metode klasik dan 10 belum diketahui.

Semua observasi antara CDN dan server asal masih berstatus **unknown**. Artinya, bukti yang tersedia belum cukup untuk menilai koneksi tersebut. Periksa sumber data pada titik terminasi TLS di server asal sebelum memperketat kebijakan.

Simulasi tidak memblokir trafik. Dukungan algoritma pada runtime saja belum membuktikan algoritma yang digunakan koneksi.

Gunakan [Issues](https://github.com/QuantShield/qshield/issues/new/choose) untuk masukan umum dengan data sintetis. Untuk temuan sensitif, ikuti [kebijakan keamanan](SECURITY.md).
