# YSA-Enerji-Tahmin-Quiz

Akıllı ev verilerinden (ortam sıcaklığı, kişi sayısı, aktif cihaz sayısı, ortalama kullanım süresi) günlük enerji tüketimini (kWh) tahmin eden Yapay Sinir Ağı projesi[cite: 1].

## Model Mimarisi
- **Katmanlar:** `Input(4) -> Dense(64, relu) -> Dense(32, relu) -> Dense(16, relu) -> Dense(1, linear)`[cite: 1]

## Eğitim Ayarları
- **Optimizer:** Adam (`lr=0.001`)[cite: 1]
- **Epoch / Batch Size / Validation Split:** 20 / 32 / 0.20[cite: 1]
- **Başlangıç Ağırlıkları:** MSE ve MAE modelleri için ortak başlangıç ağırlıkları ve aynı veri bölümü[cite: 1]
- **Ölçeklendirme:** `StandardScaler` (yalnızca eğitim setine `fit_transform`, test ve senaryolara `transform`)

## Test Metrikleri Karşılaştırması

| Model | MSE | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: | :---: |
| **MSE** | 12.2677 | 2.8525 | 3.5025 | 0.7784 |
| **MAE** | **7.7100** | **2.2475** | **2.7767** | **0.8607** |

## Model Seçimi ve Yorum
- **Seçilen En İyi Model:** **MAE**[cite: 1]
- **Gerekçe:** Sentetik veri setindeki gürültü ve uç değerler karşısında MAE modeli tüm ortak test metriklerinde daha başarılı oldu; MSE'yi `12.27 -> 7.71`, MAE'yi `2.85 -> 2.25`, RMSE'yi `3.50 -> 2.78` düşürdü ve R² skorunu `0.7784` seviyesinden `0.8607` seviyesine çıkardı[cite: 1].

## Depo İçeriği
- Kaynak kod (`.ipynb` / `.py`)
- `enerji_veri_seti.csv`
- `enerji_tahmin_modeli.keras`
- `scaler.joblib`
- `kayip_grafikleri.png` ve `gercek_vs_tahmin.png`
- `degerlendirme_cevaplari.md`
- `README.md`