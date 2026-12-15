# FootBattle web sitesi

FootBattle'ın tanıtım, destek, gizlilik politikası ve kullanım koşulları
sayfaları. Düz HTML/CSS; derleme gerekmez, GitHub Pages'te olduğu gibi çalışır.

| Dosya | Ne işe yarar | App Store Connect'te nereye |
|---|---|---|
| `index.html` | Tanıtım sayfası | Pazarlama URL'si (isteğe bağlı) |
| `destek.html` | SSS, hesap silme, abonelik iptali, iletişim | **Destek URL'si** (zorunlu) |
| `gizlilik.html` | Gizlilik politikası | **Gizlilik Politikası URL'si** (zorunlu) |
| `kosullar.html` | Kullanım koşulları (EULA) | Uygulama açıklamasında / Lisans Sözleşmesi |
| `app-ads.txt` | AdMob yayıncı doğrulaması | AdMob, geliştirici web sitesinin kökünde arar |
| `404.html` | Bulunamayan sayfa | — |

## GitHub Pages'e yükleme

1. GitHub'da **yeni bir depo** açın. Adı tam olarak
   **`KULLANICIADINIZ.github.io`** olsun (ör. `huseyincavus.github.io`).
   Bu önemli: `app-ads.txt` sitenin **kök adresinde** olmalı
   (`https://KULLANICIADINIZ.github.io/app-ads.txt`). Başka adlı bir depoda
   site `.../depo-adi/` altında açılır ve AdMob dosyayı bulamaz.
2. Bu klasörün **içindekileri** (klasörün kendisini değil) depoya yükleyin:
   "Add file → Upload files" ile sürükleyip bırakın ve "Commit changes" deyin.
   Gizli `.nojekyll` dosyası da yüklenmeli (Finder'da `Cmd + Shift + .`
   ile görünür olur).
3. Depoda **Settings → Pages** bölümünde *Source: Deploy from a branch*,
   *Branch: main*, klasör **/ (root)** seçip kaydedin.
4. Birkaç dakika sonra site `https://KULLANICIADINIZ.github.io` adresinde açılır.

## Yükledikten sonra

- **App Store Connect → Uygulama Bilgileri:** Gizlilik Politikası URL'si
  `https://KULLANICIADINIZ.github.io/gizlilik.html`, Destek URL'si
  `https://KULLANICIADINIZ.github.io/destek.html`.
- **App Store Connect → Uygulama sayfası:** "Pazarlama URL'si" olarak ana
  sayfayı; **geliştirici web sitesi** olarak da aynı kök adresi girin
  (AdMob `app-ads.txt`'yi buradan bulur).
- **AdMob → Uygulamalar → app-ads.txt:** Doğrulama 24 saate kadar sürebilir.
- **AdMob GDPR mesajı:** Gizlilik politikası adresi olarak
  `gizlilik.html` adresini kullanın.
- Uygulama App Store'a çıkınca `index.html`'deki "Çok yakında / App Store'da"
  düğmesinin `href="#indir"` değerini App Store bağlantısıyla değiştirin.

## Metinleri güncellemek

Gizlilik ve koşullar metni, uygulamadaki `lib/content/privacy_policy.dart` ve
`lib/content/terms_of_use.dart` dosyalarıyla aynıdır. Uygulamada metni
değiştirirseniz sitedeki sayfaları yeniden üretin; ikisi farklı kalmasın:

```
python3 tool/build_site.py . ~/Desktop/footbattle-site
```

(Komut uygulama klasöründe çalıştırılır; `index.html`, `destek.html`,
`gizlilik.html`, `kosullar.html` ve `404.html` yeniden yazılır.)
