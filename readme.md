# 🏭 ZInven | S-AWE (Smart Status & Automated Workflow Engine)

[![Status](https://img.shields.io/badge/Status-Prototype-orange.svg)]()
[![Azure](https://img.shields.io/badge/Powered%20By-Microsoft%20Azure-blue)]()

**ZInven S-AWE** adalah platform manajemen alur kerja inventaris berbasis *event-driven* yang dirancang khusus untuk industri manufaktur. Sistem ini berfungsi sebagai "polisi lalu lintas" data di lantai produksi untuk menghilangkan inefisiensi operasional.

---

## 📌 Ringkasan Eksekutif

### Problem Statement
Proses manufaktur sering kali terhambat oleh **"blind spots"** operasional. Pencatatan manual terhadap status barang (*on hold, unreleased, reject*) menyebabkan:
*   ❌ **Ketidakakuratan data** 
*   ⏳ **Keterlambatan rilis produk** karena birokrasi fisik.
*   ⚠️ **Risiko kontaminasi** barang cacat ke jalur distribusi.

### Solusi: The Painkiller 💊
S-AWE bukan sekadar "vitamin" untuk mempercantik laporan, melainkan **"painkiller"** untuk mengobati inefisiensi kronis. Dengan mengotomatiskan transisi status, perusahaan menghilangkan hambatan komunikasi antar departemen (QC, Produksi, Gudang).

---

## 🚀 Fitur Utama

### 1. ⚡ Inventory Automation (The Logic Engine)
Menghilangkan intervensi manusia dalam perubahan status barang.
*   **Mekanisme:** Menggunakan **Azure Service Bus** sebagai *message broker*.
*   **Logika:** **Azure Functions** menangkap pesan dari sensor dan memperbarui database secara otomatis (misal: *Unreleased* ➡️ *Reject*).
*   **Manfaat:** Menghilangkan jeda waktu antara kejadian di lapangan dengan pencatatan sistem.

### 2. 📡 Real-time Tracking System (The Visibility Layer)
Memastikan posisi dan status barang terpantau setiap detik.
*   **Mekanisme:** Integrasi **Azure IoT Hub** untuk perangkat pemindai (QR/RFID).
*   **Visualisasi:** Data dialirkan melalui **Azure Stream Analytics** ke dashboard interaktif berbasis web menggunakan *WebSockets*.
*   **Manfaat:** Visibilitas total terhadap barang yang sedang *On Hold* atau di zona karantina.

### 3. 🧠 AI-based Inventory Management (The Intelligence Layer)
Beralih dari manajemen reaktif ke proaktif.
*   **Mekanisme:** Memanfaatkan **Azure Machine Learning** untuk analisis data historis.
*   **Fitur AI:**
    *   **Anomaly Detection:** Deteksi tren *Reject* yang tidak wajar pada shift tertentu.
    *   **Predictive Bottleneck:** Memprediksi penumpukan barang dalam 24 jam ke depan.

---

## 🛠️ Arsitektur Teknologi

| Komponen | Teknologi |
| :--- | :--- |
| **Cloud Infrastructure** | Microsoft Azure |
| **Message Broker** | Azure Service Bus |
| **Serverless Logic** | Azure Functions |
| **IoT Management** | Azure IoT Hub |
| **Analytics & AI** | Azure Stream Analytics, Azure Machine Learning |
| **Authentication** | Azure Active Directory |
| **Frontend** | HTML5, CSS3 (Segoe UI), JavaScript |

---

## 📖 Cara Penggunaan

1.  **Akses & Login:** Masuk ke portal ZInven menggunakan akun organisasi (Azure AD).
2.  **Scan & Track:** Operator memindai QR Code pada unit barang di lantai produksi.
3.  **Update Status:** Saat pemeriksaan selesai, pemeriksa menekan tombol status (misal: *"Fail QC"*).
4.  **Automated Workflow:**
    *   Sistem mengubah status di database secara otomatis.
    *   Sinyal dikirim ke bagian logistik untuk isolasi barang.
    *   Notifikasi muncul di dasbor Manajer Produksi secara *real-time*.
5.  **Reporting:** Pantau laporan efisiensi dan identifikasi hambatan (*bottleneck*) melalui tab Analytics.

---

## 📈 Informasi Pendukung

*   **Keamanan:** Data dienkripsi standar industri dan dikelola dalam **Virtual Network (VNet)** pribadi di Azure.
*   **Skalabilitas:** Arsitektur *Serverless* memastikan sistem tetap responsif meskipun beban pemindaian meningkat tajam.

---

Developed with ❤️ for Smart Manufacturing.
