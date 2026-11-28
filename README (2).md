# 📡 TelcoGuard: Prediksi Churn Pelanggan Telekomunikasi dengan Machine Learning & Agen AI Retensi

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1BkRPWxhnpuGDM1sORi80YMCa3qcSvI0-?usp=sharing)

Proyek tutorial untuk memprediksi pelanggan operator telekomunikasi yang berisiko berhenti berlangganan (*churn*), lalu mengubah hasil prediksi menjadi rekomendasi retensi dengan **Gemini** dan **Google Agent Development Kit (ADK)**.

Dibuat oleh **Zacky Akhmad Bahiq Haqqi**, mahasiswa Teknik Telekomunikasi ITS.

## 🎯 Latar belakang
Di industri telekomunikasi, mempertahankan pelanggan lama jauh lebih murah daripada mencari pelanggan baru. Proyek ini mencoba menjawab dua pertanyaan:
1. Faktor apa yang membuat pelanggan berhenti berlangganan?
2. Bagaimana membantu tim customer service bertindak sebelum pelanggan benar-benar pergi?

## 🔍 Isi proyek
| Tahap | Yang dilakukan | Tools |
|---|---|---|
| Analisis statistik | Statistik deskriptif, uji chi-square, uji Mann-Whitney U, uji normalitas | pandas, SciPy |
| Machine learning | Membandingkan Logistic Regression, Random Forest, dan Gradient Boosting dengan 5-fold cross-validation | scikit-learn |
| Deep learning | Neural network (MLP) dengan weighted loss untuk data tidak seimbang | PyTorch |
| Generative AI | Rekomendasi retensi personal dari hasil prediksi | Gemini API |
| AI agent | Agen yang memanggil model churn sebagai *tool* untuk menjawab pertanyaan staf CS | Google ADK |

## 📊 Hasil utama
- **Jenis kontrak** adalah faktor yang paling kuat berhubungan dengan churn (chi-square, p < 0,001; Cramér's V = 0,41). **Gender tidak berpengaruh.**
- Pelanggan **Fiber optic** punya churn rate tertinggi, sehingga perlu ditelusuri dari sisi harga dan kualitas layanan.
- Semua model mencapai **ROC-AUC sekitar 0,84**, dengan recall sekitar 0,78. Logistic Regression ternyata setara dengan model yang lebih kompleks.
- Agen ADK berhasil menganalisis pelanggan berisiko tinggi (contoh: risiko churn 97,1%) dan memberi rekomendasi tindakan yang konkret.

## 🚀 Cara menjalankan
1. Buka notebook lewat tombol **Open in Colab** di atas.
2. Bagian 1–8 bisa langsung dijalankan tanpa pengaturan tambahan.
3. Untuk bagian 9–10 (Gemini & ADK):
   - Buat API key gratis di [Google AI Studio](https://aistudio.google.com/apikey).
   - Di Colab, buka menu 🔑 **Secrets**, tambahkan secret bernama `GOOGLE_API_KEY`, lalu aktifkan *Notebook access*.
   - Pilih **Runtime → Run all**.

## 📁 Dataset
[Telco Customer Churn](https://github.com/IBM/telco-customer-churn-on-icp4d) dari IBM: dataset contoh publik berisi 7.043 pelanggan operator telekomunikasi.

## ⚠️ Keterbatasan
- Dataset adalah data contoh publik, bukan data operasional operator sungguhan.
- Ambang keputusan 0,5 belum dioptimalkan berdasarkan biaya bisnis.

## 🔭 Pengembangan selanjutnya
- Menambahkan data kualitas jaringan (kecepatan, latensi, gangguan) untuk melihat pengaruh kualitas layanan terhadap churn.
- Mengoptimalkan ambang keputusan berdasarkan analisis biaya.
- Men-deploy agen ADK sebagai layanan web di Google Cloud.
