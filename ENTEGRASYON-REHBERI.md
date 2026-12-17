# Çift Panel Dosya Gezgini: Android entegrasyon rehberi

Bu rehber, HTML arayüzündeki uzun basarak yeniden adlandırma ve “WPS / Başka uygulamayla aç” akışlarını Android WebView köprüsüne bağlar. Güncel tam arayüz kaynağı depodaki [`index.html`](./index.html) dosyasıdır. Kotlin köprüsü, HTML JavaScript çağrılarının Android’in Storage Access Framework (SAF) belge URI’larına erişmesini sağlar.

## Akışların özeti

- Dosya satırına yaklaşık 600 ms basılı tutmak `openRenameDialog(p, item)` penceresini açar.
- Android klasöründeki bir öğe yeniden adlandırılırken JavaScript `AndroidBridge.renameDocument(uri, newName)` çağırır.
- Bir öğe seçildikten sonra **Ekle → WPS / Başka uygulamayla aç** seçeneği `AndroidBridge.openWithExternalApp(uri, mimeType)` çağırır.
- Arşiv içindeki öğeler ve içe alınan salt okunur klasörler yeniden adlandırılamaz.
- Harici uygulama eylemi yalnızca `androidfs` kipinde ve Kotlin köprüsü mevcutken çalışır.

## 1. HTML tarafındaki uzun basma davranışı

`renderItems(p)` fonksiyonunda her `row` oluşturulduktan sonra aşağıdaki olayları bağlayın. Güncel depodaki `index.html` bu kodu zaten içerir.

```javascript
let pressTimer = null;
let longPressed = false;

const cancelLongPress = () => {
  clearTimeout(pressTimer);
  pressTimer = null;
};

row.addEventListener('pointerdown', () => {
  longPressed = false;
  cancelLongPress();
  pressTimer = setTimeout(() => {
    longPressed = true;
    openRenameDialog(p, item);
  }, 600);
});
row.addEventListener('pointerup', cancelLongPress);
row.addEventListener('pointerleave', cancelLongPress);
row.addEventListener('pointercancel', cancelLongPress);
row.addEventListener('contextmenu', event => {
  event.preventDefault();
  cancelLongPress();
  longPressed = true;
  openRenameDialog(p, item);
});
row.addEventListener('click', event => {
  if (longPressed) {
    event.preventDefault();
    event.stopPropagation();
    longPressed = false;
    return;
  }
  onItemClick(p, item, event);
});
```

`contextmenu` desteği bazı Android WebView sürümlerinde zamanlayıcıdan önce tetiklenebilir. `cancelLongPress()` aynı satır için ikinci bir zamanlayıcı açılmasını engeller. `click` koruması, uzun basma sonrasında gelen tıklamanın öğeyi ayrıca açmasını önler.

## 2. HTML tarafındaki yeniden adlandırma penceresi

Aşağıdaki fonksiyon, örnek verideki adı günceller; tarayıcı klasörlerinde File System Access API’yi kullanır; Android klasörlerinde Kotlin köprüsüne başvurur. Depodaki güncel `index.html` içinde daha fazla doğrulama ve hata bildirimiyle yer alır.

```javascript
function openRenameDialog(p, item) {
  if (p.mode === 'archive' || p.mode === 'tree') {
    setNotice('Bu panel salt okunur; ad değiştirilemez.', 'warn');
    return;
  }

  openDialog(
    'Ad Değiştir',
    `<p>Yeni dosya veya klasör adını gir (uzantıyı silme):</p>
     <input id="renameInput" type="text" value="${escapeHtml(item.name)}">`,
    [
      { label: 'Vazgeç', fn: closeDialog },
      {
        label: 'Kaydet',
        primary: true,
        fn: async () => {
          const newName = $('renameInput').value.trim();
          if (!newName) return setNotice('Ad boş olamaz.', 'warn');
          if (newName === item.name) {
            closeDialog();
            return;
          }

          try {
            if (p.mode === 'sample') {
              const parent = p.sampleStack.at(-1);
              if (parent.children.some(x => x.id !== item.id && x.name === newName)) {
                throw new Error('Bu adla başka bir öğe var.');
              }
              const target = parent.children.find(x => x.id === item.id);
              if (target) target.name = newName;
            } else if (p.mode === 'fs') {
              await ensurePermission(currentHandle(p));
              if (item.handle.move) {
                await item.handle.move(newName);
              } else {
                const file = await item.handle.getFile();
                await writeBlob(currentHandle(p), newName, file);
                await currentHandle(p).removeEntry(item.name);
              }
            } else if (p.mode === 'androidfs') {
              if (!window.AndroidBridge?.renameDocument) {
                throw new Error('Bu uygulama sürümünde Android yeniden adlandırma köprüsü yok.');
              }
              const ok = AndroidBridge.renameDocument(item.uri, newName);
              if (!ok) throw new Error('Telefon öğesi yeniden adlandırılamadı.');
            } else {
              throw new Error('Bu panelde yeniden adlandırma desteklenmiyor.');
            }

            closeDialog();
            renderPanel(p);
            setNotice(`Yeni ad kaydedildi: ${newName}`, 'ok');
          } catch (error) {
            setNotice(error.message || 'Ad değiştirilemedi.', 'error');
          }
        }
      }
    ]
  );

  setTimeout(() => {
    const input = $('renameInput');
    if (input) {
      input.focus();
      input.select();
    }
  }, 50);
}
```

