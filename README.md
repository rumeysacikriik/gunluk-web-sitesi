# web_gunluk_otomasyonu

Kullanıcıların kişisel günlük tutabilmelerine, günlük görevlerini yönetebilmelerine ve diğer kullanıcılarla ortak paylaşımlar yapabilmelerine olanak tanıyan, dinamik bir web otomasyonu ve sosyal günlük platformu projesidir.

## Projenin Amacı ve Konusu
Bu proje; geleneksel günlük tutma alışkanlığını modern web teknolojileriyle dijital ortama taşıyarak, kullanıcıların hem özel hayatlarını organize edebileceği hem de sosyal etkileşim kurabileceği güvenli bir alan sunmak amacıyla geliştirilmiştir. Kullanıcılar sadece yazı yazmakla kalmayıp, günlük görev listelerini (To-Do) de aynı platform üzerinden yönetebilirler.

## Teknik Altyapı & Veritabanı Yapısı
Proje, dinamik bir backend mimarisi ve ilişkisel veritabanı altyapısı üzerine kurulmuştur:
* **Backend & Sunucu Yönetimi:** Sistem bileşenlerinin birbiriyle haberleşmesi, oturum kontrolleri ve dinamik veri akışı **PHP** diliyle geliştirilmiştir. 
* **Veritabanı Entegrasyonu:** Kullanıcı verileri, günlük kayıtları ve görev listeleri arka planda güvenli bir ilişkisel veritabanı yapısı (`veritabanı` klasörü altyapısı) üzerinden yönetilmektedir.
* **Modüler Mimari:** Kod tekrarını önlemek ve projenin bakımını kolaylaştırmak amacıyla bağlantı ayarları ve sık kullanılan bileşenler modüler (`dahil_et` klasörü yapısı) olarak kurgulanmıştır.

### Öne Çıkan Fonksiyonel Özellikler
1. **Oturum ve Güvenlik Altyapısı:** Kullanıcı kayıt olma (`kayit.php`), güvenli giriş yapma (`giris.php`), çıkış (`cikis.php`) ve yetkisiz erişimleri engelleyen oturum kontrol (`oturum_kontrol.php`) mekanizmaları.
2. **Görev Yönetim Sistemi (To-Do):** Kullanıcıların günlük planlarını yapabilmesi için görev ekleme (`gorev_ekle.php`), listeleme (`gorevler.php`) ve düzenleme (`gorev_duzenleme.php`) özellikleri.
3. **Gelişmiş Günlük Yönetimi:** Kişisel günlük ekleme, düzenleme ve detaylı görüntüleme modülleri.
4. **Sosyal Etkileşim:** Kullanıcıların seçtikleri içerikleri diğer kullanıcılarla paylaşabilmesine imkan tanıyan ortak günlük platformu (`ortak_gunlukler.php`) alanı.

## Tasarım Yaklaşımı & Kullanıcı Arayüzü (UI/UX)
Projenin görsel dünyası ve kullanıcı deneyimi, frontend süreçlerinde sade ve işlevsel bir yapıyla kurgulanmıştır:
* **Varlık Yönetimi:** Web sitesinde kullanılan tüm görsel materyaller, stil dosyaları ve arayüz elemanları düzenli bir yapıda (`varliklar` klasörü) toplanmıştır.
* **Minimalist ve Fonksiyonel Tasarım:** Kullanıcının odaklanmasını kolaylaştırmak amacıyla karmaşık grafiklerden uzak, ferah bir arayüz yerleşimi tercih edilmiştir. Profil yönetimi (`profil.php`) ve anasayfa akışı, kullanıcının en az eforla en fazla bilgiye ulaşmasını sağlayacak şekilde tasarlanmıştır.
