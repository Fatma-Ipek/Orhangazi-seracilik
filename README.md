# 🍅 Orhangazi Seracılık — Domates Serası Sıcaklık Takip Sistemi

> **Not:** Bu proje üniversite dersi kapsamında hazırlanmış bir eğitim uygulamasıdır. Projede yer alan firma, kişi isimleri ve veriler tamamen hayalidir.

## 📋 Proje Hakkında
Domates serasında günlük sıcaklık ölçümlerinin kayıt altına alınması, güvenli sıcaklık aralığının (**15°C – 32°C**) dışına çıkıldığında uyarı verilmesi ve günlük istatistiklerin hesaplanması amacıyla **HTML5, CSS3 ve JavaScript** kullanılarak geliştirilmiştir.

## ✨ Özellikler
- **Rol Tabanlı Giriş ve Şifre Gücü Kontrolü:** Yönetici ve personel girişleri ayrılmıştır.
- **Günlük İstatistik Özeti:** Hazır `min()`/`max()` fonksiyonları kullanılmadan özel `for` döngüsü ile seçilen günün en düşük, en yüksek ve ortalama sıcaklığı hesaplanır.
- **Sınır Dışı Uyarı ve Filtreleme:** 15°C altı ve 32°C üstü ölçümler kırmızı ile vurgulanır, tek tıkla filtrelenir ve 35°C üzerinde kritik uyarı verilir.
- **Yönetici Denetim Paneli:** Sisteme giriş kayıtları (loglar) görüntülenir ve hatalı ölçümler silinebilir.

## 🔑 Test Giriş Bilgileri

| Rol | Kullanıcı ID | Şifre |
| :--- | :--- | :--- |
| **Yönetici** | `yusuf` | `Yusuf123*` |
| **Personel** | `ahmet` | `Ahmet123*` |
| **Personel** | `fatma` | `Fatma123*` |