Güncel uygulamadaki sürüm aynı zamanda boş/geçersiz adları ve yinelenen adları denetler. Web File System API’de dosya adı değişimi taşıma ile, klasör adı değişimi destek varsa `move()` ile yapılır.

## 3. “Aç” ve “Düzenle” menü seçenekleri

`showPopover()` içindeki seçenek dizisine şu satırı ekleyin. Her satırın sonunda virgül olmalıdır; son satırda da JavaScript biçimi için virgül kullanılabilir.

```javascript
const options = [
  ['folderPlus', 'Yeni klasör oluştur', () => newFolder(p)],
  ['file', 'Dosya(lar) seç', () => openFileInput(p)],
  ['archive', 'ZIP / PPTX / APK aç', () => openArchiveInput(p)],
  ['folder', 'Bu panel için klasör seç', () => chooseDirectory(p)],
  ['open', 'WPS / Başka uygulamayla aç', () => openExternal(p, 'view')],
  ['file', 'WPS ile düzenle', () => openExternal(p, 'edit')]
];
```

`icons` nesnesinde `open` simgesi tanımlı olmalıdır. Mevcut gezginde `icons.open` zaten mevcut.

İşlev, etkin panelde seçili ilk öğeyi Android’e iletir. `view` modu `ACTION_VIEW`, `edit` modu `ACTION_EDIT` çağrısı yapar. Çoklu seçim varsa yalnızca ilk seçili öğe gönderilir. Klasörler düzenleme kipinde desteklenmez.

```javascript
function openExternal(p, mode = 'view') {
  const selected = p.items.filter(item => p.selected.has(item.id));
  if (!selected.length) {
    setNotice('Önce açmak istediğin dosya veya klasörü seç.', 'warn');
    return;
  }

  const item = selected[0];
  const method = mode === 'edit' ? 'editWithExternalApp' : 'openWithExternalApp';
  if (p.mode !== 'androidfs' || !window.AndroidBridge?.[method]) {
    setNotice(
      'Harici uygulamayla açma yalnızca AndroidBridge içeren uygulamada çalışır.',
      'warn'
    );
    return;
  }

  if (mode === 'edit' && item.kind === 'dir') {
    setNotice('Klasörler düzenleme uygulamasında açılamaz.', 'warn');
    return;
  }

  const mimeType = item.kind === 'dir'
    ? 'vnd.android.document/directory'
    : (item.mimeType || '*/*');

  try {
    const opened = AndroidBridge[method](item.uri, mimeType);
    if (!opened) {
      setNotice(mode === 'edit'
        ? 'Bu dosyayı düzenleyebilecek bir uygulama bulunamadı.'
        : 'Bu öğeyi açabilecek bir uygulama bulunamadı.', 'error');
    }
  } catch (error) {
    setNotice(error.message || (mode === 'edit'
      ? 'Düzenleme uygulaması açılamadı.'
      : 'Harici uygulama açılamadı.'), 'error');
  }
}
```

Dosya satırına önce bir kez dokunarak seçin. Sonra **Ekle → WPS / Başka uygulamayla aç** ile görüntüleme, **Ekle → WPS ile düzenle** ile düzenleme akışını başlatın. Android’de `mimeType` bilinmiyorsa `*/*` gönderilir; sistem uygulama seçiciyi gösterir.

## 4. Kotlin WebView köprüsü

