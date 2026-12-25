# Makine Öğrenmesi Projeleri

Pamukkale Üniversitesi Yönetim Bilişim Sistemleri, Büyük Veri ve Makine Öğrenmesi dersi çalışmaları.

## 1. Müşteri segmentasyonu

`musteri-segmentasyonu.ipynb`

- 7.032 telekom müşterisi K-means ile iki segmente ayrıldı (silhouette: 0,48).
- Seeds, Spiral, Banknote ve Faithful veri setlerinde ölçekleme ve K seçiminin etkisi incelendi.
- Veri setleri internetten okunur, ek dosya gerekmez.

## 2. Altın, dolar ve BIST100

`bist100-regresyon.ipynb`

- Altın ve dolar kurunun BIST100 ile ilişkisi aylık verilerle incelendi (Ocak 2010 - Eylül 2025).
- Doğrusal regresyon, Ridge, Lasso ve Elastic Net modelleri 50 rastgele bölmeyle karşılaştırılır.
- Veri kaynağı: TCMB EVDS. `evds_veri.csv` dosyası henüz depoda yoktur; 3. bölümü çalıştırmak için not defteriyle aynı klasöre eklenmelidir.

## Kullanılan araçlar

Python, pandas, NumPy, scikit-learn, matplotlib

## Çalıştırma

    pip install pandas numpy scikit-learn matplotlib notebook
    jupyter notebook
