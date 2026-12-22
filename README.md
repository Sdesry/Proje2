# BIL545 · Proje 2 · Online alışveriş oturumlarının analizi

Veri Madenciliğinde İleri Konular · Üsküdar Üniversitesi · 2026–2027 Güz

## Grup

| Grup | Öğrenci | Öğrenci no |
|---|---|---|
| Bireysel çalışma | Mehmet Tankut Yolsal | 264329014 |

## Araştırma sorusu

E-ticaret oturumları hangi davranış profillerine ayrılıyor, aykırı oturumları eğitimden çıkarmak satın alma tahminini nasıl etkiliyor ve model hangi alt gruplarda daha sık hata yapıyor?

## Veri kümesi

- **Veri** UCI *Online Shoppers Purchasing Intention Dataset* (UCI ID 468).
- **Boyut** 12.330 oturum, 17 girdi özniteliği ve `Revenue` hedefi. 1.908 oturum (%15,47) satın almayla sonuçlanmıştır.
- **Lisans** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Künye ve indirme** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset).
- **Proje 1 referansı** [Teslim defteri ve değerlendirme protokolü](https://github.com/Sdesry/Proje1/blob/main/proje1/BIL545_Proje1_Teslim_Kontrol.ipynb).

## Defteri çalıştırma

1. [Proje 2 defterini Colab'da açın](https://colab.research.google.com/github/Sdesry/Proje2/blob/main/proje2/BIL545_Proje2.ipynb).
2. Proje 1'den oluşturulan `p1_proje2_aktarim.zip` paketini kendi Google Drive'ınızda **Drive'ım → Proje2** klasörüne koyun. Paketi yeniden oluşturmanız gerekirse [Proje 1 defterini Colab'da açın](https://colab.research.google.com/github/Sdesry/Proje1/blob/main/proje1/BIL545_Proje1_Teslim_Kontrol.ipynb), hazırlık ve UCI veri yükleme hücrelerini, ardından **Bölüm 2.5** kod hücresini çalıştırın. Oluşan ZIP'i Colab dosya panelinden indirin. Veri ve aktarım dosyaları bu GitHub deposu dışında tutulur.
3. Referans çalıştırmada **scikit-learn 1.6.1** kullanıldı. Farklı bir sürüm varsa ilk import hücresinden önce `%pip install -q scikit-learn==1.6.1` çalıştırıp oturumu yeniden başlatın.
4. **Çalışma Zamanı → Tümünü çalıştır** seçeneğini kullanın. Colab istediğinde Drive bağlantısına izin verin. Veri hücresi paketin SHA-256 manifestini kontrol eder ve 12.330 oturum, 17 girdi ve 1.908 satın alma kaydını doğrular.

## Sonuç özeti

| İnceleme | Başlıca bulgu |
|---|---|
| Referans model | HistGradientBoostingClassifier, 5 kat × 2 tekrarlı grup korumalı çapraz doğrulamada **0,7571 ± 0,0161 AP** elde etti. |
| Kümeleme | K-Means iki davranış profili buldu. İki kümeli çözümde alt örneklem kararlılığı **ARI 0,9844 ± 0,0077** oldu. DBSCAN seçilen yarıçapta tek yoğun küme ve 142 gürültü profili verdi. |
| Aykırı gözlemler | Birleşik sıralamadan seçilen 20 aday, aralık ve tutarlılık kontrollerine göre olağandışı ancak makul bulundu. Eğitimden aykırı profilleri çıkarmanın eşleştirilmiş AP farkı **+0,000423 ± 0,002641** oldu. |
| Alt grup analizi | Toplam hata Kasım'da **%16,56**, satın almayla sonuçlanan oturumları kaçırma oranı Temmuz'da **%62,12** oldu. |

Sonuçlar aynı veri kümesindeki çapraz doğrulama test tahminlerine dayanır. Başka bir siteye veya döneme genelleme için bağımsız veriyle değerlendirme gerekir.

## Katkı beyanı

| Üye | Üstlenilen kısımlar ve işler | Sunum kapsamı |
|---|---|---|
| Mehmet Tankut Yolsal | Bireysel çalışma. Ortak bölüm ve Bölüm 1–3 için Colab hücrelerini çalıştırdı, sonuçları kontrol etti, yorumları deftere işledi ve sunuma hazırlandı. | Proje 1 referans modeli, kümeleme, aykırı gözlem analizi, alt grup bulguları ve sınırlılıklar. |

ChatGPT ile planlama, Python kodu ve hata ayıklama, kaynak kontrolü, bilimsel yorum ve sunum metni hazırlığı desteklendi. Ayrıntılar defterdeki yapay zekâ beyanında yer alır.

## Sunum videosu

[**Video bağlantısı** Sonradan eklenecek. Video yüklendikten sonra Google Drive paylaşımı “Bağlantıya sahip olan herkes görüntüleyebilir” olarak ayarlanacaktır.](https://drive.google.com/file/d/1EP059rfyBfWANf7B68MhVcqnLSMlI2lQ/view?usp=sharing)
