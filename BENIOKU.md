# sayi_yazi

Eksi dili için sayıları Türkçe yazıyla yazan kütüphane. Fatura, dekont, çek ve sözleşmelerde kullanılır.

## Kurulum
```
eksi al github.com/eksi-dili/sayi_yazi
```

## Kullanım
```eksi
"github.com/eksi-dili/sayi_yazi" kullan

sayi_yazi.yazıyla(1250) yazdır          # bin iki yüz elli
sayi_yazi.yazıyla(1000000) yazdır       # bir milyon
sayi_yazi.bitişik(1250) yazdır          # binikiyüzelli
sayi_yazi.tutar(1250.75) yazdır         # bin iki yüz elli lira yetmiş beş kuruş
sayi_yazi.lira_kuruş(1000, 1) yazdır    # bin lira bir kuruş
sayi_yazi.sıra(4) yazdır                # dördüncü
```

| İşlev | Ne yapar |
|---|---|
| `yazıyla(n)` | tamsayıyı boşluklu yazar; `0` → `sıfır`, eksi sayılar `eksi …` |
| `bitişik(n)` | boşluksuz yazım (çek ve dekontlarda araya ekleme yapılamasın diye) |
| `tutar(x)` | ondalık tutarı kuruşa yuvarlar: `… lira … kuruş` |
| `lira_kuruş(lira, kuruş)` | lira ve kuruş ayrı verilir (kuruş 0–99) |
| `sıra(n)` | sıra sayısı: birinci, ikinci, dördüncü, kırkıncı, yüzüncü … |

Türkçe kuralları: `bin` ve `yüz` önüne `bir` konmaz (`bin yüz`), milyon ve üstünde konur (`bir milyon`).
Eksi'deki en büyük sayıya kadar (dokuz kentilyon …) çalışır.

Para birimi şimdilik yalnızca lira/kuruş.

## Testler
```
eksi test sayi_yazi.eksi
```

## Lisans
MIT