Aşağıdaki üç metodu mevcut `AndroidBridge` sınıfına ekleyin. Örnek, sınıfta `context: Context` özelliğinin bulunduğunu varsayar. `@JavascriptInterface` metotları için `android.webkit.JavascriptInterface` import’u gereklidir.

```kotlin
import android.content.Context
import android.content.Intent
import android.net.Uri
import android.webkit.JavascriptInterface
import androidx.documentfile.provider.DocumentFile

class AndroidBridge(private val context: Context) {

    @JavascriptInterface
    fun renameDocument(uriString: String, newName: String): Boolean {
        if (newName.isBlank() || newName == "." || newName == ".." ||
            newName.contains('/') || newName.contains('\\')) {
            return false
        }

        return try {
            val uri = Uri.parse(uriString)
            val document = DocumentFile.fromSingleUri(context, uri)
            document?.renameTo(newName) == true
        } catch (_: Exception) {
            false
        }
    }

    @JavascriptInterface
    fun openWithExternalApp(uriString: String, mimeType: String?): Boolean {
        return try {
            val uri = Uri.parse(uriString)
            val viewIntent = Intent(Intent.ACTION_VIEW).apply {
                setDataAndType(uri, mimeType?.takeIf { it.isNotBlank() } ?: "*/*")
                addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
                addFlags(Intent.FLAG_GRANT_WRITE_URI_PERMISSION)
                addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            }
            val chooser = Intent.createChooser(viewIntent, "Şununla aç...").apply {
                addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            }
            context.startActivity(chooser)
            true
        } catch (_: Exception) {
            false
        }
    }

    @JavascriptInterface
    fun editWithExternalApp(uriString: String, mimeType: String?): Boolean {
        return try {
            val uri = Uri.parse(uriString)
            val editIntent = Intent(Intent.ACTION_EDIT).apply {
                setDataAndType(uri, mimeType?.takeIf { it.isNotBlank() } ?: "*/*")
                addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
                addFlags(Intent.FLAG_GRANT_WRITE_URI_PERMISSION)
                addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            }
            val chooser = Intent.createChooser(editIntent, "Düzenlemek için aç...").apply {
                addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
            }
            context.startActivity(chooser)
            true
        } catch (_: Exception) {
            false
        }
    }
}
```

Projede AndroidX DocumentFile bağımlılığı yoksa `app/build.gradle` veya `app/build.gradle.kts` içine ekleyin:

```gradle
implementation("androidx.documentfile:documentfile:1.0.1")
```

Bu bağımlılığı kullanan projede AndroidX etkin olmalıdır. `DocumentFile.fromSingleUri()` belge sağlayıcısının yeniden adlandırmayı desteklemesine bağlıdır. Bazı sağlayıcılar işlemi reddedebilir; bu durumda metot `false` döndürür.

### WebView’e köprüyü bağlama

Köprüyü WebView kurulurken yalnızca güvenilir yerel uygulama içeriğine açın. Mevcut uygulamada nesne adı JavaScript’te kullanılan `AndroidBridge` ile aynı olmalıdır.

```kotlin
val bridge = AndroidBridge(this)
webView.settings.javaScriptEnabled = true
webView.addJavascriptInterface(bridge, "AndroidBridge")
```

`AndroidBridge` nesnesini güvenilmeyen web sayfalarına açık bir WebView’e bağlamayın. JavaScript arayüzü native kod çalıştırabildiği için WebView’in yalnızca uygulamanın paketlenmiş `index.html` dosyasını yüklediğinden emin olun.

## 5. SAF URI izinleri ve Android klasör seçimi

`renameDocument` ile `openWithExternalApp` metotları, Android klasör seçicisinden gelen `content://` URI’larını bekler. Klasör seçimi sırasında uygulama URI okuma/yazma izinlerini saklamalıdır. Ağaç URI’si alındığında kalıcı izni saklayan örnek:

```kotlin
val flags = resultIntent.flags and
    (Intent.FLAG_GRANT_READ_URI_PERMISSION or Intent.FLAG_GRANT_WRITE_URI_PERMISSION)
contentResolver.takePersistableUriPermission(treeUri, flags)
```

Seçici, kalıcı izin desteği sunan `ACTION_OPEN_DOCUMENT_TREE` akışıyla açılmalıdır. Alt öğelerin URI’ları listeleme köprisi tarafından üretildiğinde, JSON içinde HTML’e `uri` olarak gönderilmelidir. Kotlin tarafındaki `listDirectory`, `readFileBase64` ve `renameDocument` aynı URI biçimini kullanmalıdır.

