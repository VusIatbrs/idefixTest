# Sayfa Nesne Modeli (POM) ile Python Test Projeleri

Bu depo, Python kullanarak üç farklı platform için test otomasyonu projelerini içerir: Web, Mobil Web (MWeb) ve Mobil Uygulama.

## Proje Yapısı

### Genel Yapı
Her proje klasörü (`web/`, `mweb/`, `mobile/`) aşağıdaki yapıyı kullanır:
- `pages/`: Sayfa nesne sınıflarını içerir
  - `base_page.py`: Zengin yardımcı metodları ile temel sınıf (tıklama, bekleme, kaydırma, uyarılar, ekran görüntüsü vb.)
- `tests/`: Test dosyalarını içerir
- `conftest.py`: Test fixture'ları
- `requirements.txt`: Bağımlılıklar
- `.env`: Çevre değişkenleri (URL'ler, API anahtarları vb.)

### Web Testleri (`web/`)
- **Amaç**: Masaüstü web tarayıcılarında test
- **Araçlar**: Selenium 4, Chrome WebDriver
- **Özellikler**: Otomatik sayfa yükleme, çevre değişkenleri, POM mimarisi

### Mobil Web Testleri (`mweb/`)
- **Amaç**: Mobil cihazlarda web sitelerini test (responsive design)
- **Araçlar**: Selenium 4, Chrome mobil emülasyonu

### Mobil Uygulama Testleri (`mobile/`)
- **Amaç**: Native mobil uygulamaları test
- **Araçlar**: Appium, UiAutomator2

## Kurulum ve Çalıştırma

### Ortak Kurulum
1. Python 3.12+ yükleyin
2. Her proje klasörüne gidin ve bağımlılıkları yükleyin: `pip install -r requirements.txt`
3. `.env` dosyasını düzenleyin ve gerekli URL'leri/anahtarları ekleyin

### Web Testleri
```bash
cd web
C:/Users/burakyasin.uyanik1/AppData/Local/Programs/Python/Python312/python.exe -m pytest
```

### Mobil Web Testleri
```bash
cd mweb
C:/Users/burakyasin.uyanik1/AppData/Local/Programs/Python/Python312/python.exe -m pytest
```

### Mobil Uygulama Testleri
1. Android SDK ve emulator kurun
2. Appium Server'ı başlatın: `appium`
3. Android emulator'ı çalıştırın
4. Testleri çalıştırın:
```bash
cd mobile
C:/Users/burakyasin.uyanik1/AppData/Local/Programs/Python/Python312/python.exe -m pytest
```

## Özellikler

- Sayfa Nesne Modeli (POM) mimarisi
- Pytest test çerçevesi
- Açık beklemeler (explicit waits)
- Otomatik WebDriver yönetimi
- Mobil emülasyon desteği
- Appium entegrasyonu