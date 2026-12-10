# RTEÜ Endoskopi Kayıt Sistemi

**RTEÜ Tıp Fakültesi · Rize Eğitim ve Araştırma Hastanesi · Gastroenteroloji Bilim Dalı**

Üst ve alt gastrointestinal sistem (GİS) endoskopisi, kolonoskopi, rektoskopi/sigmoidoskopi, 24 saatlik pH/empedans izlemi ve motilite çalışmaları için yapılandırılmış kayıt ve raporlama uygulaması. Formlar, T.C. Sağlık Bakanlığı Sağlık Bilgi Sistemleri Genel Müdürlüğü'nün *Gastrointestinal Endoskopi ve Fonksiyon Testleri Yapılandırılmış Raporlama ve Klinik Kalite Uygulama Kılavuzu (2026)* şablonlarına göre hazırlanmıştır.

- **Çevrimdışı çalışır.** İlk açılıştan sonra internet bağlantısı gerekmez.
- **Kurulabilir.** Bilgisayara, tablete ve telefona uygulama olarak eklenebilir (PWA).
- **Veriler cihazda kalır.** Sunucu yoktur; kayıtlar tarayıcının yerel veritabanında (IndexedDB) saklanır.
- **PDF dışa aktarma.** Tek rapor, hasta dosyası, toplu rapor, işlem listesi ve kalite raporu PDF olarak alınabilir.

---

## İçerik

| Rapor şablonu | SUT kodları |
|---|---|
| Üst GİS endoskopisi | 701540, 701550, 701410, 701530, 701570, 701572, 701270, 701411, 701420, 701430 |
| Total kolonoskopi | 701450, 701460, 701270, 701411, 701420, 701430 |
| Rektoskopi / sigmoidoskopi | 701390, 701400, 701270, 701411, 701420, 701430 |
| 24 saatlik pH/empedans izlemi | 701250 |
| GİS motilite ve basınç çalışması | 701560 |

Kılavuzdaki her alan, seçenek listesi ve zorunluluk korunmuştur. Kurum içi eklemeler formda **"ek"** etiketiyle gösterilir:

- **Sedasyon/anestezi takibi:** ASA sınıfı, Mallampati, ilaç ve dozları, vital bulgular, sedasyon komplikasyonları, Aldrete skoru, işlem sonrası hasta durumu.
- **Klinik ekler:** CLO testi, varis derecesi ve kırmızı renk işareti, MNBI.
- **Patoloji takibi:** sonuç, adenom bilgisi ve hastaya bildirim tarihi.
- **Kalite göstergesi verisi:** dışlama nedenleri.

### Otomatik hesaplamalar ve uyarılar

- İşlem süresi; kolonoskopide çekuma ulaşma ve rektum bitiş saatlerinden geri çekilme süresi
- BBPS toplamı ve her segmentin ≥2 olma koşuluna göre hazırlık yeterliliği
- AET yorumu: PPİ dışında <%4 fizyolojik, >%6 patolojik, %4–6 sınırda
- Semptom indeksi (SI ≥%50) ve semptom ilişki olasılığı (SAP ≥%95) pozitifliği
- Üst GİS inceleme süresi <7 dk ve geri çekilme süresi <8 dk uyarıları
- Fotoğraf istasyonu tamlığı ve zorunlu alan tamlık yüzdesi

### Klinik kalite göstergeleri (kılavuz bölüm 7)

- Üst GİS'te ≥7 dk süren ve süresi belgelenmiş tam tanısal inceleme oranı (asgari %90, hedef %95)
- Kolonoskopide ortalama geri çekilme süresi (≥8 dk)
- Adenom saptama oranı (ADR)
- Ek göstergeler: çekum entübasyon oranı, yeterli bağırsak hazırlığı oranı, fotoğraf belgeleme tamlığı

Göstergeler endoskopist bazında da hesaplanır. Dışlama kuralları kılavuza göre uygulanır.

### Kullanım kolaylığı

