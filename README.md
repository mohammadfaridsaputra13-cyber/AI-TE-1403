# AI-TE-1403
Tugas mata kuliah Kecerdasan Buatan

**Role**
- Manager : Mohammad Farid Saputra (101022300313)
- Dev1 : Muhammad Mufti Taqwa (101022330239)
- Dev2 : Adryan Syarif (101022330307)

**Smart Parking Berbasis Edge AI**

Mata kuliah: Artificial Intelligence dan Edge AI — S1 Teknik Elektro
Anggota kelompok: 
- Mohammad Farid Saputra (101022300313)
- Muhammad Mufti Taqwa (101022330239)
- Adryan Syarif (101022330307)
  
**Deskripsi proyek**

Smart Parking merupakan sistem parkir cerdas yang memanfaatkan Machine Learning dan Embedded System untuk memprediksi kepadatan area parkir serta mendeteksi ketersediaan slot parkir. Proyek ini membandingkan k-Nearest Neighbor (k-NN), Decision Tree (DT), dan Random Forest (RF) berdasarkan performa klasifikasi dan efisiensi komputasi dalam penerapan Edge AI.
Pengujian dimulai dari komparasi algoritma dan kajian Edge AI menggunakan Google Colab, kemudian dilanjutkan dengan implementasi Decision Tree pada prototipe ESP32. Model perangkat dilatih menggunakan data sensor lokal karena fitur dan targetnya berbeda dari dataset prediksi kepadatan area parkir.

**Tujuan**
1. Membandingkan performa klasifikasi tiga algoritma pada dataset publik.
2. Menganalisis latensi inferensi, ukuran model, dan kelayakan Edge AI.
3. Mengetahui pengaruh jumlah fitur dan data latih terhadap performa dan efisiensi model.
4. Mengimplementasikan serta menguji deteksi okupansi slot parkir pada ESP32.

**Dataset**
- Parking Birmingham — UCI Machine Learning Repository
- DOI: 10.24432/C51K5Z
- Jumlah data sumber: 35.717 baris mentah.
- Jumlah data penelitian: maksimal 6.000 pasangan valid, dipilih secara proporsional per hari dan area setelah cleaning dan pembentukan target (seed 42).
- Fitur: capacity, occupancy_ratio, hour, weekday.
- Target: kelas 0 (normal) atau 1 (hampir penuh), berdasarkan ambang okupansi 85% pada pembacaan berikutnya dalam 15–45 menit pada hari yang sama.
- Dataset prototipe berasal dari pengukuran sensor ultrasonik dan inframerah, dengan label kondisi kosong atau terisi yang ditentukan secara manual.
  
**Pemilihan algoritma dan jurnal pendukung**
1. k-Nearest Neighbor (k-NN)
Alasan algoritma dipilih: k-NN mewakili metode berbasis jarak. Implementasinya sederhana tetapi harus menyimpan data latih dan menghitung jarak saat prediksi, sehingga menarik untuk membandingkan akurasi, latensi, dan ukuran model dalam konteks Edge AI.

Jurnal 1: Multisource Data Integration and Comparative Analysis of Machine Learning Models for On-Street Parking Prediction — Sustainability (2022). https://www.mdpi.com/2071-1050/14/12/7317

Penelitian ini menggabungkan data okupansi parkir, lalu lintas, cuaca, dan pejalan kaki untuk memprediksi ketersediaan parkir di tepi jalan. KNN dibandingkan dengan beberapa model lain, termasuk Decision Tree, Random Forest, dan Gradient Boosting. Hasil pengujian menunjukkan bahwa penggabungan beberapa sumber data dapat meningkatkan performa prediksi; Gradient Boosting memberikan hasil terbaik pada pengujian data gabungan yang dilaporkan.

Jurnal 2: A Review of Research on Urban Parking Prediction — Journal of Traffic and Transportation Engineering (English Edition) (2024). https://www.sciencedirect.com/science/article/pii/S2095756424000710?via%3Dihub

Artikel tinjauan ini membahas perkembangan penelitian prediksi parkir perkotaan, termasuk penggabungan sumber data, pemilihan fitur, Machine Learning, Deep Learning, dan metode ensemble. Artikel tersebut juga merangkum penelitian yang menunjukkan bahwa KNN dapat mengungguli Multilayer Perceptron pada kondisi pengujian tertentu. Kajian ini menunjukkan bahwa kompleksitas model yang lebih tinggi tidak selalu menghasilkan prediksi yang lebih baik.

