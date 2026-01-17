# Güngören Canlı Harita

Güngören Belediyesi için geliştirilmiş harita tabanlı akıllı şehir yönetim sistemi.

## 📱 Özellikler

### Vatandaş Tarafı
- 🗺️ **İnteraktif Harita**: Güngören bölgesi harita görünümü
- 📍 **İhbar Oluşturma**: Harita üzerinden konum seçerek ihbar oluşturma
- 📷 **Fotoğraf Ekleme**: İhbarlara fotoğraf ekleme (mock)
- 📊 **Durum Takibi**: İhbar durumlarını renkli marker'larla görüntüleme
  - 🔴 Beklemede
  - 🟠 İnceleniyor
  - 🟢 Çözüldü

### Belediye (Admin) Tarafı
- 📋 **İhbar Yönetimi**: Tüm ihbarları listele ve yönet
- 🔄 **Durum Güncelleme**: İhbar durumlarını güncelleme
- 🗺️ **Yoğunluk Haritası**: Mahalle bazlı ihbar yoğunluğu görselleştirme
- 📊 **İstatistikler**: Anlık durum sayıları

## 🎨 Kategoriler

- 🚗 Yol ve Kaldırım Sorunu
- 🗑️ Çöp ve Temizlik
- 💡 Aydınlatma
- 💧 Su ve Kanalizasyon

## 🏗️ Mimari

Proje temiz mimari prensiplerine göre yapılandırılmıştır:

```
lib/
├── core/               # Temel bileşenler
│   ├── theme/         # Tema ve renkler
│   ├── constants/     # Sabitler (harita koordinatları vb.)
│   └── widgets/       # Ortak widget'lar
├── models/            # Veri modelleri
├── providers/         # State management (Provider)
├── data/              # Mock veri
├── features/          # Özellikler (ekranlar)
│   ├── splash/        # Açılış ekranı
│   ├── citizen/       # Vatandaş özellikleri
│   └── municipality/  # Belediye özellikleri
└── auth/              # Rol yönetimi
```

## 🛠️ Teknolojiler

- **Flutter** - UI Framework
- **Provider** - State Management
- **flutter_map** - Harita görselleştirme
- **OpenStreetMap** - Harita verisi
- **Material Design 3** - Tasarım sistemi

## 🚀 Kurulum

1. Flutter SDK'nın yüklü olduğundan emin olun:
```bash
flutter --version
```

2. Bağımlılıkları yükleyin:
```bash
flutter pub get
```

3. Uygulamayı çalıştırın:
```bash
flutter run
```

## 📦 Bağımlılıklar

```yaml
dependencies:
  flutter_map: ^7.0.2
  latlong2: ^0.9.1
  provider: ^6.1.2
```

## 🎯 Önemli Notlar

- ⚠️ **Demo Uygulama**: Bu uygulama demo amaçlıdır
- 🔒 **Backend Yok**: Tüm veriler mock/sahte veridir
- 📸 **Mock Özellikler**: Kamera, GPS gibi özellikler simüle edilmiştir
- 🗺️ **Güngören Sınırlı**: Harita yalnızca Güngören bölgesiyle sınırlıdır

## 📍 Harita Sınırları

Uygulama, Güngören ilçe sınırları içinde çalışacak şekilde ayarlanmıştır:
- Merkez: 41.0205°N, 28.8746°E
- Zoom: 13-18 arası

## 🏢 Geliştirilen Sistem

Bu sistem, belediye hizmetlerinin dijitalleştirilmesi ve vatandaş-belediye etkileşiminin güçlendirilmesi amacıyla geliştirilmiştir.

### Gelecek Özellikler
- 🔐 Gerçek authentication sistemi
- 🌐 Backend API entegrasyonu
- 📲 Push notification
- 📊 Detaylı analitik ve raporlama
- 🔔 Gerçek zamanlı bildirimler

## 📄 Lisans

Bu proje Güngören Belediyesi için geliştirilmiştir.

## 👨‍💻 Geliştirici

Geliştirilme Tarihi: Ocak 2026
