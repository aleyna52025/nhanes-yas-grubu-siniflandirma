# NHANES Verisiyle Yaş Grubu Sınıflandırması

Yedi rutin sağlık ölçümünden bir kişinin 65 yaş ve üzerinde (**Senior**) olup olmadığını tahmin eden bir makine öğrenmesi çalışması. Sivas Cumhuriyet Üniversitesi Bilgisayar Mühendisliği, Makine Öğrenmesi dersi final projesi olarak hazırlanmıştır.

> Bu depo çalışmanın yöntemini, sonuçlarını ve grafiklerini tanıtır. Kaynak kod burada paylaşılmamıştır.

## Problem

- **Veri:** NHANES 2013–2014 yaş tahmini alt kümesi (UCI). 2278 kişi: 1914 Adult, 364 Senior (%16).
- **Girdiler (7):** cinsiyet, fiziksel aktivite, vücut kitle indeksi, açlık kan şekeri, diyabet tanısı, 2. saat glukoz (OGTT) ve insülin.
- **Yaş kullanılmadı.** Veride yaş sütunu da var, ama hedefi doğrudan belirliyor: "yaş ≥ 65 ise Senior" kuralı tek başına %100 doğruluk verir. Bu yüzden yaş girdiden çıkarıldı. Model yalnızca fizyolojik ölçümlerden öğreniyor.
- **Ölçüt:** Herkese "Adult" diyen bir model bile 0,840 doğruluk alır. Bu yüzden ana ölçüt **makro F1**, ikincil ölçüt Senior'ları yakalama oranıdır (Senior duyarlılığı).

## Yöntem

Veri, sınıf oranları korunarak %80 eğitim ve %20 test (456 kişi, 73 Senior) olarak bölündü. Test seti yalnızca en sonda, bir kez kullanıldı.

| Aşama | Ne yapıldı |
|---|---|
| 1. Çapraz doğrulama | 10 model (KNN, SVM, Naive Bayes, YSA, Random Forest, karar ağacı, DNN, 1D-CNN, CNN-LSTM, TabNet), 5-katlı tabakalı çapraz doğrulama |
| 2. PyCaret | 18 modelin aynı katlamalarla karşılaştırılması |
| 3. Optimizasyon | 7 model için Optuna (TPE), sınıf dengeleme (sınıf ağırlığı / SMOTENC), karar eşiği ayarı, SHAP ile açıklanabilirlik |

Modeller arasındaki farklar Friedman ve Nemenyi testleriyle sınandı. Test setindeki iyileşmeler için Holm düzeltmeli eşleştirilmiş bootstrap ve McNemar testi kullanıldı.

## Sonuçlar

### Aşama 1: Varsayılan modeller Senior'ları yakalayamıyor

![5-katlı çapraz doğrulama karşılaştırması](sekiller/adim1_karsilastirma.png)

Karar ağacı dışındaki bütün modellerin doğruluğu, kesikli çizgiyle gösterilen "herkes Adult" referansının (0,840) etrafında kalıyor. Senior duyarlılığı (kırmızı) ise on modelin sekizinde 0,20'nin altında. Yani yüksek doğruluk, modellerin çoğunluk sınıfını tahmin etmesinden geliyor. En yüksek makro F1 KNN'de (0,604). Derin öğrenme modelleri ve TabNet klasik yöntemleri geçemedi.

### Aşama 2: 18 modelde de tablo aynı

![PyCaret ile 18 modelin karşılaştırması](sekiller/adim2_tum_modeller.png)

Modeller makro F1'e göre sıralandı. En iyi model XGBoost (0,603), onu QDA (0,599) izliyor. Varsayılan ayarlarla 18 modelden yalnızca dördü Dummy modelden istatistiksel olarak anlamlı biçimde ayrıştı. AUC değerleri 0,70 civarında olduğu için modeller iki sınıfı kısmen ayırabiliyor, ama 0,5 eşiğinde Senior'ları büyük ölçüde kaçırıyor.

### Aşama 3: Kazancın büyük kısmı dengelemeden geliyor

![Ablasyon analizi](sekiller/adim3_ablasyon.png)

Her model dört adımda iyileştirildi: varsayılan, one-hot kodlama, optimizasyon ve dengeleme, eşik ayarı. Asıl sıçrama optimizasyon ve dengeleme adımında (yeşil). Eşik ayarı küçük bir ek katkı sağlıyor. Optimizasyondan sonra yedi modelin hepsi 0,62–0,65 aralığında çapraz doğrulama makro F1 değerine ulaştı. Aralarındaki fark istatistiksel olarak anlamlı değil (Friedman p = 0,386).

### Ayrılmış test setinde sonuçlar

