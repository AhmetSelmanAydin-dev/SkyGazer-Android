# 🔭 SkyGazer — Sensör Destekli Sanal Gökyüzü ve Astronomi E-Ticaret Uygulaması

Kocaeli Üniversitesi Teknoloji Fakültesi Bilişim Sistemleri Mühendisliği Bölümü **TBL223 Mobil Uygulama Geliştirme** dersi kapsamında geliştirilen Android (Kotlin) projesidir.

## 🚀 Öne Çıkan Özellikler
* **Rol Tabanlı Erişim (RBAC):** Admin ve Standart Kullanıcı (User) rolleri, pasif hesap engelleme.
* **E-Ticaret & Stok Yönetimi:** 2 sütunlu mağaza arayüzü, ürün CRUD, Base64 görsel yükleme, stok kontrollü satışa açma/kapama, sepet ve sipariş takibi.
* **AR Canlı Gökyüzü (Sensör Füzyonu):** `TYPE_ROTATION_VECTOR` sensörü ile 360° gökyüzü takibi ve 3 kademeli optik simülasyon (10x50 Dürbün, 70mm Başlangıç Teleskobu, 200mm Profesyonel Teleskop).
* **Çift Web API Entegrasyonu:** Ana sayfada **ISS Canlı Konum API** ve AR ekranında **Open-Meteo Hava Durumu API**.
* **Veritabanı Yedekleme:** Cloud Firestore koleksiyonlarının (`users`, `products`, `orders`) tek tıkla JSON formatında dışa aktarılması.

## 🛠️ Kullanılan Teknolojiler
* **Dil & IDE:** Kotlin, Android Studio
* **Backend & Veritabanı:** Firebase Authentication, Cloud Firestore (NoSQL)
* **Sensör & Grafik:** Android SensorManager, Custom Canvas API

## 📂 Depo İçeriği
* `SkyGazer_Kod.zip` — Projenin tüm kaynak kodları
* `astroshop_backup.json` — Cloud Firestore veritabanı yedeği
* `251307095.pdf` — Proje raporu (ERD ve Akış Diyagramı dahil)
