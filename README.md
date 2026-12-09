# EMU RPG Kulübü – Karakter Oluşturucu

Kulüp yönetim ekibi için D&D 5e tarzı karakter kağıdı. Sheet oynamak için değil: ekibin kendi güçlü ve zayıf yanlarını görüp işleri buna göre dağıtması için.

**Sayfa:** https://kr3by4.github.io/EmuRPG_Character_Sheet/

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Karakter oluşturucu. Adım adım seçim yapılır, değerler otomatik hesaplanır, sonunda doldurulmuş PDF indirilir. Tek dosya, internet olmadan da açılır. |
| `EMU_RPG_Yonetim_Karakter_Kagidi.pdf` | Boş, doldurulabilir karakter kağıdı (2 sayfa sheet + 2 sayfa kural özeti). |
| `EMU_RPG_Kurallar.md` | Kuralların yazılı hâli. Bir yapay zekâyla karakter oluşturmak isteyenler PDF ile birlikte verebilir. |

## Gizlilik

Oluşturucuya girilen bilgiler ve yüklenen fotoğraflar hiçbir sunucuya gönderilmez. PDF kişinin kendi cihazında oluşur, bilgiler sadece o tarayıcıda saklanır.

## Kuralları değiştirmek

Fakülteler, bölümler, classlar ve skill'ler `index.html` içinde `const DATA=` ile başlayan satırda JSON olarak durur. Örneğin kulübe yeni bir bölümden üye geldiğinde `"subraces"` listesine bir satır eklemek yeterli:

```json
{"name": "Mimarlık", "ab": "TAS", "feat": "Özellik adı", "desc": "Ne yaptığı"}
```

`name`, `"departments"` listesindeki bölüm adıyla birebir aynı olmalı. `ab` şunlardan biri: `TEK`, `TAS`, `ORG`, `İLT`, `BÜR`, `DAY`.

Anlatılabilen kutu oyunları ve RPG sistemleri aynı satırda `"boardGames"` ve `"rpgSystems"` listeleridir; kulübün oyun kütüphanesinden (emurpg.com) alındı. Kütüphaneye yeni oyun gelince isim olarak eklenmesi yeterli.

PDF'in ya da kural sayfalarının metni değişirse PDF'in yeniden üretilmesi gerekir.
