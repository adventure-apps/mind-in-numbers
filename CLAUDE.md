# CLAUDE.md

Bu dosya her Claude Code oturumunda otomatik okunur. İki bölümü var:

1. **Ortak kurallar** — adventure-apps organizasyonundaki bütün uygulamalarda aynı.
   Kaynağı `adventure-apps/app-sablonu` deposu. Burada değiştirme; şablonda PR ile
   değiştir, sonra uygulama depolarına taşı.
2. **Bu uygulama** — yalnız bu depoya özgü kararlar (dosyanın sonunda).

---

## 1. Ortak kurallar

### Organizasyon ve ekip
- Organizasyon: `adventure-apps` (GitHub, Team plan). Üyeler: Erman, Emrah, Caner.
- Her uygulama ayrı, özel bir depo. Yeni uygulama `app-sablonu` şablonundan açılır
  (GitHub'da "Use this template").

### Çalışma akışı
- `main`'e doğrudan gönderim kapalı (organizasyon kuralı, herkes için, istisna yok).
- Her iş yeni bir dalda: `ozellik/<kisa-ad>`, `duzeltme/<kisa-ad>`, `belge/<kisa-ad>`.
- Bitince PR aç. **Onay şartı yok**; üç kişiden herhangi biri birleştirebilir.
  Şart: CI (`Kontroller`) yeşil.
- Birleştirme yalnız "Squash and merge". Birleşen dal kendiliğinden silinir.
- Force-push ve `main` silme kapalı.
- PR şablonundaki kontrol listesi gerçekten doldurulur; işaretlenmeyen madde
  açıklanır.
- Başkasının açık PR'ının dalına haber vermeden commit atılmaz.

### Dil
- Kod yorumları, commit mesajları, PR başlığı ve açıklaması Türkçe.
- Kodda tanımlayıcılar (değişken, fonksiyon, dosya adı) İngilizce.
- Arayüz metinleri en az TR ve EN; ikisi aynı PR'da güncellenir.

### Varsayılan teknoloji
Proje farklı bir şey seçmediyse:
- React Native + **Expo**, **TypeScript** (strict).
- Derleme ve mağazaya gönderme: **EAS Build / EAS Submit**.
- Paket yöneticisi: npm (`package-lock.json` depoya girer).
- Test: Jest. Kritik mantık (kripto, hesaplama, ayrıştırma) birim testle gelir.
Farklı bir seçim yapıldıysa "Bu uygulama" bölümüne gerekçesiyle yazılır.

### Güvenlik — kural, tercih değil
- **Depoya girmez:** imza anahtarı (`.keystore`, `.jks`, `.p8`, `.p12`),
  provisioning profili, `.env`, mağaza şifresi, API anahtarı, servis hesabı JSON'u.
  CI bunları tarar ve kırmızı yanar. Gizli bilgi GitHub Actions secrets ya da EAS
  secrets'ta tutulur.
- Bir gizli bilgi yanlışlıkla gönderildiyse silmek yetmez: anahtar **iptal edilip
  yenilenir**, sonra ekibe haber verilir.
- Kullanıcıya ait hassas veri (parola, anahtar, kimlik bilgisi) cihazda iOS
  Keychain / Android Keystore'da tutulur; loglanmaz, hata raporuna girmez.
- Uygulama yalnız gerçekten kullandığı izni ister; her izin için kullanıcıya
  gösterilen gerekçe metni yazılır.
- Analitik, reklam ya da izleme kütüphanesi eklemek **ekip kararı**dır; eklendiyse
  mağaza gizlilik beyanı (App Store Privacy, Google Data safety) aynı PR'da
  güncellenir.
- Bağımlılık eklemeden önce: bakımı süren, yaygın kullanılan bir paket mi?
  Dependabot uyarıları açık; uyarı gelince düzeltme PR'ı açılır.

### Mağaza ve sürüm
- Apple Developer ve Google Play hesapları şirket adına; kişisel hesaptan
  yayın yapılmaz.
- Sürüm numarası `MAJOR.MINOR.PATCH`; derleme numarası her gönderimde artar
  (EAS `autoIncrement`).
- Yayından önce: iki platformda gerçek cihazda deneme, TR/EN metin kontrolü,
  gizlilik beyanı güncel mi.

### Claude Code ile çalışırken
- Varsayma, ölç: bir şeyin çalıştığını söylemeden önce komutu koştur, testi gör.
  "Yeşil" demeden önce hangi testin neyi sınadığını bil.
- `main`'e gönderim deneme; dal aç, PR aç.
- Gizli bilgiyi sohbete, koda, log'a, commit mesajına yazma.
- Ekran değişikliğini simülatörde gör; mümkünse ekran görüntüsünü PR'a ekle.
- Tekrar tekrar ısıran bir tuzak çözüldüyse ders bu dosyaya, ilgili bölüme yazılır
  (ortak ise şablona, uygulamaya özgüyse "Bu uygulama"ya).

---

## 2. Bu uygulama

- **Ne yapar:** 13–19 yaş gençler için kişisel iyi oluş uygulaması: günlük alışkanlık
  verisinden içgörü (Insights), görevler (Missions), XP, görevlerle büyüyen sanal arkadaş
  Mene-Mini, Mene-Mini ile sohbet, kişiselleştirme ve ana ekran widget'ı.
  Ayrıntı: [docs/brief.md](docs/brief.md).
- **Platformlar:** iOS / Android
- **Uygulama kimliği (bundle id / package):** henüz seçilmedi
- **Ortak kurallardan sapmalar ve gerekçesi:** yok
- **Önemli kararlar ve tarihleri:**
  - 8 Ara 2026: depo açıldı (Erman). Fikir ve görseller ekibindir (Menemen Team);
    `assets/` ve `docs/brief.md` **olduğu gibi** saklanır. Logoyu, Mene-Mini'yi ve
    prototip ekranlarını yeniden çizme, renk/oran değiştirme; yeni görsel gerekirse
    ekipten iste.
- **Kullanıcılar reşit değil (13–19):** sağlık ve davranış verisi toplanır. Hangi verinin
  cihazda kalacağı, ebeveyn izni ve mağaza yaş kategorisi (Apple Kids/Teen, Google
  Families) kod yazılmadan önce karar verilir ve buraya yazılır.
