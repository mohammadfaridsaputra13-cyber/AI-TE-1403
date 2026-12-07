# AI-TE-1403
Tugas mata kuliah Kecerdasan Buatan

**Role**
- Manager : Mohammad Farid Saputra (101022300313)
- Dev1 : Muhammad Mufti Taqwa (101022330239)

Smart Parking Berbasis Edge AI
Mata kuliah: Artificial Intelligence dan Edge AI — S1 Teknik Elektro
Anggota kelompok: 
- Mohammad Farid Saputra (101022300313)
- Muhammad Mufti Taqwa (101022330239)
  
Deskripsi proyek
Proyek bertema Smart City ini membandingkan k-Nearest Neighbor (k-NN), Decision Tree (DT), dan Random Forest (RF) berdasarkan performa klasifikasi serta efisiensi komputasi untuk kajian Edge AI.

Penelitian mengikuti satu rangkaian: komparasi algoritma dan kajian Edge AI terlebih dahulu, kemudian implementasi dan pengujian ESP32. Dataset publik Parking Birmingham digunakan untuk memprediksi kepadatan area parkir pada pembacaan berikutnya (15–45 menit, hari yang sama; ambang 85%). Untuk demonstrasi fisik, Decision Tree dilatih ulang menggunakan data sensor lokal untuk mendeteksi slot kosong/terisi. Fitur dan target berbeda, sehingga model Birmingham tidak langsung dipasang ke ESP32.

Dataset
- Parking Birmingham — UCI Machine Learning Repository
- DOI: 10.24432/C51K5Z
- Data mentah sumber: 35.717 baris. Data penelitian: maksimal 6.000 pasangan valid setelah cleaning dan pembentukan target, sampling proporsional per hari dan area (seed 42) tanpa menggunakan label. File subset parking_birmingham_<jumlah aktual>.csv (misalnya parking_birmingham_6000.csv) dibuat saat notebook dijalankan. Fitur hasil pengolahan: kapasitas, rasio okupansi saat ini, jam, dan hari dalam minggu. Ambang 85% merupakan keputusan desain.
- Dataset hardware: pengukuran mandiri dengan fitur jarak ultrasonik dan status IR, serta label kondisi slot yang ditentukan secara manual.
Pemilihan algoritma dan jurnal pendukung
1. k-Nearest Neighbor (k-NN)
Jurnal 1: Multisource Data Integration and Comparative Analysis of Machine Learning Models for On-Street Parking Prediction — Sustainability (2022).

Alasan jurnal dipilih: Penelitian membahas prediksi parkir berdasarkan penggabungan data okupansi, lalu lintas, cuaca, dan pejalan kaki serta membandingkan model Machine Learning termasuk k-NN. Relevan untuk membandingkan algoritma pada data parkir historis.

Jurnal 2: A Review of Research on Urban Parking Prediction — Journal of Traffic and Transportation Engineering (English Edition) (2024).

Alasan jurnal dipilih: Artikel tinjauan merangkum metode prediksi parkir dan melaporkan bahwa k-NN dalam sejumlah penelitian dapat bersaing dengan metode yang lebih kompleks seperti multilayer perceptron. Memberikan dasar literatur yang lebih luas untuk memakai model sederhana.

Alasan algoritma dipilih: k-NN mewakili metode berbasis jarak. Implementasinya sederhana tetapi harus menyimpan data latih dan menghitung jarak saat prediksi, sehingga menarik untuk membandingkan akurasi, latensi, dan ukuran model dalam konteks Edge AI.
2. Decision Tree (DT)
Jurnal 3: A Comparative Analysis of Machine/Deep Learning Models for Parking Space Availability Prediction — Sensors (2020).

Alasan jurnal dipilih: Penelitian membandingkan metode prediksi ketersediaan parkir dan menemukan algoritma sederhana, termasuk DT, RF, dan k-NN, dapat mengungguli multilayer perceptron dalam eksperimennya. Relevan untuk pemilihan model ringan.

Jurnal 4: Performance Evaluation of Machine Learning and Neural Network-Based Algorithms for Predicting Segment Availability in AIoT-Based Smart Parking — Network (2022).

Alasan jurnal dipilih: Penelitian menunjukkan DT memiliki waktu eksekusi lebih cepat dibandingkan algoritma ensemble, sementara akurasinya kurang dari satu poin persentase di bawah ensemble terbaik pada eksperimen tersebut. Mendukung analisis trade-off akurasi dan waktu eksekusi.

Alasan algoritma dipilih: DT mewakili model berbasis aturan, mudah diinterpretasikan dan dikonversi menjadi C++. Karena itu DT dipilih sebagai kandidat implementasi prototipe ESP32. Kelayakan aktual harus diuji pada perangkat.
3. Random Forest (RF)
Jurnal 5: Machine Learning-Based Prediction of Parking Space Availability in IoT-Enabled Smart Parking Management Systems — Journal of Advanced Transportation (2024).

