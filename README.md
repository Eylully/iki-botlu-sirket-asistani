# İki Botlu Şirket Asistanı

Tech İstanbul bootcamp bitirme projesi. Bir ev aletleri mağazası için n8n üzerinde çalışan, aynı verileri kullanan iki Telegram botu.

## Botlar

| Özellik | Müşteri botu | Personel botu |
|---|---|---|
| Ürün, fiyat, stok sorgulama | ✓ | ✓ |
| Kullanım kılavuzunda arama (RAG) | ✓ | ✓ |
| Döviz çevirisi ve hesaplama | ✓ | ✓ |
| Web araması | ✓ | ✓ |
| Destek kaydı açma | ✓ | |
| Cari ve bakiye sorgulama | | ✓ |
| Onaylı stok güncelleme | | ✓ |

## Kullanılan teknolojiler

n8n, Telegram Bot API, Google Gemini (sohbet ve embedding), PostgreSQL + pgvector, Google Sheets, Tavily, Frankfurter döviz API'si

## Dosyalar

- `Musteri.json`: müşteri botu
- `Personel.json`: personel botu
- `Kilavuz_Yukleme.json`: kılavuz metnini vektör veritabanına yükler

## Kurulum

1. n8n'de üç JSON dosyasını ayrı ayrı içe aktarın (**Import from File**).
2. Şu credential'ları oluşturup ilgili node'larda seçin: Telegram (iki ayrı bot), Google Gemini, Google Sheets, Postgres, Tavily.
3. pgvector eklentisi olan bir PostgreSQL veritabanı hazırlayın.
4. Aşağıdaki yapıda bir Google Sheet oluşturun:

| Sayfa | Sütunlar |
|---|---|
| `urunler` | `urun_adi`, `fiyat`, `stok_adedi` |
| `cariler` | müşteri/firma adı, telefon, bakiye |
| `destek_kayitlari` | `tarih`, `chat_id`, `urun`, `sorun`, `durum` |

5. Google Sheets node'larında kendi dosyanızı ve sayfanızı yeniden seçin (`YOUR_GOOGLE_SHEET_ID` yer tutucudur).
6. `Personel` akışındaki `Telegram Trigger` içinde `YOUR_TELEGRAM_USER_ID` yerine kendi Telegram kullanıcı ID'nizi yazın.
7. `Kilavuz Yukleme` akışını **bir kez** çalıştırın (tekrar çalıştırmak kayıtları çoğaltır).
8. İki bot akışını etkinleştirin. Telegram webhook için n8n'in HTTPS ile dışarıdan erişilebilir olması gerekir.

> Not: Bu depoda yalnızca Blender BL200 kılavuz metni vardır. KM100 için kendi metninizi `Edit Fields` node'una koyup akışı ayrıca çalıştırın.

## Güvenlik

- Müşteri botunda cari bilgilerine erişen bir araç yoktur.
- Personel botu yalnızca tanımlı Telegram kullanıcısına yanıt verir.
- Stok güncellemesi için botun onay istemesi talimatlarda tanımlıdır.
- Destek kayıtları formül olarak yorumlanmaması için ham metin (RAW) yazılır.
- Depoda API anahtarı, token veya gerçek kimlik bilgisi bulunmaz.
