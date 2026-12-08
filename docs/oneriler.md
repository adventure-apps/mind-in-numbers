# Öneriler

8 Ara 2026 tarihli ilk değerlendirme. Bunlar **öneridir, karar değildir**; hiçbiri
henüz uygulanmadı. Karar verilen madde CLAUDE.md'nin "Bu uygulama" bölümüne tarihiyle
yazılır.

## 1. Yaş ve veri kuralı önce gelsin

Kullanıcılar 13–19 yaşında ve uygulama hassas veri topluyor: uyku, ruh hali, ekran
süresi. Kod yazmadan önce şunlara karar verilmeli:

- Hangi veri cihazda kalacak, hangisi sunucuya gidecek.
- 18 yaş altı için ebeveyn izni gerekecek mi (KVKK, GDPR, ABD'de COPPA).
- Mağaza yaş kategorisi ne olacak (Apple yaş derecelendirmesi, Google Families
  politikası).

Bu karar mağaza onayını da belirler.

## 2. Saat bağlantısı

İki platformda da mümkün:

- **iPhone:** Apple Health (HealthKit) üzerinden uyku, adım ve egzersiz verisi Apple
  Watch'tan okunur.
- **Android:** Health Connect üzerinden Wear OS, Fitbit ve Samsung saatlerinin verisi
  alınır.
- **Saat ekranı:** Mene-Mini ve günlük ilerleme saatte küçük bir gösterge olarak da
  gösterilebilir. Bu, briefteki Widget fikrinin saatteki hâli olur.
- **Kural:** Her izin için kullanıcıya gerekçe metni yazılır.

## 3. Ekran süresini kim ölçecek?

- **iPhone:** Ekran süresi verisi her uygulamaya açık değil; Apple'ın özel izni
  (Screen Time API, Family Controls) gerekir ve başvuru onayı zaman alır.
- **Android:** Kullanım istatistiği izniyle (Usage Access) okunur.

Başvuru erken yapılmalı. İzin gelmezse bu özellik ilk sürümde elle girişle başlar.

## 4. Müzik verisi

"Music Insights" için Spotify ya da Apple Music bağlantısı gerekir. İlk sürümde tek bir
servisle başlamak işi kolaylaştırır.

## 5. Sunucu

Şirketin `Ad-Venture-Games` sunucusu (1 GB bellek, 25 GB disk, Frankfurt) kayıt, giriş ve
haftalık plan için kullanılabilir. Ama:

- 1 GB bellek bir başlangıç için yeter, büyümeye yetmez.
- Gençlerin verisi tutulacaksa yedek, şifreleme ve veri silme isteği karşılanmalı.

Alternatif: giriş ve veritabanı için Firebase ya da Supabase, sunucu yalnız yan işler
için.

## 6. Tek Mene-Mini

Şu an üç farklı çizim var:

- Uygulamada 2D bulut (`assets/brand/mene-mini-2d.jpeg`).
- Sunumda 3D beyin (`assets/brand/mene-mini-3d.jpeg`).
- Logoda çizgi beyin (`assets/brand/logo.jpeg`).

Tek bir karakter seçilmeli. Mağaza ikonu ve reklamlar aynı karakteri göstermeli.

## 7. Mene-Mini sohbeti sınırlansın

Sohbet bir yapay zekâ ile yapılacaksa:

- Ruh sağlığı konularında uygulamanın ne söyleyip ne söylemeyeceği yazılı olmalı.
- Kriz anında bir yardım hattına yönlendirme olmalı.
- Konuşmalar veri olarak saklanmamalı.

## 8. Brief ile ekranlar arasındaki boşluklar

- Customize ve Widget henüz hiçbir prototip ekranında yok.
- Prototipteki kullanıcı adları tutarsız: Mercan, Alex, Luna, Riley.
