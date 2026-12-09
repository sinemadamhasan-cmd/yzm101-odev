# YZM101 - Algoritma ve Dokümantasyon Ödevi

**Öğrenci Adı Soyadı:** Sinem Adamhasan
**Öğrenci Numarası:** 260411255
**Seçilen Senaryo:** Senaryo A - ATM Para Çekme

## 1. Problem Tanımı

Bu algoritma, ATM üzerinden para çekme işlemini gerçekleştirir. Kullanıcı kartını ATM'ye takar ve PIN şifresini girer. PIN şifresi için en fazla üç deneme hakkı bulunur. Şifre doğru girildiğinde kullanıcının hesap bakiyesi gösterilir ve çekmek istediği tutar istenir. Girilen tutarın sıfırdan büyük olup olmadığı kontrol edilir. Daha sonra çekilmek istenen tutar hesap bakiyesiyle karşılaştırılır. Bakiye yeterliyse hesap bakiyesi güncellenir ve para kullanıcıya teslim edilir. Bakiye yetersizse kullanıcıya uyarı mesajı gösterilir. İşlem sonunda kart iade edilir. PIN üç kez yanlış girilirse kart bloke edilir ve işlem sonlandırılır.

## 2. Sözde Kod

BAŞLA

deneme = 0

Kartı tak

TEKRARLA

PIN gir

EĞER PIN doğruysa

    Bakiyeyi göster

    Para çekme tutarını gir

    EĞER çekilecek tutar > 0 ise

        EĞER bakiye >= çekilecek tutar ise

            bakiye = bakiye - çekilecek tutar

            Parayı teslim et

            YAZ "İşlem başarılı"

        DEĞİLSE

            YAZ "Yetersiz bakiye"

        SON

    DEĞİLSE

        YAZ "Geçersiz tutar"

    SON

    Kartı iade et

    BİTİR

DEĞİLSE

    deneme = deneme + 1

    YAZ "Hatalı PIN"

    EĞER deneme >= 3 ise

        Kartı bloke et

        YAZ "Kart bloke edildi"

        BİTİR

    SON

SON

PIN yanlış ve deneme < 3 olduğu sürece tekrarla

BİTİR
## 3. Akış Şeması

![ATM Para Çekme Akış Şeması](assets/flowfart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

**Kullanılan araçlar:** Mermaid Live Editor, GitHub.

**Karşılaşılan zorluklar:** PIN deneme hakkının kontrol edilmesi, bakiye ve para çekme limitlerinin belirlenmesi ve farklı koşulların akış şemasında gösterilmesi.

## 5. GitHub Depo Bağlantısı

https://github.com/sinemadamhasan-cmd/yzm101-odev/edit/main/README.md
