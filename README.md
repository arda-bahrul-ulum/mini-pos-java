# Mini POS Restoran (Java)

Aplikasi konsol Java sederhana untuk restoran makanan: pemesanan pelanggan, perhitungan total biaya (pajak, biaya pelayanan, diskon, B1G1), cetak struk, dan manajemen menu oleh pemilik restoran.

**Mata Kuliah:** Pemrograman Berbasis Desktop — Tugas Praktik 2

## Struktur Project

```
mini-pos-with-looping/
├── pom.xml
├── README.md
└── src/main/java/com/minipos/
    ├── Main.java       # Entry point & logika aplikasi
    ├── Menu.java       # Model menu (nama, harga, kategori)
    └── OrderItem.java  # Model item pesanan
```

## Pemetaan Indikator Hasil Belajar

| Indikator | Implementasi |
|-----------|--------------|
| Tipe data, variabel, class, object, method | `Menu`, `OrderItem`, `Main`; field `String`, `int`, `double`; modifier `private`, `public`, `static`, `final` |
| Array & String | `Menu[] daftarMenu`, `OrderItem[] pesanan`; `equalsIgnoreCase`, `System.arraycopy` |
| Struktur keputusan | `switch-case` menu utama; `if-else`, `if-else if` diskon/B1G1; `nested if` validasi input |
| Struktur pengulangan | `do-while` menu utama & pengelola; `while` pemesanan & validasi; `for` / `for-each` tampil menu & hitung subtotal |

## Menu Awal (Minimal 4 per Kategori)

**Makanan:** Nasi Goreng, Ayam Bakar, Mie Goreng, Sate Ayam  
**Minuman:** Es Teh, Es Jeruk, Kopi Susu, Air Mineral

## Fitur

1. **Pemesanan** — Input nama menu hingga `selesai`; validasi menu tidak dikenal.
2. **Total biaya** — Subtotal + pajak 10% + biaya pelayanan Rp 20.000.
3. **Diskon 10%** — Jika subtotal > Rp 100.000.
4. **B1G1 minuman** — Jika subtotal > Rp 50.000, potong harga 1 unit minuman **termurah** dalam pesanan.
5. **Struk** — Rincian item, diskon, B1G1, pajak, total bayar.
6. **Pengelolaan menu** — Tambah, ubah harga, hapus (dengan konfirmasi `Ya`/`Tidak`).

## Asumsi B1G1

Penawaran *beli satu gratis satu* diterapkan sebagai **potongan harga satu unit minuman termurah** yang dipesan (bukan menambah item gratis ke keranjang). Jika tidak ada minuman dalam pesanan meskipun subtotal > Rp 50.000, bonus tidak diberikan.

## Cara Menjalankan

### Dengan Maven (disarankan)

```bash
mvn compile exec:java
```

### Manual (javac)

```bash
cd src/main/java
javac com/minipos/*.java
java com.minipos.Main
```

**Persyaratan:** Java 11 atau lebih baru, Maven 3.6+

## Skenario Uji untuk Video Demo

| Skenario | Contoh pesanan | Efek |
|----------|----------------|------|
| Subtotal ≤ Rp 50.000 | Mie Goreng x1 (20.000) | Tanpa diskon & B1G1 |
| 50.000 < subtotal ≤ 100.000 | Ayam Bakar x2 (70.000) + Es Teh x1 | B1G1 (-5.000 Es Teh) |
| Subtotal > 100.000 | Ayam Bakar x4 (140.000) | Diskon 10% + B1G1 |
| Input invalid | Nama menu salah | Minta input ulang |
| Konfirmasi ubah/hapus | Pilih `Tidak` | Tidak ada perubahan data |

## Outline Video Penjelasan (≤ 15 menit)

1. **(0–3 menit)** Struktur class `Menu`, `OrderItem`, `Main` — atribut, constructor, getter/setter.
2. **(3–6 menit)** Array `daftarMenu` & `OrderItem[]`, resize dengan `System.arraycopy`, method yang memproses array.
3. **(6–10 menit)** Struktur keputusan: navigasi `switch`, diskon `if-else if`, validasi `nested if`, demo 3 skenario subtotal.
4. **(10–14 menit)** Loop: `for-each` tampil menu, `while` pemesanan, `do-while` menu utama & tambah menu.
5. **(14–15 menit)** Ringkasan & penutup.

## Author

Tugas Praktik 2 — Pemrograman Berbasis Desktop
