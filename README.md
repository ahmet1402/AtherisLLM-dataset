# AtherisLLM Dataset — Turkish QA (v0.1.0)

Türkçe büyük dil modellerinin denetimli ince ayarı (Supervised Fine-Tuning, SFT) için hazırlanmış, Vikipedi temelli sentetik soru-cevap veri seti. AtherisLLM projesinin ilk deneysel veri sürümüdür; herhangi bir kurumun resmî veri seti değildir.

## Veri

| Bölüm | Soru-cevap |
|---|---:|
| Train | 27.485 |
| Validation | 1.449 |
| Test | 1.390 |
| **Toplam** | **30.324** |

`data/` altındaki UTF-8 JSONL dosyalarında her satır bir user/assistant mesaj çifti içerir:

```json
{"messages":[{"role":"user","content":"Cengiz Han'ın doğum adı neydi?"},{"role":"assistant","content":"Cengiz Han'ın doğum adı Temuçin'dir."}]}
```

`metadata/kaynakli_temiz_veri-01.jsonl` ve `metadata/kaynakli_temiz_veri-02.jsonl` her örneğin kimliğini, sorusunu, cevabını, kanıtını, kaynak başlığını, bağlantısını ve veri bölümünü içerir; ayrı bir eğitim seti değildir.

## Yöntem

1. Türkçe Vikipedi metinleri parçalara ayrıldı.
2. Gemma 4 E2B ile kaynak metne dayalı sentetik soru, cevap ve kanıt üretildi.
3. JSON yapısı, zorunlu alanlar ve kanıtın ilgili kaynak parçasında bulunması denetlendi.
4. Unicode NFKC, Türkçe küçük harf dönüşümü ve boşluk normalizasyonuyla soru tekrarları belirlendi. 531 tekrar kaldırıldı; farklı cevaplı 105 soru grubundan 210 kayıt ve örnek incelemesinde belirlenen 2 hatalı kayıt ayrıldı.
5. Kaynak makale kimliğine göre mevcut train/validation/test ayrımı korundu; bölümler arasında aynı kaynak kimliği veya normalize edilmiş soru bulunmadığı doğrulandı.

Bu işlemler anlamsal doğruluğu garanti etmez. Sentetik cevaplar eksik, hatalı veya güncelliğini yitirmiş olabilir; tüm kayıtlar insan denetiminden geçmemiştir. Test bölümü eğitime katılmamalıdır.

## Kaynak ve lisans

- Kaynak derleme: [Turkish Wikipedia Dataset — Osman Kagan Kurnaz (Kaggle)](https://www.kaggle.com/datasets/osmankagankurnaz/turkish-wikipedia-dataset).
- Asıl metinler: [Türkçe Vikipedi](https://tr.wikipedia.org/), Vikipedi katkıcıları. Her kaydın kaynak bağlantısı metadata dosyasındadır; makale geçmişi yazar atıflarını sağlar.
- Metinler kaynaklardan işlenmiş; Gemma ile soru-cevap üretilmiş ve filtrelenmiştir.
- Veri setindeki lisanslanabilir katkılar ve CC BY-SA kapsamındaki türev içerik [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) altında sunulur; üçüncü taraf materyalinin kendi koşulları saklıdır. Kaggle derlemesinin ayrı lisans etiketi doğrulanamamıştır.
- Üretici model: [Gemma kullanım koşulları](https://ai.google.dev/gemma/terms). Model ağırlıkları bu depoda yer almaz.

Atıf önerisi: AtherisLLM Dataset, v0.1.0 (2026), https://github.com/ahmet1402/AtherisLLM-dataset; ayrıca kullanılan Vikipedi makalelerine ve kaynak derlemeye atıf veriniz.
