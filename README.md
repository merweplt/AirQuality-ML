# 🌍 AirQuality-ML: Hava Kalitesi Tahmin Paneli

Sıcaklık ve nem değerlerinden **PM10 partikül madde** seviyesini tahmin eden bir makine öğrenmesi projesi. Veri, SQL veritabanında saklanır. Tahminler interaktif bir **Streamlit** paneliyle sunulur.

![Model sonucu](outputs/sonuc.png)

## ✨ Özellikler

- **Random Forest regresyonu:** Sıcaklık ve nemden PM10 tahmini (scikit-learn)
- **Veritabanı katmanı:** SQLAlchemy ile veri kaydetme ve okuma. Varsayılan SQLite, bağlantı adresi değiştirilerek PostgreSQL de kullanılabilir.
- **İnteraktif panel:** Kaydırıcılarla anlık tahmin, kirlilik uyarısı, konum haritası ve veri tablosu
- **Model değerlendirmesi:** Eğitim/test ayrımı ve MSE (ortalama kare hata) ölçümü

## 🛠 Teknolojiler

Python · pandas · scikit-learn · SQLAlchemy · SQLite · Streamlit · Matplotlib

## 📁 Proje Yapısı

```
AirQuality-ML/
├── app.py              # Streamlit paneli
├── src/
│   ├── main.py         # Veriyi veritabanına yazar, modeli eğitir, grafiği üretir
│   ├── model.py        # AirQualityModel (RandomForestRegressor)
│   └── database.py     # DatabaseManager (SQLAlchemy)
├── outputs/            # Üretilen grafikler
└── requirements.txt
```

## 🚀 Kurulum ve Çalıştırma

```bash
git clone https://github.com/merweplt/AirQuality-ML.git
cd AirQuality-ML
pip install -r requirements.txt

# 1) Veritabanını oluştur, modeli eğit ve grafiği üret
python src/main.py

# 2) Paneli başlat
streamlit run app.py
```

## 📌 Notlar ve Geliştirme Planı

Bu sürüm, uçtan uca akışı (veri → veritabanı → model → arayüz) göstermek için **12 örnek ölçümle** çalışır. Planlanan geliştirmeler:

- [ ] Gerçek istasyon verisiyle eğitim (ör. Çevre ve Şehircilik Bakanlığı hava kalitesi verileri)
- [ ] Rüzgâr hızı ve basınç gibi ek özellikler
- [ ] Panelde bölge seçimine göre farklı istasyon verisi