Dış uygulamayla açma ve düzenleme için öğenin URI’si `file://` değil, sağlayıcının `content://` URI’si olmalıdır. Alıcı uygulamaya okuma izni `FLAG_GRANT_READ_URI_PERMISSION` ile verilir. Düzenleme için ayrıca yazma izni gerekir. Sağlayıcı yazma iznini vermemişse uygulama dosyayı salt okunur açabilir veya işlemi reddedebilir.

## 6. Birleştirme ve APK derleme adımları

1. Güncel [`index.html`](./index.html) dosyasını Android projesinin WebView asset dizinine kopyalayın. Tipik yol `app/src/main/assets/index.html` olur.
2. `openExternal(p, mode)` ve iki menü seçeneğinin HTML’de yer aldığını doğrulayın.
3. Üç `@JavascriptInterface` metodunu WebView’e bağlanan `AndroidBridge` sınıfına ekleyin.
4. `androidx.documentfile:documentfile` bağımlılığını ve AndroidX ayarlarını kontrol edin.
5. Uygulamayı Android Studio’dan derleyip kendi uygulama anahtarınızla imzalayın. Mevcut uygulama üzerine güncelleme kuracaksanız aynı application ID ve aynı imza anahtarı gerekir.
6. APK’yı kurup gerçek bir Android klasöründe yeniden adlandırma, görüntüleme ve düzenleme işlemlerini deneyin.

Bu çalışma alanında yalnızca APK dosyası ve HTML asset’i bulunuyor. Kotlin kaynaklı Android Studio projesi yok; bu yüzden burada yapılan HTML değişiklikleri tek başına Kotlin köprüsünü APK’ya eklemez. Köprü metotlarını APK’ya dahil etmek için asıl Android projesinde derleme gerekir.

## 7. Test kontrol listesi

- Örnek panelde bir dosyaya uzun basınca ad değiştirme penceresi açılır.
- Örnek öğe yeniden adlandırılınca listede yeni ad görünür.
- Arşiv içeriğinde uzun basınca salt okunur uyarısı çıkar.
- Android klasöründe uzun basma sonrası `renameDocument` çağrılır ve liste yenilenir.
- Dosya seçildikten sonra menüde **WPS / Başka uygulamayla aç** görünür.
- Android’de uyumlu uygulama varsa `ACTION_VIEW` veya `ACTION_EDIT` seçicisi açılır.
- Düzenleme uygulamasının yazma izni yoksa işlem salt okunur kalabilir veya hata verebilir.
- MIME tipi bulunmayan dosyalarda `*/*` kullanılır.
- Geçersiz URI, desteklenmeyen sağlayıcı veya eşleşen uygulama yoksa arayüz hata mesajı gösterir.


## 8. Yüklü uygulamalar / temel uygulama yöneticisi

**Ekle → Telefondaki yüklü uygulamalar** menüsü, Android tarafında başlatılabilir (launcher etkinliği olan) uygulamaları ad ve paket kimliğiyle listeler. Listedeki **Aç** düğmesi seçilen uygulamayı başlatır. Bu, MT Manager benzeri temel uygulama listeleme/başlatma akışıdır; MT Manager'ın tüm özelliklerini (APK yeniden derleme, imzalama, root erişimi vb.) sağlamaz.

Android 11+ paket görünürlüğü filtresini aşmak için APK manifestinde uygulama düğümünden önce şu izin bulunmalıdır:

```xml
<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />
```

Bu normal manifest iznidir; kurulumda çalışma zamanı onayı açılmaz. Google Play dağıtımı için `QUERY_ALL_PACKAGES` kullanımı politika kapsamında kısıtlıdır; APK doğrudan yükleme için kullanılabilir. Uygulama sadece başlatılabilir uygulamaları döndürür; paket adı ve görünen uygulama adını içerir.

WebView köprüsüne eklenmesi gereken JavaScript arayüzü metotları:

```kotlin
@JavascriptInterface
fun listInstalledApps(): String // JSON: [{"label":"...","packageName":"..."}]

@JavascriptInterface
fun launchInstalledApp(packageName: String): Boolean
```

Depodaki HTML, JSON listesini güvenli biçimde metne dönüştürüp gösterir; uygulama adları/paket kimlikleri HTML olarak çalıştırılmaz. Android köprüsü olmayan tarayıcı sürümünde bu menü öğesi destek uyarısı verir.
