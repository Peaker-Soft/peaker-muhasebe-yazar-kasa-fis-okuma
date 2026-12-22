# Peaker Muhasebe Yazar Kasa Fişi Okuma

Yazar kasa fişi ve fatura PDF'lerini Claude'a okutup muhasebe için satırlara ayrılmış CSV'ye çeviren bir Claude skill'i. Mali müşavirler, muhasebeciler ve fişlerini kendisi hazırlayan işletmeler için.

## Ne yapar

- Taranmış PDF'leri görsel olarak okur; silik yerleri yakınlaştırarak kontrol eder.
- Her fişi satıra döker. Bir fişte birden fazla KDV oranı varsa her oranı ayrı satır yapar.
- Hesaplanan KDV'yi fişteki TOPKDV ile karşılaştırır.
- Okuyamadığı alanı tahmin etmez: fişi atlar ve nedenini bildirir.
- Her ay için iki dosya üretir: Windows-1254 ve UTF-8.

## Kullanım

Fiş PDF'lerini Claude'a yükleyin ve yazın:

> Bu kasım fişlerini parse et, CSV'ye ekle.

## Çıktı

Sütunlar `;` ile ayrılır:

`Tarih;Vergi No;Ünvanı;Açıklama;Belge No;Karşı Hesap No;Toplam;Matrah;KDV oranı;KDV tutarı;Tevkifat;Stopaj;D.Vergi;Nakit;Pos;Cari`

Kurgusal bir fişin (120,00 TL %20 ve 110,00 TL %10, kartla ödenmiş) satırları:

```
05.11.2026;1234567890;Örnek Market Ltd. Şti.;gıda;0042;;120,00;100,00;20;20,00;;;;;120,00;
05.11.2026;1234567890;Örnek Market Ltd. Şti.;gıda;0042;;110,00;100,00;10;10,00;;;;;110,00;
```

## Kurulum (Claude Code)

```
claude plugin marketplace add Peaker-Soft/peaker-muhasebe-yazar-kasa-fis-okuma
claude plugin install peaker-muhasebe-yazar-kasa-fis-okuma@peaker-soft
```

## Sınırlar

- Sonuçları kayda almadan önce kontrol edin. Silik fişlerde okuma hatası olabilir; mali müşavir kontrolünün yerine geçmez.
- Sütun düzeni sabittir. Muhasebe programınızın içe aktarma şablonuyla eşleştiğini önce birkaç satırla deneyin.
- TÜRMOB veya Luca ile bağlantılı, onlar tarafından onaylı ya da sertifikalı değildir.

## Veri

Eklenti yalnızca talimat metninden oluşur; kendi sunucusu yoktur ve başka bir servise veri göndermez. Yüklediğiniz fişler Claude tarafından işlenir. Müşteri fişi yüklüyorsanız KVKK yükümlülüklerinizi gözetin.

## Geliştiren

Gökhan Eryiğit, Peaker Soft

## Lisans

MIT
