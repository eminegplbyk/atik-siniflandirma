# Atık Görüntü Sınıflandırma (PyTorch)

Bu proje, bir atık fotoğrafına bakarak atığın türünü (karton, cam, metal, kâğıt, plastik, çöp) tahmin eden bir görüntü sınıflandırma modelidir. PyTorch ve hazır eğitilmiş bir ResNet18 modeli (transfer öğrenme) ile geliştirdim; TrashNet veri seti (2.527 fotoğraf, 6 sınıf) üzerinde eğittim.

İlk denemede yaklaşık %75 doğruluk elde ettim. Sonuçları sınıf bazında inceleyip zayıf sınıfları belirledim, ardından ince ayar (fine-tuning) ve sınıf ağırlığı ile modeli iyileştirdim. Hiç görmediği test fotoğraflarında **%89 doğruluğa** ulaştı.

<!-- TODO: örnek fotoğraflar görselini ekle -->
<!-- ![Her sınıftan örnek fotoğraflar](docs/images/ornek_fotograflar.png) -->

## Veri

[TrashNet](https://huggingface.co/datasets/garythung/trashnet) veri setinin yeniden boyutlandırılmış sürümünü (`dataset-resized`) kullandım.

| Sınıf | Fotoğraf sayısı |
|---|---|
| cardboard (karton) | 403 |
| glass (cam) | 501 |
| metal | 410 |
| paper (kâğıt) | 594 |
| plastic (plastik) | 482 |
| trash (çöp) | 137 |
| **Toplam** | **2.527** |

**Dengesiz veri:** Sınıflar eşit sayıda değil. En çok fotoğrafı kâğıt (594), en azı çöp (137) sınıfında var. Bu yüzden sadece genel doğruluğa değil, sınıf bazında sonuçlara (precision, recall) baktım.

**Veri bölme:** Fotoğrafları rastgele (`seed=42`) üçe ayırdım:

| Küme | Fotoğraf | Ne için kullandım |
|---|---|---|
| Eğitim | 1.768 (%70) | Modeli eğitmek |
| Doğrulama | 379 (%15) | Ayarları kontrol etmek, iyileştirmeleri karşılaştırmak |
| Test | 380 (%15) | Son sonuç, en sonda bir kez |

Tüm fotoğraflar 224x224 boyutuna getirildi ve ImageNet ortalama/standart sapma değerleriyle normalize edildi.

## Yöntem

- **Model:** ImageNet üzerinde önceden eğitilmiş ResNet18. Son katmanı 6 sınıflı yeni bir katmanla değiştirdim.
- **Aşama 1 – Sadece son katman:** Modelin geri kalanını dondurup yalnızca son katmanı 5 tur eğittim (Adam, öğrenme oranı 0,001).
- **Aşama 2 – İnce ayar (fine-tuning):** Modelin son bloğunun (`layer4`) kilidini açıp 3 tur daha eğittim (Adam, öğrenme oranı 0,0001). Bu, modelin fotoğraflardaki ince ayrıntıları (yüzey, doku, parlaklık) atık verisine göre öğrenmesini sağladı.
- **Aşama 3 – Sınıf ağırlığı:** Çöp sınıfında yalnızca 89 eğitim fotoğrafı olduğu için kayıp fonksiyonunda sınıf ağırlığı kullandım (çöp için yaklaşık 3,3; kâğıt için 0,7). Böylece model az örnekli sınıfı daha çok önemsedi. Bu aşamada 3 tur daha eğittim.
- **Değerlendirme:** Genel doğruluğun yanında precision, recall, f1-score ve hata matrisine (confusion matrix) baktım.

## Sonuçlar

### İyileştirme süreci (doğrulama seti)

| Aşama | Genel doğruluk | Metal recall | Çöp recall |
|---|---|---|---|
| 1. Sadece son katman | ~0,75 | 0,49 | 0,33 |
| 2. + İnce ayar | 0,86 | 0,81 | 0,54 |
| 3. + Sınıf ağırlığı | 0,88 | 0,84 | 0,71 |

İlk modelde metalin yaklaşık yarısı kaçırılıyordu ve hata matrisinde metalin büyük kısmı cam olarak tahmin ediliyordu. İnce ayar bu karışıklığı belirgin şekilde azalttı. Sınıf ağırlığı çöp sınıfının yakalanma oranını artırdı; buna karşılık plastik ve cam gibi bazı sınıflarda küçük bir düşüş gördüm.

### Son sonuç (test seti, 380 fotoğraf)

**Genel doğruluk: 0,89**

| Sınıf | Precision | Recall | F1 | Fotoğraf |
|---|---|---|---|---|
| cardboard | 0,98 | 0,92 | 0,95 | 59 |
| glass | 0,88 | 0,87 | 0,88 | 78 |
| metal | 0,79 | 0,93 | 0,86 | 61 |
| paper | 0,91 | 0,97 | 0,94 | 92 |
| plastic | 0,89 | 0,77 | 0,83 | 66 |
| trash | 0,90 | 0,79 | 0,84 | 24 |
| **Ortalama (macro)** | **0,89** | **0,88** | **0,88** | **380** |

Doğrulama (0,88) ve test (0,89) doğrulukları birbirine yakın; model doğrulama setine özel bir uyum geliştirmemiş görünüyor.

<!-- TODO: hata matrisi görselini ekle -->
<!-- ![Test seti hata matrisi](docs/images/hata_matrisi.png) -->

## Sınırlılıklar

- **Düz arka plan:** TrashNet fotoğrafları düz, açık renkli bir zeminde, tek nesne olarak çekilmiş. Model karmaşık arka planlarda ya da birden fazla atığın bulunduğu fotoğraflarda daha kötü sonuç verebilir. Bunu gerçek hayat fotoğraflarıyla denemedim.
- **Az örnekli sınıf:** Çöp sınıfında test setinde yalnızca 24 fotoğraf var. Bu sınıfın metrikleri birkaç fotoğrafla bile belirgin şekilde değişebilir, bu yüzden bu değerleri kesin sayı değil yaklaşık bir gösterge olarak okumak gerekir.
- **Plastik karışması:** Test setinde en zayıf sınıf plastik (recall 0,77). Plastikler en çok metal ve camla karışıyor.
- **Eğitimin rastgeleliği:** Her çalıştırmada sonuçlar küçük farklarla değişiyor (örneğin ilk aşama doğruluğu iki denemede 0,78 ve 0,75 çıktı). Raporlanan değerler tek bir eğitim sürecine aittir.
- **Veri artırma yok:** Fotoğrafları döndürme, çevirme gibi yöntemlerle çoğaltmadım.

## Geliştirme fikirleri

- Veri artırma (döndürme, çevirme, parlaklık değişimi) eklemek
- Farklı ortamlarda, karmaşık arka planda çekilmiş fotoğraflarla modeli denemek
- Daha büyük bir modeli (örneğin ResNet50) karşılaştırmak
- Fotoğraf yükleyip tahmin gösteren basit bir arayüz yapmak

## Nasıl çalıştırılır

Projeyi Python 3.12 ve Windows ile geliştirdim. Eğitim için ekran kartı gerekmiyor, işlemcide de çalışır (birkaç dakika sürer).

1. Projeyi indirin ve klasörüne girin:
   ```
   git clone https://github.com/eminegplbyk/atik-siniflandirma.git
   cd atik-siniflandirma
   ```
2. Sanal ortam oluşturup kütüphaneleri kurun:
   ```
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. [TrashNet](https://huggingface.co/datasets/garythung/trashnet) sayfasından `dataset-resized.zip` dosyasını indirin ve proje klasörüne açın. Sonuçta `dataset-resized` klasörü içinde 6 sınıf klasörü olmalı.
4. Defteri açın ve **Kernel → Restart Kernel and Run All Cells** ile çalıştırın:
   ```
   jupyter notebook
   ```
   Dosya: `01_model.ipynb`

Eğitilmiş model ağırlıkları `atik_modeli.pth` dosyasında bulunuyor.

## Proje yapısı

```
atik-siniflandirma/
├── 01_model.ipynb      # Veri hazırlama, eğitim ve değerlendirme
├── atik_modeli.pth     # Eğitilmiş model ağırlıkları
├── requirements.txt
└── README.md
```

## Kaynaklar

- Veri seti: Gary Thung ve Mindy Yang, [TrashNet](https://github.com/garythung/trashnet) (MIT lisansı)
- Model: torchvision ResNet18 (ImageNet ağırlıkları)