- Dokunmatik ekran için büyük seçim düğmeleri
- "Tüm bölgeler normal" ve "Normal inceleme hızlı doldur" kısayolları
- Yapılandırılmış verilerden tek tıkla rapor metni taslağı
- Otomatik kayıt; kılavuza göre eksik alan listesi; onaydan sonra kilitlenen rapor
- Fotoğrafı doğrudan tablet veya telefon kamerasıyla çekip istasyona ekleme
- Kısaltmalar sözlüğü: her PDF'in sonuna o raporda geçen kısaltmalar otomatik eklenir

---

## GitHub'a yükleme ve yayımlama (GitHub Pages)

1. GitHub'da yeni bir depo açın (örn. `rteu-endoskopi`). Klinik veri içermediği için depo herkese açık da olabilir; uygulama hasta verisini hiçbir yere göndermez.
2. Bu klasörün içeriğini depoya yükleyin. Komut satırından:
   ```bash
   git remote add origin https://github.com/<kullanici>/rteu-endoskopi.git
   git push -u origin main
   ```
   Komut satırı yerine web arayüzünde **Add file › Upload files** ile tüm dosyaları sürükleyip bırakabilirsiniz.
3. Depoda **Settings › Pages** bölümüne girin: *Source: Deploy from a branch*, *Branch: main / (root)* seçip kaydedin.
4. Birkaç dakika içinde uygulama `https://<kullanici>.github.io/rteu-endoskopi/` adresinde yayında olur.

> Çevrimdışı çalışma ve "uygulama olarak yükleme" HTTPS üzerinden açıldığında etkinleşir. GitHub Pages bunu sağlar.

### Cihaza kurulum

| Cihaz | Adımlar |
|---|---|
| **Bilgisayar** (Chrome / Edge) | Adres çubuğundaki yükle simgesine ya da uygulamadaki **Uygulamayı yükle** düğmesine tıklayın. |
| **Android** (Chrome) | Menü › **Ana ekrana ekle / Uygulamayı yükle** |
| **iPhone / iPad** (Safari) | Paylaş › **Ana Ekrana Ekle** |

Kurulumdan sonra uygulama internetsiz açılır.

### Yerel olarak çalıştırma

```bash
python3 -m http.server 8080
# tarayıcıda: http://localhost:8080
```

`index.html` dosyası çift tıklanarak da açılabilir. Bu durumda çevrimdışı önbellek ve kurulum özelliği çalışmaz.

### Güncelleme yayımlama

Dosyaları değiştirdikten sonra `sw.js` içindeki `VERSION` değerini artırın (örn. `v1.0.1`). Kullanıcılar bir sonraki açılışta yeni sürümü alır.

---

## Veri güvenliği (KVKK)

- Hasta verileri yalnızca kullanılan cihazın tarayıcısında tutulur; uygulama ağ üzerinden veri göndermez.
- **Ayarlar › Tam yedek al** ile düzenli JSON yedeği alın. Yedek dosyası şifrelenmemiştir; kurumun güvenli depolama alanında saklayın.
- İsteğe bağlı **PIN kilidi** açılışta ve 10 dakika işlem yapılmadığında uygulamayı kilitler. PIN bir erişim kilididir; veriyi şifrelemez. Cihaz ekran kilidi ve disk şifrelemesi ayrıca kullanılmalıdır.
- Tarayıcı verilerinin silinmesi kayıtları da siler; yedek almadan tarayıcı verisi temizlenmemelidir.
- Birden fazla cihaz kullanılacaksa kayıtlar cihazlar arasında yedek dosyasıyla aktarılır. Otomatik eşitleme yoktur.

## Kurum logosu

Varsayılan logo uygulamaya özgü bir işarettir. Resmî kurum logosunu **Ayarlar › Kurum bilgileri ve logo** bölümünden yükleyebilirsiniz; yüklenen logo uygulama başlığında ve tüm PDF'lerde kullanılır. Hastane logosu için ikinci bir logo alanı da vardır.


> Bu, klasörsüz (telefondan yüklenebilir) pakettir: CSS ve JavaScript `index.html` içine gömülüdür. Üçüncü taraf bileşenler: jsPDF ve jsPDF-AutoTable (MIT), Open Sans yazı tipi (SIL OFL 1.1).