![Test setinde varsayılan ve optimize modeller](sekiller/adim3_holdout_once_sonra.png)

| Model | Makro F1 (varsayılan) | Makro F1 (optimize) | Anlamlı artış (Holm) |
|---|---|---|---|
| XGBoost | 0,561 | **0,653** | Evet |
| Random Forest | 0,542 | 0,652 | Evet |
| Lojistik Regresyon | 0,477 | 0,646 | Evet |
| MLP (final model) | 0,561 | 0,637 | Hayır (p = 0,060) |
| QDA | 0,637 | 0,634 | Hayır |
| Extra Trees | 0,533 | 0,626 | Evet |
| KNN | 0,568 | 0,599 | Hayır |

Optimizasyon yedi modelden altısında makro F1'i artırdı, artış dördünde istatistiksel olarak anlamlı. Test setindeki en yüksek skor XGBoost'ta: makro F1 0,653, Senior duyarlılığı 0,438, AUC 0,757. Final model ise test setine bakılmadan, çapraz doğrulama skoruna göre seçildi (MLP, eşik 0,52). Bu yüzden test setinde en yüksek skoru alan model değil.

### Final modelin hataları

![Final modelin karışıklık matrisi](sekiller/adim3_final_confusion.png)

Optimizasyondan sonra test setindeki 73 Senior'dan yakalanan sayısı 10'dan 30'a çıktı. Bunun bedeli, Senior denilen Adult sayısının 11'den 49'a çıkması. Senior duyarlılığı 0,137'den 0,411'e yükseldi, doğruluk ise biraz düştü. Senior'ları kaçırmanın daha maliyetli olduğu bir senaryoda bu takas kabul edilebilir.

### Model neye bakıyor? (SHAP)

![SHAP değerleri](sekiller/adim3_shap_beeswarm.png)

Final modelin kararlarını en çok 2. saat glukoz (%28), insülin (%23) ve açlık kan şekeri (%23) belirliyor. Glukoz değerleri arttıkça Senior olasılığı artıyor, yüksek insülin ise Adult yönünde etki ediyor. Bu, yaşla birlikte glukoz toleransının azaldığına ilişkin bilinen bulgularla uyumlu. Bununla birlikte SHAP değerleri nedensellik göstermez; yalnızca modelin bu veride neyi kullandığını gösterir.

## Sonuç ve sınırlılıklar

- Yaş kullanılmadan, yalnızca yedi fizyolojik ölçümle ulaşılabilen performans orta düzeyde: test makro F1 en fazla 0,653, AUC 0,70–0,78. Bu yedi değişkenin iki sınıfı ayırma kapasitesi sınırlı.
- Sınıf dengeleme, model seçiminden daha belirleyici çıktı. Optimizasyondan sonra modeller arasındaki farklar istatistiksel olarak kayboldu.
- Test setinde yalnızca 73 Senior olduğu için güven aralıkları geniş.
- Hiperparametre seçimi ve performans ölçümü aynı katlamalarda yapıldığından, çapraz doğrulama skorları iyimser. Asıl performans test setinde ölçüldü.
- Tek bir NHANES dönemi kullanıldı. Çalışma ders amaçlıdır, klinik kullanım için uygun değildir.

## Tablolar

Sonuç tabloları `tablolar/` klasöründe CSV olarak yer alıyor:

| Dosya | İçerik |
|---|---|
| `adim1_tablo1_5fold_ozet.csv` | Aşama 1: 10 model + Dummy, 5-katlı çapraz doğrulama (ortalama ± std) |
| `adim2_tablo1_pycaret_5fold_cv.csv` | Aşama 2: PyCaret ile 18 model + Dummy |
| `adim3_tablo3_ablasyon_macro_f1.csv` | Aşama 3: adım adım ablasyon (makro F1) |
| `adim3_tablo6_holdout_once_sonra.csv` | Aşama 3: test setinde varsayılan ve optimize modeller, bootstrap ve McNemar testleri |
| `adim3_tablo7_shap_onem.csv` | Final modelin SHAP değişken önemleri |

## Ortam

Python 3.10, scikit-learn 1.4, PyCaret 3.3, XGBoost, LightGBM, CatBoost, TensorFlow, Optuna, imbalanced-learn, SHAP. Tüm deneyler yerel bilgisayarda, yalnızca CPU ile yapıldı (Intel Core i7-12700H, 16 GB RAM). Toplam süre yaklaşık 12 dakika.

## Veri kaynağı

National Center for Health Statistics, *National Health and Nutrition Health Survey 2013–2014 (NHANES) Age Prediction Subset*, UCI Machine Learning Repository, 2019. [doi:10.24432/C5BS66](https://doi.org/10.24432/C5BS66)

---

Hazırlayan: Aleyna Pöge