2. Decision Tree (DT)
Alasan algoritma dipilih: DT mewakili model berbasis aturan, mudah diinterpretasikan dan dikonversi menjadi C++. Karena itu DT dipilih sebagai kandidat implementasi prototipe ESP32. Kelayakan aktual harus diuji pada perangkat.

Jurnal 3: A Comparative Analysis of Machine/Deep Learning Models for Parking Space Availability Prediction — Sensors (2020). https://www.mdpi.com/1424-8220/20/1/322

Penelitian ini membandingkan KNN, Decision Tree, Random Forest, Multilayer Perceptron, dan Voting Classifier untuk memprediksi ketersediaan tempat parkir. Hasil eksperimen menunjukkan bahwa Decision Tree, Random Forest, dan KNN dapat menghasilkan akurasi lebih tinggi daripada Multilayer Perceptron pada dataset yang diuji. Temuan tersebut memperlihatkan potensi metode Machine Learning yang relatif sederhana dalam sistem prediksi parkir.

Jurnal 4: Performance Evaluation of Machine Learning and Neural Network-Based Algorithms for Predicting Segment Availability in AIoT-Based Smart Parking — Network (2022). https://www.mdpi.com/2673-8732/2/2/15

Penelitian ini mengevaluasi algoritma Machine Learning, jaringan saraf, dan ensemble untuk memprediksi ketersediaan segmen parkir berdasarkan data San Francisco. Evaluasi mencakup skor validasi, kebutuhan komputasi, serta waktu pelatihan dan pengujian. Decision Tree memberikan waktu eksekusi lebih singkat dengan selisih akurasi kurang dari satu poin persentase dibanding ensemble terbaik, sehingga digunakan dalam simulasi sistem rekomendasi parkir.

3. Random Forest (RF)
Alasan algoritma dipilih: RF mewakili pendekatan ensemble yang dapat meningkatkan stabilitas dan performa prediksi. Dibandingkan DT tunggal, RF perlu menyimpan banyak pohon, sehingga komparasi dapat menguji apakah peningkatan performa sebanding dengan biaya komputasi.

Jurnal 5: Machine Learning-Based Prediction of Parking Space Availability in IoT-Enabled Smart Parking Management Systems — Journal of Advanced Transportation (2024). https://onlinelibrary.wiley.com/doi/10.1155/2024/8474973

Penelitian ini membandingkan sejumlah model Machine Learning untuk memprediksi ketersediaan parkir dalam sistem berbasis IoT menggunakan data Birmingham. Random Forest diusulkan sebagai model prediksi berdasarkan hasil perbandingan yang dilaporkan. Penelitian membahas potensi peningkatan ketepatan informasi parkir dan efisiensi pengelolaan fasilitas melalui prediksi berbasis data.

Jurnal 6: Value of Incorporating Geospatial Information into the Prediction of On-Street Parking Occupancy – A Case Study — Geo-spatial Information Science (publikasi online 2021). https://www.tandfonline.com/doi/full/10.1080/10095020.2021.1937337

Penelitian ini menggunakan data parkir di San Francisco untuk menilai pengaruh informasi geospasial, seperti jaringan jalan, penggunaan lahan, dan titik lokasi aktivitas (POI), terhadap prediksi okupansi parkir. Random Forest dibandingkan dengan jaringan saraf feedforward. Hasil penelitian menunjukkan bahwa penambahan informasi geospasial dapat meningkatkan performa prediksi, dengan manfaat yang lebih besar pada Random Forest dalam eksperimen tersebut.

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
3. Ubah JALANKAN_HARDWARE menjadi True, unggah CSV sensor, lalu simpan model.h ke folder SmartParkingDemo/.
4. Upload SmartParkingDemo/SmartParkingDemo.ino ke ESP32 dan uji slot kosong/terisi. Isi hardware_test.csv dan aktifkan EVALUASI_HARDWARE untuk menghitung hasil aktual.
Hasil eksperimen aktual ditambahkan setelah program dijalankan.
