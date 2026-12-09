# YZM101 - Algoritma ve Dokümantasyon Ödevi

**Öğrenci Adı Soyadı:** Sinem Adamhasan
**Öğrenci Numarası:** 260411255
**Seçilen Senaryo:** Senaryo A - ATM Para Çekme

## 1. Problem Tanımı

Bu algoritma, ATM üzerinden para çekme işlemini gerçekleştirir. Kullanıcı kartını ATM'ye takar ve PIN şifresini girer. PIN şifresi için en fazla üç deneme hakkı bulunur. Şifre doğru girildiğinde kullanıcının hesap bakiyesi gösterilir ve çekmek istediği tutar istenir. Girilen tutarın sıfırdan büyük olup olmadığı kontrol edilir. Daha sonra çekilmek istenen tutar hesap bakiyesiyle karşılaştırılır. Bakiye yeterliyse hesap bakiyesi güncellenir ve para kullanıcıya teslim edilir. Bakiye yetersizse kullanıcıya uyarı mesajı gösterilir. İşlem sonunda kart iade edilir. PIN üçten fazla yanlış girilirse kart bloke edilir ve işlem sonlandırılır.

## 2. Sözde Kod
**BAŞLA**

Deneme sayısı = 0

Kartı ATM'ye tak.

**TEKRARLA:**

GİRDİ: PIN şifresi

EĞER PIN doğruysa:

- GİRDİ: Para çekme tutarı.

- EĞER bakiye >= çekilecek tutar ise:
  - Bakiye = Bakiye - çekilecek tutar.
  - ÇIKTI: "Paranızı alınız."
  - Kartı iade et.
  - ÇIKTI: "İşlem başarılı."

- DEĞİLSE:
  - ÇIKTI: "Yetersiz bakiye."
  - Kartı iade et.

- SON

- Döngüden çık.

DEĞİLSE:

- Deneme sayısı = Deneme sayısı + 1.
- ÇIKTI: "Hatalı PIN."

- EĞER deneme sayısı < 3 ise:
  - PIN tekrar istenir.

- DEĞİLSE:
  - Kartı bloke et.
  - ÇIKTI: "Kart bloke edildi."
  - Döngüden çık.

- SON

BİTİR

## 3. Akış Şeması

![ATM Para Çekme Akış Şeması](assets/flowfart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

**Kullanılan araçlar:** Mermaid Live Editor, GitHub.

**Karşılaşılan zorluklar:** PIN deneme hakkının ve bakiyenin kontrol edilmesi ve farklı koşulların akış şemasında gösterilmesi.

## 5. GitHub Depo Bağlantısı

https://github.com/sinemadamhasan-cmd/yzm101-odev
