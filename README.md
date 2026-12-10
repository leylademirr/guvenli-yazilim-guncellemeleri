# SafeNote: Güvenli Güncelleme Tasarımı

Kurgusal not alma uygulaması **SafeNote** için imza doğrulama ve güncelleme yaşam döngüsü tasarımı.

## 1. Amaç
Kullanıcıya gelen güncellemenin gerçekten geliştiriciden geldiğini ve yolda değiştirilmediğini garanti etmek.

## 2. Tasarım
- **İmza algoritması:** Ed25519 (hızlı, küçük anahtarlı, modern)
- **Anahtarlar:** Özel anahtar sadece geliştiricide kalır, açık anahtar uygulamanın içine gömülüdür
- **İmzalanan veri:** sürüm numarası + paket içeriği. Sürüm de imzalandığı için saldırgan numarayı değiştiremez
- **Rollback koruması:** Yeni sürüm, kurulu sürümden büyük olmalıdır

## 3. Güncelleme yaşam döngüsü
1. **Kontrol:** Sunucudan son sürüm bilgisi alınır
2. **İndirme:** Paket ve imza indirilir
3. **Doğrulama:** İmza ve sürüm kontrol edilir
4. **Kurulum:** Eski sürüm yedeklenir, yenisi kurulur
5. **Hata durumu:** Kurulum başarısız olursa yedekten geri alınır

Akış diyagramı: [docs/flow.md](docs/flow.md)

## 4. Dosyalar
- `updater.py`: imza doğrulama simülasyonu
- `test_results.md`: beklenen davranış ve bulgular
- `docs/flow.md`: akış diyagramı
- Ekran görüntüleri: testlerin Colab'da çalıştırılmış hali

## 5. Beklenen davranış ve bulgular

| Test | Beklenen | Bulgu | Sonuç |
|---|---|---|---|
| 1. Geçerli imzalı güncelleme (1.3.0) | ACCEPT | ACCEPT: imza geçerli, sürüm yeni -> kuruldu | GEÇTİ |
| 2. Bozulmuş dosya | REJECT | REJECT: imza geçersiz | GEÇTİ |
| 3. Sahte anahtarla imzalı | REJECT | REJECT: imza geçersiz | GEÇTİ |
| 4. Eski sürüme düşürme (1.1.0) | REJECT | REJECT: eski/aynı sürüm (rollback koruması) | GEÇTİ |
| 5. Aynı sürüm tekrar (1.2.0) | REJECT | REJECT: eski/aynı sürüm (rollback koruması) | GEÇTİ |

5 testin 5'inde bulgu beklenen davranışla uyumlu çıktı. 5. test sonradan kendim ekledim.

## 6. Sınırlılıklar
- Bu bir **simülasyon**. Gerçek internet bağlantısı, gerçek dosya kurulumu ve gerçek geri alma yok. Geri alma sadece akış diyagramında tasarlandı, kodda test edilmedi.
- **Özel anahtar çalınırsa** saldırgan geçerli imzalı sahte güncelleme gönderebilir. Anahtar iptali ve yenileme tasarlanmadı.
- Sadece 5 senaryo test edildi. Sunucunun ele geçirilmesi ve eski ama imzalı bilginin sürekli gösterilmesi (freeze saldırısı) test edilmedi.
- Açık anahtarın uygulamaya güvenli şekilde gömüldüğü varsayıldı.

## 7. Çıkarımlar
1. **İmza, paketin değişmediğini ve kimden geldiğini kanıtlar.** Test 2'de dosya bozulunca, Test 3'te sahte anahtar kullanılınca imza doğrulanmadı ve paket reddedildi. İndirme kanalı güvenli olmasa bile sahte paket kurulmaz.
2. **İmza tek başına yetmez, sürüm kontrolü de gerekir.** Test 4 ve 5'te imza geçerliydi ama sürüm eskiydi ve yine reddedildi. Sürüm kontrolü olmasaydı saldırgan eski, açıklı bir sürümü geçerli imzasıyla tekrar gönderebilirdi.
3. **Sistemin güvenliği özel anahtarın korunmasına bağlıdır.** Algoritma ne kadar güçlü olursa olsun anahtar sızarsa tüm sistem çöker.
