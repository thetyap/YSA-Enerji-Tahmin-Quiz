# Değerlendirme Soruları

1. **Bu problem neden bir regresyon problemidir?**
   Hedef değişken olan günlük enerji tüketimi (`kWh`) ayrık sınıflar yerine sürekli bir sayısal büyüklük olduğu için regresyon problemidir. Çıkış katmanında tek nöron ve `linear` aktivasyon kullanılarak doğrudan miktar tahmini yapılmıştır.

2. **MSE ve MAE kayıp fonksiyonları arasındaki fark nedir?**
   MSE hata karelerinin ortalamasını (`(y - ŷ)²`), MAE ise mutlak hataların ortalamasını (`|y - ŷ|`) alır. Bu deneyde MAE modeli `2.2475` MAE ve `7.7100` MSE elde ederken, MSE modeli `2.8525` MAE ve `12.2678` MSE değerinde kalmıştır.

3. **Hangi kayıp fonksiyonu büyük tahmin hatalarına karşı daha duyarlıdır?**
   **MSE** büyük hatalara karşı daha duyarlıdır; hata karesi alındığında sapmalar **karesel (kuadratik)** olarak büyür ve gradyanları sertleştirir. Test setinde RMSE'nin `3.5025` (MSE) yerine `2.7767` (MAE) çıkması ve R²'nin `0.7784`ten `0.8607`ye yükselmesi, bu veri ve 20 epoch düzeninde daha dengeli bir uyum sağlandığını gösterir.

4. **Optimizer ve kayıp fonksiyonu arasındaki fark nedir?**
   Kayıp fonksiyonu (MSE/MAE) tahmin ile gerçek değer arasındaki hatayı sayısal olarak ölçer; optimizer (`Adam`, `lr=0.001`) ise bu hatanın türevlerini kullanarak ağ ağırlıklarını günceller. İkisi birlikte çalışsa da hedefi tanımlayan kayıp, güncellemeyi yöneten optimizer'dır.

5. **Modeli kaydetmenin ve yeniden yüklemenin avantajları nelerdir?**
   Eğitimi tekrarlamadan hızlı çıkarım (inference) sağlar, GPU/zaman maliyetini düşürür ve `scaler.joblib` ile birlikte saklandığında yeni ev senaryolarında aynı ön işleme hattını korur. Böylece `enerji_tahmin_modeli.keras` doğrudan yüklenip kWh tahminleri üretilebilir.
