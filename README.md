# Pam3uk Stream — Packaged Data

Bu depo, Pam3uk Stream uygulaması için paketlenmiş veri dosyalarını ve uygulama sürümlerini (Release) içerir.

## İçerik

| Yol | Açıklama |
|---|---|
| `channel/channels.enc` | Kanal verisi — JSON, AES-256-CBC ile kodlanmış |
| `channel/radios.enc` | Radyo verisi — JSON, AES-256-CBC ile kodlanmış |
| Releases | Uygulama sürümleri (APK) |

## Erişim adresleri

- `https://raw.githubusercontent.com/DreamParkStorys/Pam3uk-Stream-Data/main/channel/channels.enc`
- `https://cdn.jsdelivr.net/gh/DreamParkStorys/Pam3uk-Stream-Data@main/channel/channels.enc` (yedek CDN)
- Sürüm denetimi: `https://api.github.com/repos/DreamParkStorys/Pam3uk-Stream-Data/releases/latest`

## Dosya biçimi

Her `.enc` dosyası `PAM3UK_ENC_V1:` önekiyle başlar; ardından `Base64(16 bayt IV || AES-256-CBC şifreli metin)` gelir. Anahtar = `SHA-256(gizli anahtar)`. Gizli anahtar bu depoda tutulmaz.

Kodlama/çözme aracı kod deposundadır: `Pam3uk-Stream/tools/encrypt.py` (`PAM3UK_KEY` ortam değişkeni veya yerel `_private/key.txt`).

## Lisans

MIT — ayrıntılar için `LICENSE` dosyasına bakın.

> Uygulama yalnızca kişisel cihazlarda yan yükleme (sideload) amacıyla sunulur. Üçüncü taraf yayın ve hizmetlerin kullanım koşullarına uymak kullanıcının sorumluluğundadır.
