# Cursor Windows Sorun Giderme Rehberi

## Yaygın Sorunlar ve Çözümler

### 1. Cursor Uygulaması Başlamıyor
- **Çözüm 1**: Cursor'ı yönetici olarak çalıştırın
- **Çözüm 2**: Windows Defender'da Cursor'ı güvenli uygulamalar listesine ekleyin
- **Çözüm 3**: Cursor'ı tamamen kaldırıp yeniden kurun

### 2. Dosya Yolu Sorunları
- Windows'ta `\` kullanılır, Linux/Mac'te `/` kullanılır
- Uzun dosya yolları sorun yaratabilir
- Türkçe karakter içeren klasör isimleri sorun yaratabilir

### 3. İzin Sorunları
```cmd
# Cursor'ı yönetici olarak çalıştırma
# Sağ tık > "Yönetici olarak çalıştır"
```

### 4. Port ve Firewall Sorunları
- Windows Firewall'da Cursor için istisna oluşturun
- Antivirüs yazılımının gerçek zamanlı korumasını geçici olarak kapatın

### 5. Node.js ve Dependencies
```cmd
# Node.js kurulu mu kontrol edin
node --version
npm --version

# Eğer kurulu değilse:
# https://nodejs.org/en/download/ adresinden indirin
```

### 6. Git Konfigürasyonu
```cmd
# Git kullanıcı bilgilerini ayarlayın
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## Hızlı Kontrol Listesi

1. ✅ Cursor en son sürümü kurulu mu?
2. ✅ Windows güncel mi?
3. ✅ Antivirüs Cursor'ı engelliyor mu?
4. ✅ Yönetici izinleri var mı?
5. ✅ Internet bağlantısı stabil mi?
6. ✅ Workspace klasörü erişilebilir mi?

## Gelişmiş Sorun Giderme

### Event Viewer Kontrolü
1. Windows + R → `eventvwr.msc`
2. Windows Logs → Application
3. Cursor ile ilgili hata mesajlarını arayın

### Cursor Logları
- `%APPDATA%\Cursor\logs` klasörünü kontrol edin
- Son hata mesajlarını inceleyin

### Temiz Kurulum
1. Cursor'ı kaldırın
2. `%APPDATA%\Cursor` klasörünü silin
3. Cursor'ı yeniden kurun
4. Workspace'i yeniden açın