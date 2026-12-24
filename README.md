# CineFlow — Android Film Uygulaması (Kotlin + Jetpack Compose)

Netflix tarzı koyu temaya, kategori filtrelerine ve seçilebilir kaynak/site yapısına sahip Android proje iskeleti.

## Özellikler
- **Netflix Teması**: Koyu arka plan (`#0D0D0D`), kırmızı vurgu (`#E50914`), büyük hero afiş ve yatay film karuselleri.
- **Kategoriler**: Tümü, Bilim Kurgu, Aksiyon, Gerilim, Dram ve Gizem filtreleri.
- **Seçilebilir Kaynaklar / Siteler**: `Kaynaklar` sekmesinden Netflix, Prime Video, MUBI, YouTube gibi platformları açıp kapatabilir veya kendi özel `https://` kaynağını ekleyebilirsin.
- **Oynatıcı & Kaynak Değiştirici**: `PlayerScreen`, seçilen kaynağın URL'sini gömülü WebView ile açar ve alt kısımdan tek dokunuşla kaynak değiştirmeni sağlar.
- **Listem**: Beğendiğin filmleri izleme listene ekleyip çıkarabilirsin.

## Android Studio'da Açma ve APK Oluşturma
1. `CineFlow_Android.zip` dosyasını bir klasöre çıkart.
2. **Android Studio**'yu aç → **Open** seçeneği ile `CineFlow_Android` klasörünü seç.
3. Gradle senkronizasyonunun tamamlanmasını bekle (internet bağlantısı gerekir).
4. Bir Android emülatörü veya USB ile bağlı Android telefonu seçip **Run ▶** tuşuna bas.
5. APK almak için: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.

## Bilgisayarsız / Kurulumsuz APK Oluşturma (GitHub Actions)
Bu proje içinde hazır `.github/workflows/build-apk.yml` dosyası bulunur:
1. GitHub'da yeni ve boş bir depo (repository) oluştur.
2. `CineFlow_Android` klasöründeki **tüm dosya ve klasörleri** (`.github` klasörü dahil) depoya yükle.
3. Depoda **Actions** sekmesine gir → **Build Android APK** iş akışının tamamlanmasını bekle (yaklaşık 2–3 dakika).
4. Tamamlanan çalışmanın en altındaki **Artifacts → CineFlow-debug-apk** bağlantısına tıklayıp `app-debug.apk` dosyasını indir ve Android telefonuna kur.