Alasan jurnal dipilih: Penelitian menggunakan data parkir Birmingham dan menunjukkan RF unggul pada eksperimen prediksi okupansi yang dilaporkan. Relevan langsung dengan dataset dan topik proyek, meskipun horizon serta prosedur evaluasinya berbeda.

Jurnal 6: Value of Incorporating Geospatial Information into the Prediction of On-Street Parking Occupancy – A Case Study — Geo-spatial Information Science (publikasi online 2021).

Alasan jurnal dipilih: Penelitian menerapkan RF untuk menguji kontribusi informasi geospasial pada prediksi okupansi parkir. Mendukung penggunaan model berbasis ensemble untuk mempelajari hubungan antara beberapa fitur.

Alasan algoritma dipilih: RF mewakili pendekatan ensemble yang dapat meningkatkan stabilitas dan performa prediksi. Dibandingkan DT tunggal, RF perlu menyimpan banyak pohon, sehingga komparasi dapat menguji apakah peningkatan performa sebanding dengan biaya komputasi.

Keenam artikel mendukung relevansi metode pada domain parkir, bukan bukti kinerja alat ESP32 yang dirancang. Peringkat model ditentukan berdasarkan eksperimen sendiri.
Metode evaluasi
Pembagian data 80:20 berdasarkan hari, tuning 5-fold dan evaluasi 10-fold walk-forward, accuracy, macro precision, macro recall, macro F1, ROC-AUC, confusion matrix, latensi inferensi (median tiga pengukuran rata-rata per prediksi), ukuran model pickle, waktu training, dan pengurangan fitur. Skor Edge AI utama: 60% macro F1 asli (tanpa min-max), 20% kecepatan dan 20% ukuran model (inverse log min-max). Formulasi sensitivitas memakai min-max F1 dengan koefisien sama; laporkan kedua peringkat, termasuk jika berbeda. Bobot bukan jaminan proporsi variasi peringkat. Ranking klasifikasi menggunakan macro F1 test secara deskriptif. Tuning tetap memakai akurasi CV untuk mengikuti notebook dosen; ini berbeda dari tujuan ranking macro F1 dan perlu disebutkan pada laporan. Baseline persistensi dilaporkan pada data test yang sama; interval bootstrap berpasangan 95% berdasarkan hari uji dilaporkan secara eksploratif (bukan bukti kesetaraan atau uji formal dengan koreksi majemuk). Audit cleaning dan sampling dicatat terpisah; KEBIJAKAN_OVER_CAPACITY default drop, alternatif clip untuk analisis sensitivitas yang direncanakan. Rekomendasi jumlah fitur menggunakan CV data latih dengan importance per fold; hasil test hanya deskriptif. Untuk sensor, target 30 sesi per kelas, holdout lintas sesi dan CV5 hanya pada sesi latih; metrik sesi dan pembacaan dilaporkan. Skor bersifat relatif; hasil Colab tidak menggantikan pengukuran perangkat.
Batasan interpretasi dan tambahan audit
- Ranking, latensi dan ukuran model berlaku pada maksimal 6.000 pasangan, jumlah data latih aktual, konfigurasi model dan runtime. Tidak otomatis mewakili dataset penuh. Uji skala k-NN memakai subset latih bersarang, k tetap dan test tetap; hasilnya deskriptif, tidak dipakai memilih model.
- Audit sampling (audit_sampling.csv), interval F1 (bootstrap_f1.csv, bootstrap_delta_f1.csv bila replikasi mencukupi), dan skala k-NN (skala_knn.csv) disimpan saat runtime. Jumlah hari dan support kelas minoritas dilaporkan. Bootstrap menganggap hari sebagai blok dan tidak mencakup variasi training atau korelasi lintas hari.
- Ekspor C++ mempertahankan urutan argumen jarak dan IR pada sketch. Keluaran gagal sensor tercatat sebagai prediksi -1 dengan latensi kosong. Latensi 0 µs dapat berasal dari resolusi timer. Pengujian fisik tetap diperlukan.
Cara menjalankan
1. Runtime → Run all.
2. Rakit ESP32 sesuai rancangan dan jalankan CollectParking/CollectParking.ino untuk mengambil CSV sensor.
3. Pada notebook yang sama, lanjutkan Bagian 11. Ubah JALANKAN_HARDWARE menjadi True, unggah CSV sensor, lalu simpan model.h ke folder SmartParkingDemo/.
4. Upload SmartParkingDemo/SmartParkingDemo.ino ke ESP32 dan uji slot kosong/terisi. Isi hardware_test.csv dan aktifkan EVALUASI_HARDWARE untuk menghitung hasil aktual.
Hasil eksperimen aktual ditambahkan setelah program dijalankan. Kode dan laporan yang dibantu AI perlu diperiksa, diuji, dan dicantumkan penggunaannya sesuai kebijakan mata kuliah.
