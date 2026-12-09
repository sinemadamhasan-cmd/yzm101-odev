# YZM101 - Algoritma ve Dokümantasyon Ödevi

**Öğrenci Adı Soyadı:** Sinem Adamhasan
**Öğrenci Numarası:** 260411255
**Seçilen Senaryo:** Senaryo A - ATM Para Çekme

## 1. Problem Tanımı

Bu algoritma, ATM üzerinden para çekme işlemini gerçekleştirir. Kullanıcı kartını takar ve PIN şifresini girer. PIN için üç deneme hakkı bulunur. Şifre doğruysa bakiye kontrol edilir. Para çekme limiti, geçerli tutar ve ATM'deki nakit miktarı kontrol edilir. Bütün koşullar sağlanırsa para teslim edilir ve bakiye güncellenir.

## 2. Sözde Kod

BAŞLA

1. Kartı ATM'ye tak.
2. PIN deneme sayısını sıfırla.
3. PIN şifresini iste.
4. PIN yanlışsa deneme sayısını artır. Üç hak dolmadıysa tekrar iste.
5. Üç deneme de yanlışsa kartı iade et ve işlemi bitir.
6. PIN doğruysa bakiyeyi göster.
7. Çekilecek tutarı iste.
8. Bakiye ve ATM'deki nakit yeterliyse bakiyeyi güncelle ve parayı teslim et.
9. Koşullar sağlanmıyorsa uygun uyarıyı göster.
10. Kartı iade et.

BİTİR

## 3. Akış Şeması

![ATM Para Çekme Akış Şeması](assets/flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar

**Kullanılan araçlar:** Mermaid Live Editor, GitHub.

**Karşılaşılan zorluklar:** PIN deneme hakkının kontrol edilmesi, bakiye ve para çekme limitlerinin belirlenmesi ve farklı koşulların akış şemasında gösterilmesi.

## 5. GitHub Depo Bağlantısı

https://github.com/sinemadamhasan-cmd/yzm101-odev/edit/main/README.md
