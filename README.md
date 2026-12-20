# Bilişim Kulübü Duyuru Sunucusu

- **Ad Soyad:** Selman Sofu
- **Port:** 8032

## Yapılan Adımlar

- **Adım 0 (Depo Kurulumu):** GitHub üzerinde herkese açık `bsat-kulup-sunucu` deposunu oluşturdum, SSH anahtarımı tanımlayıp depoyu Ubuntu ortamına klonladım ve `kanitlar` klasörünü açtım.
- **Adım 1 (Makineyi Tanıma):** `free`, `df`, `nproc` ve `ip` komutlarını kullanarak sistemin bellek, kök disk doluluğu, işlemci çekirdeği sayısı ve ağ arayüzü bilgilerini inceleyip `kanitlar/1-makine.txt` dosyasına kaydettim.
- **Adım 2 (Kulüp Klasörü):** `kulup` grubunu oluşturup kendi kullanıcımı bu gruba ekledim. Web sayfalarının duracağı `/srv/kulup` dizinini açıp sahipliğini `selman:kulup`, izinlerini ise `drwxrwxr-x` olacak şekilde ayarladım.
- **Adım 3 (Web Sunucusu):** Nginx web sunucusunu kurdum ve `/etc/nginx/sites-available/default` dosyasında portu `8032`, kök dizini ise `/srv/kulup` olarak güncelledim. Ayarları `nginx -t` ile test ettikten sonra servisi yeniden başlatıp açılışta otomatik çalışacak şekilde etkinleştirdim.
- **Adım 4 (Duyuru Betiği ve Cron):** Duyuruları tutan `duyurular.txt` dosyasını ve bu dosyadan `/srv/kulup/index.html` sayfasını üreten `duyuru.sh` betiğini hazırladım. Betiğe çalıştırma izni verip test ettikten sonra her 5 dakikada bir otomatik çalışması için `crontab` kaydını ekledim ve yeni duyuru ekleyerek otomatik güncellendiğini doğruladım.
- **Adım 5 (Ağdan Kontrol):** `ss` ve `grep` ile sunucunun 8032 numaralı TCP portunu dinlediğini, `curl -sI` ile `200 OK` yanıt başlığını aldığını doğruladım ve tarayıcıdan `http://localhost:8032` adresini açarak sayfayı görüntüledim.
- **Adım 6 (Günlük İnceleme):** `journalctl` ile `nginx` servisinin son 5 `systemd` kaydını, `tail` ile `/var/log/nginx/access.log` erişim günlüğünün son 5 satırını alıp inceledim ve kanıt dosyasına kaydettim.
- **Adım 7 (Yedekleme):** Ev dizininde `yedek` klasörünü açıp `/srv/kulup` dizinini tarihli ve sıkıştırılmış `kulup-YYYY-AA-GG.tar.gz` arşivine yedekledim, ardından arşivi açmadan içeriğini listeledim.

## Yapay Zekâ Kullanımı

Bu ödev sürecinde Gemini'den; WSL/Ubuntu kurulumundaki sorunların giderilmesi, her adımda kullanılan Linux komutlarının parametrelerinin ve çıktılarının ne anlama geldiğinin anlaşılması, Nginx ayarlarının ve Bash betiğinin doğrulanması ile adımların ödev isterlerine uygunluğunun kontrol edilmesi konularında destek aldım. Tüm komutları kendim çalıştırıp çıktılarını inceleyerek ilerledim.
