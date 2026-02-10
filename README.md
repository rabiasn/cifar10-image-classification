# CIFAR-10 Görüntü Sınıflandırma

CNN (Convolutional Neural Network) ile 10 farklı nesne kategorisini tanıyan derin öğrenme projesi.

## Ne Yaptım?

TensorFlow/Keras kullanarak bir CNN modeli eğittim. Model 32x32 piksel renkli görüntüleri 10 kategoriye ayırıyor: uçak, araba, kuş, kedi, geyik, köpek, kurbağa, at, gemi, kamyon.

## Klasör Yapısı

```
cifar10-image-classification/
├── notebooks/
│   └── cifar10_cnn.ipynb
└── README.md
```

## Kurulum

```bash
pip install tensorflow matplotlib numpy
```

Jupyter'ı başlat:

```bash
jupyter notebook
```

## Veri Seti

- **Kaynak:** CIFAR-10 (TensorFlow/Keras içinde hazır geliyor)
- **Boyut:** 60,000 renkli görüntü (32x32 piksel)
- **Eğitim:** 50,000 görüntü
- **Test:** 10,000 görüntü
- **Sınıflar:** 10 kategori

## Ne Öğrendim?

### CNN (Convolutional Neural Network)
Görüntü işleme için özel neural network mimarisi. Convolutional katmanlar görüntüdeki özellikleri (kenarlar, şekiller, desenler) otomatik olarak öğreniyor.

### Model Mimarisi
- 3 Convolutional katman (32, 64, 64 filtre)
- 2 MaxPooling katman
- 2 Dense katman
- Toplam 122,570 parametre

### Normalizasyon
Piksel değerlerini 0-255 aralığından 0-1 aralığına çekerek modelin daha iyi öğrenmesini sağladım.

## Sonuçlar

- **Test Accuracy:** %71.61
- **Eğitim Süresi:** 10 epoch (~5 dakika)
- **Model başarılı bir şekilde 10 kategoriyi ayırt ediyor**

Model eğitim sırasında %41'den %76'ya çıktı. Test seti üzerinde %71.61 doğruluk elde ettim.

## Kullandığım Teknolojiler

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Jupyter Notebook

## Proje Süreci

1. CIFAR-10 veri setini yükledim
2. Veriyi normalize ettim (0-1 aralığı)
3. CNN modelini tasarladım
4. Modeli 10 epoch boyunca eğittim
5. Sonuçları görselleştirdim

## İletişim

- GitHub: [@rabiasn](https://github.com/rabiasn)
- LinkedIn: [rabia-kalay](https://linkedin.com/in/rabia-kalay)
