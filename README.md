# <Uygulama adı>

<Bir cümle: uygulama ne işe yarar, kim için.>

## Durum
<Konsept / geliştirme / test / yayında> · Platformlar: iOS, Android

## Çalıştırma
```bash
npm ci
npx expo start
```
iOS simülatörü için `i`, Android emülatörü için `a`.

## Test
```bash
npm test
```

## Yapı
| Klasör | İçerik |
|---|---|
| `app/` | Ekranlar |
| `src/` | Mantık, servisler |
| `docs/` | Konsept ve kararlar |

## Yayın
EAS Build ile derlenir, EAS Submit ile mağazaya gönderilir. Gizli bilgiler EAS
secrets'ta. Ayrıntı: [CLAUDE.md](CLAUDE.md) → "Mağaza ve sürüm".

## Katkı
`main`'e doğrudan gönderim yok: dal aç, PR aç, CI yeşilse birleştir (onay şartı yok).
Kurallar: [CLAUDE.md](CLAUDE.md).
