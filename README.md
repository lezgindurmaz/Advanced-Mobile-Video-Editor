# Advanced Mobile Video Editor

Bu proje, Android platformu için Kotlin ve Jetpack Compose ile geliştirilmiş bir video düzenleyici uygulamasıdır.

> **Kaynak kodunun yeri:** Varsayılan `main` dalında yalnızca bu README bulunuyor. Uygulama kaynakları iki ayrı `production-ready` adlı dalda mevcut. Son commit tarihi, dosya sayısı ve Gradle wrapper bakımından daha güncel görünen aday [devin/1782449658-production-ready](https://github.com/lezgindurmaz/CINEFX-Video-Editor/tree/devin/1782449658-production-ready) dalıdır; diğer aday [devin/1782449605-production-ready](https://github.com/lezgindurmaz/CINEFX-Video-Editor/tree/devin/1782449605-production-ready). Hangi dalın kanonik olacağı seçilmedi ve varsayılan dal değiştirilmedi. Derleme doğrulanmadı.

## Özellikler

- Müzik kırpma
- Metin döndürme ve biçimlendirme
- Birden fazla videoyu geçişlerle birleştirme
- SRT altyazı desteği
- Kapanış görseli (outro) ekleme

## Teknik bilgiler

- **Dil:** Kotlin
- **Arayüz:** Jetpack Compose
- **Video işleme:** Media3 Transformer API
- **Minimum Android sürümü:** Android 7.0 (API 24)

## Derleme

Önce kaynak kodu bulunan dallardan birini seçin. `devin/1782449658-production-ready` dalında Gradle wrapper bulunuyor; bu dalı yerel kopyaya aldıktan sonra depo kökünde `./gradlew assembleDebug` komutu denenebilir. Bu derleme burada çalıştırılmadı.

## Sürümler

Son yayımlanan etiket [v1.6.0](https://github.com/lezgindurmaz/CINEFX-Video-Editor/releases/tag/v1.6.0); release'e indirilebilir dosya eklenmemiş. Kaynak kodu varsayılan dalda değil, iki farklı aday dalda olduğundan bu etiketin hangi kaynak durumunu temsil ettiği doğrulanmadı.

## Lisans

Ana dalda ve incelenen iki kaynak dalında lisans dosyası bulunamadı. Kodun kullanım koşulları belirtilmemiş; README’deki eski “ticari amaçlı” ifadesi lisans izni olarak yorumlanmamalıdır.
