# Mind in Numbers

13–19 yaş arasındaki gençlerin günlük alışkanlıklarından (uyku, ekran süresi, fiziksel
aktivite, sosyal etkileşim, müzik) kişisel içgörü çıkaran ve küçük görevlerle daha
sağlıklı rutinler kurmalarına yardım eden iyi oluş uygulaması.

**From Data Points to Turning Points.**

## Tıklanabilir prototip

Telefonda dene: **https://adventure-apps.github.io/mind-in-numbers/app/**

<img src="assets/prototip-qr.png" alt="Prototipi telefonda açan QR kod" width="220">

Kodu telefon kamerasıyla okut, prototip açılır. Ana ekrana eklenirse uygulama gibi
tam ekran çalışır.

## Durum
Konsept · Platformlar: iOS, Android · Ekip: Menemen Team

## Proje fikri ve tasarım
Fikir ve görseller ekibin kendi çalışmasıdır; bu depoda **olduğu gibi** saklanır,
değiştirilmez.

| Dosya | Ne |
|---|---|
| [docs/brief.md](docs/brief.md) | Uygulama briefi (özellikler, görsel kimlik, hedef) |
| [docs/oneriler.md](docs/oneriler.md) | İlk değerlendirme önerileri (karar değil) |
| [assets/brand/logo.jpeg](assets/brand/logo.jpeg) | Mind in Numbers logosu |
| [assets/brand/mene-mini-2d.jpeg](assets/brand/mene-mini-2d.jpeg) | Mene-Mini, uygulama içi çizim |
| [assets/brand/mene-mini-3d.jpeg](assets/brand/mene-mini-3d.jpeg) | Mene-Mini, 3D çizim |
| [assets/prototype/](assets/prototype/) | Prototip ekranları ve ekran kaydı |

Sunum (Canva): https://canva.link/cgy4ngrxn3t7fof

## Çalıştırma
Henüz uygulama kodu yok. Kod geldiğinde (varsayılan Expo + TypeScript):
```bash
npm ci
npx expo start
```

## Test
```bash
npm test
```

## Yapı
| Klasör | İçerik |
|---|---|
| `app/` | Ekranlar (gelecek) |
| `src/` | Mantık, servisler (gelecek) |
| `assets/` | Logo, Mene-Mini, prototip görselleri |
| `docs/` | Brief, konsept ve kararlar |

## Yayın
EAS Build ile derlenir, EAS Submit ile mağazaya gönderilir. Gizli bilgiler EAS
secrets'ta. Ayrıntı: [CLAUDE.md](CLAUDE.md) → "Mağaza ve sürüm".

## Katkı
`main`'e doğrudan gönderim yok: dal aç, PR aç, CI yeşilse birleştir (onay şartı yok).
Kurallar: [CLAUDE.md](CLAUDE.md).
