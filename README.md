# Çift Panel Dosya ve Arşiv Gezgini

Türkçe, tek HTML dosyalı çift panelli dosya gezgini arayüzü.

## Özellikler

- İki panelde klasörleri listeleme ve arama
- ZIP, APK ve PPTX kapsayıcı içeriklerini görüntüleme
- Mobilde kısaltılan üst panel metinleri ve dokunmatik seçim ipucu
- Tarayıcı klasör seçimi ile Android WebView köprüsü desteği
- Android'de telefondaki başlatılabilir uygulamaları listeleme ve açma

## Çalıştırma

`index.html` dosyasını modern bir tarayıcıda açın. Yerel klasör erişimi için tarayıcının File System Access API desteği gerekebilir. Android klasör entegrasyonu Android WebView uygulama köprüsüne bağlıdır.

## Android APK

[Uygulama yöneticili güncel APK'yı indir](./CiftPanelDosyaGezgini-uygulama-yoneticili.apk). Paket kimliği `com.alihoca.dosyagezgini.manusfix` olduğundan özgün uygulamayla yan yana kurulabilir. APK; basılı tutarak yeniden adlandırma, başka uygulamayla açma, WPS ile düzenleme ve **Ekle → Telefondaki yüklü uygulamalar** menüsünden uygulamaları listeleyip başlatma özelliklerini içerir. Kurulum öncesinde Android'in istediği bilinmeyen uygulama yükleme iznini vermeniz gerekebilir.

APK'nın imza doğrulaması ve arşiv bütünlüğü derleme ortamında kontrol edilmiştir; fiziksel cihazda kurulum testi yapılmamıştır. Yüklü uygulama listesinin görünmesi için `QUERY_ALL_PACKAGES` izni kullanılır. Bu izin Google Play dağıtımında kısıtlıdır; doğrudan APK yüklemesi için hazırlanmıştır. Entegrasyon ayrıntıları için [ENTEGRASYON-REHBERI.md](./ENTEGRASYON-REHBERI.md) dosyasına bakın.
