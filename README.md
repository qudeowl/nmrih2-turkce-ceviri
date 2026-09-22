# No More Room in Hell 2 Türkçe Çeviri

No More Room in Hell 2 için hayran yapımı Türkçe çeviri. Oyuna **yeni bir dil
ekler**, hiçbir orijinal oyun dosyasını değiştirmez.

| | |
|---|---|
| Çeviri sürümü | v1.1 |
| Oyun sürümü | 1.1.0.0 (CL 496569) |
| Kapsam | 3768 satır |
| Hazırlayan | Qude |

## İndirme

**[Son sürümü indir](../../releases/latest)**

ZIP'in içinde yalnızca şunlar var:

| Dosya | Ne işe yarar |
|---|---|
| `NMRiH2-Windows_P.pak` | Türkçe dil dosyası |
| `NMRiH2-Windows_P.utoc`, `.ucas` | Oyunun `.pak` dosyasını yükleyebilmesi için yanında durması gereken iki küçük dosya |

ZIP'te **çalıştırılabilir dosya yoktur** (.exe, .dll, .bat vb.). Her sürümün
SHA256 değeri Releases sayfasında yazar.

Çeviriyi yalnızca bu sayfadan indir. Başka yerlere yüklenmiş kopyaların
içeriğini garanti edemem.

## Kurulum

1. Steam → Kütüphane → No More Room in Hell 2 → sağ tık → Yönet →
   **Yerel dosyalara göz at**
2. `NMRiH2\Content\Paks` klasörüne gir
3. ZIP içindeki **üç dosyayı** oraya kopyala:

```
NMRiH2-Windows_P.pak
NMRiH2-Windows_P.utoc
NMRiH2-Windows_P.ucas
```

4. Oyunu aç: **Seçenekler → Genel → Dil → Türkçe → Değişiklikleri Uygula**

> **Üç dosya da gerekli.** Sadece `.pak` dosyasını kopyalarsan oyun çeviriyi
> hiç yüklemez.

## Kaldırma

Oyun içinden dili tekrar English yap, sonra `Paks` klasöründen o üç dosyayı
sil. Başka hiçbir şey değişmediği için geriye iz kalmaz.

## Bilinmesi gerekenler

* **Oyun güncellemelerinden sonra** çeviriyi tekrar kopyalaman gerekebilir.
  Güncellemeyle gelen yeni metinler, çeviri güncellenene kadar İngilizce görünür.

* **Easy Anti-Cheat:** Çeviri multiplayer'da test edildi, EAC sorun
  çıkarmadı. Hiçbir oyun dosyasını değiştirmez ve oyun mantığına dokunmaz,
  sadece bir dil dosyası ekler. Yapımcının mod politikası bilinmediği
  için yine de garanti verilemez.

* **İngilizce kalan yerler:**
  * Ana menüdeki haber paneli (metin oyunda değil, sunucudan geliyor)
  * Özel isimler: karakter çağrı adları, harita adları (Broadway,
    Raven Rock), silah modelleri
  * Oyunun dil dosyalarında karşılığı olmayan iki satır
    (`Synthesize Sample`, `Needs Heavy Planks`). Bunlar resmi dillerde de
    İngilizce görünüyor.

## Çeviri çökmeye sebep olur mu?

Hayır. Çeviri yalnızca metin içerir: kod, shader veya grafik verisi yoktur.

Çökme yaşıyorsan `%LOCALAPPDATA%\NMRiH2\Saved\Crashes` altındaki en yeni
klasörde `CrashContext.runtime-xml` dosyasını aç ve `CrashType` satırına bak.
**`GPUCrash`** yazıyorsa ekran kartı kaynaklıdır:

1. `%LOCALAPPDATA%\NMRiH2\Saved\NMRiH2_PCD3D_SM6.upipelinecache` dosyasını
   sil, oyun yenisini oluşturur
2. Frame Generation (DLSS / FSR / XeSS) açıksa kapat
3. Ekran kartı sürücünü güncelle

Kendin test etmek için o üç dosyayı `Paks` klasöründen çıkarıp aynı yerde
tekrar dene. Çökme devam ediyorsa çeviriyle ilgisi yoktur.

## Hata bildirimi

Yanlış ya da eksik bir çeviri gördüysen **[Issues](../../issues)** sayfasından
bildir. Ekran görüntüsü ve İngilizcesi yeterli.

## Koşullar

Bu bir hayran çalışmasıdır. Torn Banner Studios ile bir bağı, onayı veya
desteği yoktur. Oyun metinlerinin hakları Torn Banner Studios'a aittir.

Çeviri ücretsizdir, satılamaz ve ticari amaçla kullanılamaz. Paylaşmak
istersen dosyayı başka yere yüklemek yerine bu sayfanın bağlantısını ver.
Hak sahibi isterse çeviri yayından kaldırılır.
