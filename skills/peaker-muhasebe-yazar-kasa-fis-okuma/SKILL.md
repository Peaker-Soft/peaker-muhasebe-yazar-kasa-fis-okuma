---
name: "peaker-muhasebe-yazar-kasa-fis-okuma"
description: "Gider fişi/fatura PDF'lerini okuyup muhasebe programına aktarılacak Türkçe CSV'ye işler. Kullanıcı fiş PDF'i yükleyip 'parse et', 'CSV'ye ekle' dediğinde kullan."
---

# Fiş / fatura PDF → muhasebe CSV

## Girdi
- Bir veya birden fazla taranmış fiş/fatura PDF'i (bazıları silik olabilir).
- Kullanıcı hangi aya ait olduğunu söyler; söylemezse fiş tarihlerinden ayır, birden fazla ay varsa her ay için ayrı CSV yap.

## Okuma
1. PDF'in metin katmanı genelde bozuk. Sayfaları görüntüye çevir (ör. pdftoppm -r 200) ve fişleri görsel olarak oku; silik yerleri yakınlaştırarak kontrol et.
2. Aynı firmanın silik bir fişinde VKN/ünvan, aynı firmanın net fişinden alınabilir.
3. Emin olunamayan alan varsa tahmin etme: o fişi atla ve sonunda kullanıcıya hangi fişi, hangi alan yüzünden atladığını yaz. Kullanıcı eksik bilgiyi verirse fişi ekle.

## Sütunlar (bu sırayla, ; ayraçlı)
Tarih;Vergi No;Ünvanı;Açıklama;Belge No;Karşı Hesap No;Toplam;Matrah;KDV oranı;KDV tutarı;Tevkifat;Stopaj;D.Vergi;Nakit;Pos;Cari

## Kurallar
- Tarih GG.AA.YYYY.
- Vergi No sadece rakam.
- Ünvan: faturayı veren şirket/kişinin tam adı.
- Belge No: e-Arşiv faturada tam belge no, kasa fişinde fiş no.
- Açıklama: harcamanın sektörü (gıda, restoran, akaryakıt vb.).
- Ondalık ayracı virgül, binlik ayracı nokta (2.330,37). Türkçe karakterler doğru.
- Farklı KDV oranları ayrı satır; Toplam o orana düşen KDV dahil tutar. Aynı orandaki kalemler tek satır.
- Matrah = Toplam − KDV tutarı. KDV oranı yüzde işaretsiz (1, 10, 20).
- Kartla ödenen tutar Pos, nakit Nakit sütununa.
- Hiçbir zorunlu alan boş kalmasın; boş kalacaksa fiş atlanır.

## Doğrulama
- Her fişin hesaplanan KDV toplamını fişteki TOPKDV ile karşılaştır; tutmayanı düzelt ya da kullanıcıya bildir.

## Çıktı
- Her ay için iki dosya: Windows-1254 (Türk muhasebe programı için) ve UTF-8. Ad örneği: fisler_kasim_dolu.csv ve fisler_kasim_dolu_utf8.csv.
- Aynı aya yeni fiş gelirse aynı dosyaya ekle ve üzerine yaz.
- Yanıtta: fiş ve satır sayısı, genel toplam, toplam KDV, eklenen fişlerin kısa tablosu (tarih, firma, fiş no, toplam, KDV oranı) ve atlanan fişler.