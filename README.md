# Deep-Learning-ile-Uydu-Fotograflarindan-Askeri-Ucak-Tiplerinin-Tespiti
VGG16 Transfer Learning yöntemi ile 5 farklı askeri uçak türünü sınıflandıran Keras/TensorFlow projesi.

# Military Aircraft Classification with VGG16

Bu proje, Transfer Learning (Transfer Öğrenme) yöntemini kullanarak uydu fotoğraflarından 5 farklı askeri uçak türünü tespit eden bir derin öğrenme modelidir.

## Proje Hakkında
Sıfırdan bir model eğitmek yerine, daha önce milyonlarca görüntü ile eğitilmiş **VGG16** modelinin ağırlıklarını kullandım. Bu sayede daha az veri ile çok daha yüksek doğruluk oranı elde edildi.

Kullanılan Model: VGG16 (ImageNet ağırlıkları ile)
Yöntem:Transfer Learning (Feature Extraction)
Başarı Oranı (Accuracy): ~%97

## Veri Seti (Dataset)
Model şu 5 uçak tipini sınıflandırmaktadır:
1. A-10 Thunderbolt
2. Boeing B-52
3. Boeing E-3 Sentry
4. F-22 Raptor
5. KC-10 Extender

## Kullanılan Teknolojiler
* **Python**
* **TensorFlow / Keras**
* **NumPy & Matplotlib**
* **VGG16** (Pre-trained Model)

## Sonuçlar
Model eğitimi 3 epoch sonunda **%97** civarında bir doğruluk oranına ulaşmıştır. Eğitim sırasında `categorical_crossentropy` kayıp fonksiyonu ve `RMSprop` optimizasyon algoritması kullanılmıştır.

---
*Bu proje Deep Learning öğrenme sürecimin bir parçası olarak geliştirilmiştir.*
