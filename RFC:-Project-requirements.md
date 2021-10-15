***RFC:*** Project requirements

**Primary author(s):** Serdar Senturk

**Created:** 10/12/2021

**Approver(s):** Engin Senturk

### Overview:
A public retrospective tool easy to use for companies and teams. Participants can continuously become better in what they during use our tool. My mission deliver free and easy to use retrospective tool to all persons who working as a team member.

### Design:
***
**System Requirements**
 1. > Functional Properties
 * Bir logo tasarlanmasi
 * Kullanıcınin web sitesi uzerinde isteklerine yanıt verecek RESTFul-api yazılacaktır.
 * Kullanicilar sisteme mail adresleriyle birlikte uye olacaklar.
 * Kullanicilari easyretrospective landing page'inde sistemin ozelliklerini anlatan bir sayfa karsilayacak
 * Kullanicilara erken asamada diger rakip sistemlerden ayri olarak daha fazla ozelligi public olarak sunuyoruz
 * Kullanicilarin uyelik islemlerini yapacagi bir uyelik sistemi gelistirilmelidir
 * Uye olan kullanicilar tablo ekle secenegiyle hem hazir olan sablonlari kullanabilecek hem de kendileri bir sablon      olusturabileceklerdir
 * Uye olan kullanici tablo olustururken tablo icin kendi kisitlamalarini saglayabilmeli, tablodaki columnlar draggable olmalidir.
 * Uye tarafindan olusturulan tablolar disari aktarilabilir olmalidir
 * Uye tarafindan olusturulan tablolar arsivlenebilir ve silinebilir olmalidir.
 * Uye tarafindan olusturulan tablolar paylas secenegiyle birlikte uye kendi arkadaslarini davet edebilecektir.
 * Her tablo icin unique bir URL olusturulmalidir.
 * Her bir tablonun yaratıldıktan sonra id'si olmalıdır. Bu idler random olarak üretilecek bir servis kullanilmalidir.
 * Olusturulan bir tablo, birden fazla üyenin kullanacağı tablo, bir short-link olusturularak diger kullanıcılarla paylaşım saglanacak bir short-link servisi(api yardımıyla) oluşturulacak.
 * Olusturulan tablolar kullanıcı tarafından public veya private olarak diger kullanıcılar tarafından görüntülenip goruntulenmeyeceginin kisitlamasini yapabilmelidir.
 * Bir tablo oluşturulduktan sonra katilimcilarin update, delete islemlerini yapabilecek bir servis yazilmalidir.
 * Bir tablo oluşturulurken kullanıcınin seçtiği baslangic özellikleri butun kullanıcılar tarafından görüntülenmeli ve kurallar butun kullanıcılara aktarilmalidir.
 * Yaratilan tablodaki her bir column ve content aktif olarak güncellenip server'da tutulmalı ve buradan diger client'lara hızlı bir sekilde aktarilmalidir.
 * Tablo icerisinde tablonun yoneticisi kuran uye olmalidir eger kuran uye yoksa rastgele bir yonetici atanmalidir.
 * Tablo icerisinde kullanicilarin bir konu hakkindaki fikirlerini sunabilmeleri icin survey ozelligi olmalidir 
 * Survey icin verilen oylarin sonucunu hesaplayan bir module yazilip tekrar kullanicilarin sonucu gorecegi ekrana bu sonuc aktarilmalidir.

 2. > Non-Functional Properties
 * Onceden hazirlanacak tablolara karar verilmelidir. 
 * Tum tablolarin edit, delete, archive özellikleri bulunmalıdır.
 * Tum tablolarin ilgili katilimcilar tarafindan yorum yapabilme özellikleri bulunmalıdır.
 * Counter sablonu icin ayni sablon uzerinde birden fazla sablon yaratma özelliği olabilir.
 * Daha once oluşturulan oturum sayacı kullanıcıya istek uzerine gösterilebilmelidir veya baslangicta sectirilen veya istenen bir  degerden geriye donuk sayac olarak gösterilebilir.
 * Kullanicinin oluşturduğu templatelarin ID'leri cookiler yardımıyla saklanabilir. 
 * Tabloda katilimcilara acilacak olan surveylarin oylanacak verileri ve survey'in suresini ayarlayabilmelidir.

**Database Schema**

![db-schema](https://github.com/serdarsenturk/easyretrospective/blob/main/easyretrospective.jpeg)
### Revisions:
1. RFC created
2. Update for small changes
3. Added Database Design(ERD)
