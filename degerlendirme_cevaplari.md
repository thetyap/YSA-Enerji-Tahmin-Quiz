# Degerlendirme Sorulari

1. **Neden regresyon?** Cikis (gunluk enerji tuketimi, kWh) surekli sayisal bir degerdir; cikis katmaninda lineer aktivasyonla miktar tahmini yapilir.
2. **MSE ve MAE farki:** MSE hata karelerinin ortalamasini, MAE mutlak hatalarin ortalamasini alir.
3. **Buyuk hatalara duyarlilik:** MSE daha duyarlidir; karesi alindigi icin aykiri degerler gradyani buyutur.
4. **Optimizer ve kayip fonksiyonu farki:** Kayip fonksiyonu hatayi olcer; Adam optimizer bu hatanin gradyanlariyla agirliklari gunceller.
5. **Kaydetme ve yeniden yukleme avantajlari:** Egitimi tekrarlamadan hizli cikarim saglar, tutarli scaler ile canli tahmine imkan verir.
