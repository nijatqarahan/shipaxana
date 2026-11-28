ئائىلىدىكى رېتسىپلار — Android APK projesi

1) GitHub'da yeni bir (özel) depo oluşturun ve bu klasörün TÜM içeriğini yükleyin (.github klasörü dahil).
2) Depoda Actions sekmesi -> "Build APK" -> Run workflow (push'ta otomatik de çalışır).
3) İş bitince (yaklaşık 3-5 dk) çalışmanın sayfasının altındaki "shipaxa-apk" dosyasını indirin, içinden app-debug.apk çıkar.
4) APK'yı telefona atıp açın ("bilinmeyen kaynaklara izin" gerekebilir).

Alternatif: Android Studio ile klasörü açıp Build > Build APK.
Not: uygulamanın içeriği app/src/main/assets/index.html dosyasıdır; güncelleyince yalnızca bu dosyayı değiştirin.
