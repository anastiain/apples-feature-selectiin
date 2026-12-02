# apples-feature-selectiin
Studi perbandingan Filter, Wrapper, dan Embedded untuk klasifikasi apel merah dan hijau, dari ekstraksi fitur warna dan tekstur hingga analisis prediksi pohon keputusan di Google Colab.

# Seleksi Fitur untuk Klasifikasi Citra Apel

**Apakah lebih banyak fitur selalu menghasilkan prediksi yang lebih baik?** Proyek ini mengujinya pada klasifikasi citra apel merah dan hijau. Setiap foto direpresentasikan dengan lima fitur: rata-rata intensitas kanal merah, hijau, dan biru, selisih rata-rata kanal merah dan biru, serta variasi intensitas lokal.

Notebook ini membandingkan tiga cara memilih fitur dengan model pohon keputusan yang sama:

- **Filter:** memberi peringkat fitur berdasarkan skor F-ANOVA pada data latih.
- **Wrapper:** menguji 31 kombinasi fitur dan memilihnya berdasarkan akurasi validasi.
- **Embedded:** mengidentifikasi fitur yang digunakan pohon keputusan pada percabangan.

Pada percobaan ini, ketiga pendekatan mencapai **83,05% akurasi uji (49 dari 59 citra)**. Filter mencapai hasil tersebut dengan **dua fitur**, sedangkan Wrapper dan Embedded menggunakan **tiga fitur**. Meski akurasinya sama, ketiganya tidak selalu salah pada foto yang sama. Notebook menyertakan pemeriksaan prediksi per foto agar perbedaan ini bisa dianalisis.

Notebook dapat dijalankan di **Google Colab** dan diadaptasi untuk mencoba dataset atau fitur lain. Dataset yang digunakan adalah [*Red and Green Apples Single Classification*, versi 2](https://universe.roboflow.com/apples-1lrlt/red-and-green-apples-single-classification/dataset/2) dari Roboflow Universe.
