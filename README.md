# YSA-Enerji-Tahmin-Quiz

Akıllı ev verilerinden (ortam sıcaklığı, kişi sayısı, aktif cihaz sayısı, ortalama kullanım süresi) günlük enerji tüketimini (kWh) tahmin eden Yapay Sinir Ağı projesi.

## Model Mimarisi
- **Katmanlar:** `Input(4) -> Dense(64, relu) -> Dense(32, relu) -> Dense(16, relu) -> Dense(1, linear)`
- **Not:** Tek oturumda birden fazla çalıştırma yapıldığında Keras otomatik isimlendirmesi (`sequential_3` / `sequential_5` vb.) değişebilir; mimari ve katman boyutları aynıdır.

## Eğitim Ayarları
- **Optimizer:** Adam (`lr=0.001`)
- **Epoch / Batch Size / Validation Split:** 20 / 32 / 0.20
- **Başlangıç Ağırlıkları:** MSE ve MAE modelleri için ortak başlangıç ağırlıkları ve aynı veri bölümü
- **Ölçeklendirme:** `StandardScaler` (yalnızca eğitim setine `fit_transform`, test ve senaryolara `transform`)

## Test Metrikleri Karşılaştırması

| Model | MSE | MAE | RMSE | R² |
| :--- | :---: | :---: | :---: | :---: |
| **MSE** | 12.2678 | 2.8525 | 3.5025 | 0.7784 |
| **MAE** | **7.7100** | **2.2475** | **2.7767** | **0.8607** |

## Model Seçimi ve Yorum
- **Seçilen En İyi Model:** **MAE**
- **Gerekçe:** Aynı veri bölümü ve başlangıç ağırlıklarıyla yapılan testte MAE modeli dört ortak metriğin tamamında MSE modelini geçti; MSE'yi `12.2678 -> 7.7100`, MAE'yi `2.8525 -> 2.2475`, RMSE'yi `3.5025 -> 2.7767` düşürdü ve R² skorunu `0.7784` seviyesinden `0.8607` seviyesine çıkardı. Kısa eğitim süresinde (20 epoch) kararlı gradyan akışı sağlaması bu deneyde avantaj üretti.

## Depo İçeriği
- `ysa_enerji_tahmin.ipynb`
- `enerji_veri_seti.csv`
- `enerji_tahmin_modeli.keras`
- `scaler.joblib`
- `kayip_grafikleri.png` ve `gercek_vs_tahmin.png`
- `degerlendirme_cevaplari.md`
- `README.md`
