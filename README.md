# Diş Düzenleme Aracı

Bu proje, yüz fotoğrafları üzerinde diş telleri ekleme, diş beyazlatma, porselen kaplama ve eksik diş tamamlama gibi işlemleri otomatikleştiren bir komut satırı aracıdır. Çekirdek işlevsellik `main.py` içerisinde yer alır ve OpenAI `gpt-image-1` modeli ile MediaPipe, OpenCV ve Pillow gibi kütüphanelerden yararlanır.

## Gereksinimler

- Python 3.10 veya üzeri
- OpenAI hesabı ve `gpt-image-1` modeline erişim
- Aşağıdaki Python paketleri:
  - `openai`
  - `opencv-python`
  - `mediapipe`
  - `pillow`
  - `numpy`
  - `requests`

Kurulum için:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows için: .venv\Scripts\activate
pip install -r requirements.txt  # requirements.txt yoksa aşağıdaki satırı kullanın
pip install pillow opencv-python numpy requests openai mediapipe
```

## Ortam Değişkenleri

OpenAI API anahtarınızı şu yöntemlerden biriyle sağlayabilirsiniz:

- Komut satırında `--api-key` argümanı
- Ortam değişkeni `OPENAI_API_KEY`
- `~/.config/openai/key` dosyası
- Proje kökündeki `.env` dosyasında `OPENAI_API_KEY=...`

## Kullanım

Temel komut yapısı:

```bash
python main.py --effect <efekt_kodu> --input <girdi_dosyası> [opsiyonlar]
```

### Desteklenen efektler

| Kod | Açıklama |
| --- | --- |
| `1` | Fotoğraftaki görünür dişlere metal diş teli (braces) ekler. |
| `2` | Yerel beyazlatma gerçekleştirir; OpenAI API'si gerekmez. |
| `3` | Eksik dişi porselen kaplama ile tamamlar. |
| `4` | Eksik dişi doğal görünümlü şekilde yeniden inşa eder. |

### Örnekler

```bash
# 1) Diş teli ekleme
python main.py --effect 1 --input input.jpg --output outputs/braces.png --size 1024x1536

# 2) Yerel beyazlatma (API gerektirmez)
python main.py --effect 2 --input input.jpg --output outputs/whiten.png --strength 0.7 --save-mask

# 3) Eksik dişi doldurma (referans görüntü ile)
python main.py --effect 3 --input input.jpg --ref ref.jpg --output outputs/fill.png
```

### Önemli parametreler

- `--ref`: Üst kısımda düzenlenecek yüz, alt kısımda referans olacak şekilde otomatik kanvas oluşturur.
- `--size`: OpenAI cevabının çözünürlüğü (varsayılan `1024x1536`).
- `--teeth-count`: Diş teli ekleme sırasında görünür diş sayısını sabitler.
- `--save-mask`: Maske dosyasını çıktı ile aynı klasöre kaydeder.
- `--no-ref-canvas`: Referans resmi kanvasa yerleştirmeden orijinal görüntüde düzenleme yapar.

## Çıktılar

- Varsayılan çıktı klasörü `outputs/` dizinidir.
- Her çalıştırmada zaman damgası içeren dosya adları oluşturulur (`output_edit_YYYYMMDD_HHMMSS.png`).
- Maske veya kanvas geçici dosyaları aynı klasörde `_tmp_*.png` olarak yer alır.

## Sorun Giderme

- `❌ 'effect' gerekli.` hatası alıyorsanız, `--effect` argümanını (1–4) eklediğinizden emin olun.
- `❌ OpenAI API anahtarı eksik.` mesajı için API anahtarınızı yukarıda belirtilen yöntemlerden biriyle verin.
- MediaPipe kurulumu başarısız olursa, maskeler varsayılan dikdörtgen bant ile oluşturulur; daha iyi sonuç için MediaPipe kurulumunu doğrulayın.

## Geliştirme

Kod stili ve bağımlılıklar `pyproject.toml` dosyasında tanımlıdır. Yeni özellik eklerken:

- Girilen dosyaların varlığını ve çıktı klasörünün oluşturulduğunu doğrulayın.
- OpenAI çağrıları için hata yakalama ve yeniden deneme mekanizmasını koruyun.
- `whiten_teeth.py` senaryosu veya `whiten_teeth` modülü ile entegrasyonu bozmayın.


