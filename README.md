# Doğruluk mu Cesaret mi

Arkadaşlarla otururken telefondan açıp oynamak için yaptığım küçük bir oyun. Daha önce ASP.NET ile yazdığım bir projenin parçasıydı, onu tek bir HTML dosyasına çevirdim ki GitHub Pages'te kolayca yayınlayabileyim ve kimse bir şey kurmak zorunda kalmasın.

Linke giriyorsun, kartı çekiyorsun, o kadar.

## Nasıl oynanıyor

Telefonu ortaya koyun, sıra kimdeyse kartı çeksin.

- Kartı **sola** çekersen **Doğruluk** sorusu gelir
- Kartı **sağa** çekersen **Cesaret** sorusu gelir

Kaydırmayla uğraşmak istemeyen için altta iki buton da var. Bilgisayardan açarsan klavyedeki sol ve sağ ok tuşları da aynı işi yapıyor.

## Neler var

- **Kart kaydırma:** Kartı tutup sürükleyince hangi tarafa gittiğini rengiyle belli ediyor, bırakınca yeni soru geliyor. Telefon destekliyorsa hafif titreşim de veriyor.
- **Kategoriler:** Aşk, Arkadaşlar, Zeka gibi kategoriler var, istediğini ekleyebiliyorsun. Oyun sırasında sağ üstteki ayar düğmesinden hangi kategorilerden soru geleceğini seçebiliyorsun.
- **Aynı soru hemen tekrar gelmiyor:** O türdeki bütün sorular bitmeden aynı soru bir daha çıkmıyor.
- **Soru listesi:** Oyun sırasında o an seçili olan soruların hepsine göz atabiliyorsun.
- **Gizli mod:** Oyunda sol üst köşeye bir saniye kadar basılı tutunca gizli bir soru açılıyor. Cevabını yazıp kaydediyorsun, ekranda kimseye gösterilmiyor. Cevaplar sadece yönetim panelinde görünüyor.
- **Yönetim paneli:** Ana sayfadaki kilit simgesinden giriliyor. Kategori, soru ve gizli soru ekleyip düzenleyip silebiliyorsun. Bir kategoriyi silmek istemiyorsan sadece pasif yapabilirsin, sorular kaybolmaz.
- **Telefona göre yapıldı:** Çoğunlukla telefondan girileceği için her şey önce mobil düşünülerek tasarlandı, bilgisayarda da düzgün görünüyor.



Firestore'da kullanılan koleksiyonlar:

| Koleksiyon | Alanlar |
|---|---|
| `kategoriler` | `ad`, `emoji`, `aktif` |
| `sorular` | `metin`, `tur` (0 = Doğruluk, 1 = Cesaret), `kategoriId` |
| `gizliSorular` | `soru`, `cevap`, `guncellemeTarihi` |


## Yönetim PIN'i

Dürüst olayım: PIN sayfanın kodunda açıkça duruyor. Bu yüzden asıl işi arkadaşların panele yanlışlıkla girip soruları kurcalamasını engellemek. Gerçek bir güvenlik önlemi değil.

## Renkleri değiştirmek

Bütün renkler `<style>` kısmının en üstünde duruyor:

```css
--lacivert: #232339;   /* arka plan */
--mercan:   #E5747C;   /* doğruluk */
--turuncu:  #FF8610;   /* cesaret */
--krem:     #F1E29E;   /* kartlar */
--mor:      #820071;   /* vurgular */
```

Birini değiştirdiğinde sitenin her yerinde değişiyor. Renkleri henüz tam kararlaştırmadım, o yüzden böyle kurdum.

Yazı tipi olarak Plus Jakarta Sans kullandım.

## Sonra eklemek istediklerim

- Oyuncu isimleri girilsin, sıra kimdeyse kartta yazsın
- Birden fazla soruyu tek seferde ekleyebilmek
- Kart çekerken ses

---

Bir hata görürsen ya da soru önerin varsa issue açabilirsin.
