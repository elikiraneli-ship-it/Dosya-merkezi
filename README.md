# Çift Panel Dosya ve Arşiv Gezgini

Türkçe, tek HTML dosyalı çift panelli dosya gezgini arayüzü.

## Özellikler

- İki panelde klasörleri listeleme ve arama
- ZIP, APK ve PPTX kapsayıcı içeriklerini görüntüleme
- Mobilde kısaltılan üst panel metinleri ve dokunmatik seçim ipucu
- Tarayıcı klasör seçimi ile Android WebView köprüsü desteği

## Çalıştırma

`index.html` dosyasını modern bir tarayıcıda açın. Yerel klasör erişimi için tarayıcının File System Access API desteği gerekebilir. Android klasör entegrasyonu Android WebView uygulama köprüsüne bağlıdır.

## Android APK

[Düzeltilmiş APK dosyasını indir](./CiftPanelDosyaGezgini-hepsi-duzeltilmis-v2.apk). Paket kimliği `com.alihoca.dosyagezgini.manusfix` olduğundan özgün uygulamayla yan yana kurulabilir. APK; basılı tutarak yeniden adlandırma, başka uygulamayla açma ve WPS ile düzenleme köprülerini içerir. Kurulum öncesinde Android'in istediği bilinmeyen uygulama yükleme iznini vermeniz gerekebilir.

APK'nın imza doğrulaması ve arşiv bütünlüğü derleme ortamında kontrol edilmiştir; fiziksel cihazda kurulum testi yapılmamıştır. Entegrasyon ayrıntıları için [ENTEGRASYON-REHBERI.md](./ENTEGRASYON-REHBERI.md) dosyasına bakın.
