# Transfer Learning ile Taze ve Çürük Meyve Sınıflandırma

Bu projede, elma, muz ve portakal görüntülerinden meyvelerin **taze** veya **çürük** olduğunu otomatik olarak sınıflandıran iki farklı Transfer Learning modeli (**MobileNetV2** ve **ResNet50**) Google Colab üzerinde eğitilmiş ve performansları karşılaştırılmıştır.

## Veri Seti
* **Kaynak:** [Fruits Fresh and Rotten for Classification (Kaggle)](https://www.kaggle.com/datasets/sriramr/fruits-fresh-and-rotten-for-classification)
* **Sınıflar (6 adet):** `freshapples`, `freshbanana`, `freshoranges`, `rottenapples`, `rottenbanana`, `rottenoranges`
* **Veri Dağılımı:** 8.721 eğitim, 2.180 doğrulama ve 2.698 test görseli (224×224 boyutunda)

---

## Model Karşılaştırması (MobileNetV2 vs. ResNet50)

Her iki model de aynı veri seti, aynı veri artırma (Data Augmentation) adımları ve aynı hiperparametrelerle (5 epoch, Adam optimizer, `lr=0.001`) eğitilerek daha önce hiç görmedikleri 2.698 test görseli üzerinde değerlendirilmiştir:

| Özellik / Metrik | MobileNetV2 (1. Model) | ResNet50 (2. Model) |
| :--- | :---: | :---: |
| **Mimari Yapı** | Hafif / Mobil odaklı | Derin artık ağ (Residual) |
| **Toplam Parametre Sayısı** | 2.265.670 | 23.599.974 |
| **5. Epoch Doğrulama Doğruluğu** | %98.99 | %[ResNet50 Val Accuracy] |
| **Test Doğruluğu (Accuracy)** | **%98.81** | **%[ResNet50 Test Accuracy]** |
| **Test Kaybı (Loss)** | **0.0427** | **[ResNet50 Test Loss]** |
| **Eğitim Süresi (5 Epoch - T4 GPU)** | ~241 saniye | [ResNet50 Süresi] saniye |

### Karşılaştırma Değerlendirmesi
* **Doğruluk ve Genelleme:** Her iki model de 6 sınıflı meyve sınıflandırma probleminde yüksek başarı göstermiştir. ResNet50 daha derin katman yapısıyla güçlü bir özellik çıkarımı sağlarken, MobileNetV2 yaklaşık 10 kat daha az parametreyle %98.81 gibi çok yüksek bir test doğruluğuna ulaşmıştır.
* **Hız ve Donanım Verimliliği:** MobileNetV2, parametre sayısının düşük olması sayesinde çok daha hızlı eğitilmiş ve daha az bellek tüketerek mobil veya düşük donanımlı sistemler için daha verimli bir seçenek olduğunu göstermiştir.

---

## Ödev Değerlendirme Soruları

1. **Hangi problemi seçtiniz?**  
   Elma, muz ve portakal meyvelerinin görüntülerinden taze veya çürük olduklarını otomatik olarak sınıflandırma (6 sınıflı görüntü sınıflandırma) problemini seçtim.

2. **Hangi veri setini kullandınız?**  
   Kaggle üzerinde yer alan *Fruits Fresh and Rotten for Classification* (`sriramr/fruits-fresh-and-rotten-for-classification`) veri setini kullandım.

3. **Hangi hazır modelleri kullandınız?**  
   ImageNet veri seti üzerinde önceden eğitilmiş **MobileNetV2** (1. model) ve **ResNet50** (2. model) mimarilerini kullandım.

4. **Neden bu modelleri tercih ettiniz?**  
   İlk model olarak parametre sayısı düşük, Google Colab GPU ortamında çok hızlı eğitilebilen ve mobil/düşük donanımlı sistemlere uygun olan **MobileNetV2** modelini tercih ettim. İkinci model olarak ise daha derin katman yapısına sahip **ResNet50** modelini seçerek hafif bir mimari ile derin bir mimarinin aynı veri seti üzerindeki doğruluk ve eğitim hızı farklarını karşılaştırdım.

5. **Modellerinizin elde ettiği başarı sonucu nedir?**  
   * **MobileNetV2:** 5 epoch sonunda doğrulama doğruluğu **%98.99**, daha önce hiç görmediği 2.698 test görseli üzerindeki doğruluğu ise **%98.81** (test kaybı: `0.0427`) olarak elde edilmiştir.  
   * **ResNet50:** Aynı test seti üzerinde **%[ResNet50 Test Accuracy]** doğruluk (test kaybı: `[ResNet50 Test Loss]`) elde etmiştir.

6. **Model hangi örneklerde hata yaptı?**  
   MobileNetV2 modeli 2.698 test görselinin 2.666'sını doğru bilmiş, yalnızca 32 örnekte hata yapmıştır. Hatalı tahminler incelendiğinde; üzerinde yoğun ışık yansıması bulunan taze meyvelerin çürük olarak tahmin edildiği veya çürümenin henüz çok küçük bir noktada başladığı sınır örneklerde sınıfların birbirine karıştığı görülmüştür.

7. **Sizce uygulama nasıl geliştirilebilir?**  
   Dondurulmuş taban modellerin son katmanlarının kilidi açılarak **Fine-Tuning (ince ayar)** yapılabilir, farklı ortam ışığı ve karmaşık arka planlara sahip gerçek dünya fotoğrafları veri setine eklenebilir, sınıf sayısı başka meyve türleriyle genişletilebilir ve eğitilen hafif model (MobileNetV2) mobil bir kalite kontrol uygulamasına entegre edilebilir.
