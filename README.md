# Tempat sampah otomatis berbasis Arduino Uno

Proyek tugas akhir ini menggunakan dua sensor ultrasonik dengan fungsi berbeda. Sensor di depan mendeteksi tangan agar pengguna bisa membuang sampah tanpa menyentuh tutup. Sensor di dalam mengukur sisa ruang untuk menentukan kapan tempat sampah perlu dikosongkan.

## Cara kerja

1. Sensor depan mengukur jarak benda di depannya.
2. Ketika jarak lebih kecil dari batas yang ditentukan dalam program, Arduino menggerakkan motor servo untuk membuka tutup.
3. Setelah jeda singkat, servo menutupnya kembali.
4. Sensor kedua mengukur jarak ke permukaan sampah. Semakin tinggi tumpukan, semakin kecil jarak yang terbaca.
5. Saat pembacaan mencapai batas penuh, Arduino mengaktifkan buzzer sebagai tanda peringatan.

## Komponen dan perangkat lunak

Rangkaian fisik menggunakan Arduino Uno, dua sensor HC-SR04, motor servo, buzzer, kabel penghubung, dan catu daya eksternal. Program dibuat dengan Arduino IDE dan pustaka Servo. Kode, rancangan, dan dokumentasi disimpan di GitHub agar perubahan selama pengerjaan dapat ditelusuri.
