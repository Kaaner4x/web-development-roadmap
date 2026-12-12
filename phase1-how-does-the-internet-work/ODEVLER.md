# Phase 1: İnternet Nasıl Çalışır? — Uygulamalı Ödevler

> **Tarayıcıda Etkileşimli Takip:** İşaretlediğin kriterlerin otomatik kaydedilmesi, arama ve filtreleme için **[odevler.html](./odevler.html)** sayfasını açabilirsin.
> **Çalışma Klasörü:** Ödev çıktılarını, ekran görüntülerini ve kısa analiz notlarını `odev-cozumlerim/` klasöründe (ör. `odev-cozumlerim/gorev-1-cli.md`) saklayabilirsin.

---

## Bölüm 1: CLI Ağ Araçları ve Temel Teşhis

### Ödev 1.1 — Yerel Ağ, ARP ve Rota Haritalama (`ipconfig`, `ping`, `tracert`)
**İlgili Rehberler:** [01 İnternet](./konular/01-internet-temelleri-ve-uri.html) · [03 IP & Subnetting](./konular/03-ip-adresleme-subnetting-ve-cidr.html) · [04 Routing & NAT](./konular/04-yonlendirme-bgp-nat-portlar-ve-firewall.html) · [Lab 1: CLI](./lablar/cli-ag-araclari.html)

**Görev:** Windows PowerShell üzerinden kendi yerel ağ yapılandırmanı, ortalama gecikmeni (RTT) ve Cloudflare (`1.1.1.1`) hedefine giden yönlendirici sıçramalarını analiz et.
```powershell
ipconfig /all
arp -a
ping -n 4 1.1.1.1
tracert -d -h 15 1.1.1.1
```
**Beklenen Çıktı:** Kendi özel IPv4 adresin, Alt Ağ Masken (`/N` CIDR karşılığı), Default Gateway IP'si, `1.1.1.1` ortalama RTT (ms) ve toplam hop sayısı not alınmış olmalı.

- [ ] `ipconfig /all` çıktısından IPv4, Subnet Mask (CIDR karşılığı) ve Default Gateway belirlendi.
- [ ] `arp -a` çıktısında Default Gateway'in MAC adresi bulundu.
- [ ] `ping -n 4 1.1.1.1` ile paket kaybı (%0) ve ortalama RTT değeri kaydedildi.
- [ ] `tracert -d -h 15 1.1.1.1` ile ilk 3 sıçrama (ev router'ı ve ISP) gözlemlendi.

> **İpucu:** `tracert` çıktısında `* * *` görürsen endişelenme; o router ICMP yanıtını kapatmıştır.  
> **Bonus:** Kendi özel IP adresin ile `curl.exe https://api.ipify.org` sonucundaki genel (Public) IP adresini karşılaştırıp NAT'ın etkisini 2 cümleyle açıkla.

---

### Ödev 1.2 — DNS Kayıt Türleri ve TTL Gözlemi (`Resolve-DnsName`, `nslookup`)
**İlgili Rehberler:** [06 DNS Sistemi](./konular/06-dns-sistemi-ve-kayit-turleri.html) · [Lab 1: CLI](./lablar/cli-ag-araclari.html)

**Görev:** `github.com` ve `gmail.com` alan adları için `A`, `NS`, `MX` ve `TXT` kayıtlarını sorgula; aynı sorguyu 10 saniye arayla tekrarlayarak TTL düşüşünü canlı gör.
```powershell
Resolve-DnsName -Name github.com -Type A
Resolve-DnsName -Name github.com -Type NS
Resolve-DnsName -Name gmail.com -Type MX
Resolve-DnsName -Name github.com -Type TXT
```
- [ ] `github.com` için `A` ve `NS` kayıtları başarıyla sorgulandı.
- [ ] `gmail.com` için `MX` kayıtları ve öncelik (Preference) numaraları incelendi.
- [ ] `github.com` `TXT` kaydında SPF (`v=spf1 ...`) satırı tespit edildi.
- [ ] `Resolve-DnsName` 10 saniye arayla iki kez çalıştırılarak önbellekteki TTL değerinin azaldığı doğrulandı.

> **İpucu:** `-Server 1.1.1.1` parametresiyle Cloudflare çözümleyicisinden doğrudan sorgu yapabilirsin.  
> **Bonus:** `Resolve-DnsName -Name cloudflare.com -Type AAAA` ile IPv6 adresini sorgula ve kısaltma kurallarına göre analiz et.

---

### Ödev 1.3 — `curl.exe` ile TCP, TLS, HTTP ve Zamanlama Analizi
**İlgili Rehberler:** [07 HTTP & HTTPS](./konular/07-http-ve-https-1-1-2-3-quic.html) · [08 TLS & Sertifikalar](./konular/08-tls-ssl-sertifikalar-ve-kriptografi-temelleri.html) · [Lab 1: CLI](./lablar/cli-ag-araclari.html)

**Görev:** `curl.exe` ile bir HTTP→HTTPS yönlendirmesini, TLS 1.3 el sıkışmasını ve aşamalı zamanlama metriklerini ölç.
```powershell
curl.exe -IL http://github.com
curl.exe -v https://example.com -o NUL
curl.exe -o NUL -s -w "DNS: %{time_namelookup}s | TCP: %{time_connect}s | TLS: %{time_appconnect}s | TTFB: %{time_starttransfer}s | Toplam: %{time_total}s\n" https://github.com
```
- [ ] `http://github.com` isteğinin `301 Moved Permanently` ile `https://github.com/` adresine yönlendiği görüldü.
- [ ] `curl.exe -v` çıktısında kullanılan TLS sürümü (TLSv1.3), Cipher Suite ve ALPN protokolü (`h2` veya `http/1.1`) tespit edildi.
- [ ] `curl.exe -w` zamanlama çıktısında DNS, TCP, TLS ve TTFB süreleri kaydedildi.
- [ ] `Test-NetConnection -ComputerName github.com -Port 443` ile `TcpTestSucceeded : True` doğrulandı.

> **İpucu:** PowerShell'de `curl` yerine mutlaka **`curl.exe`** yaz.  
> **Bonus:** `curl.exe -X POST https://httpbin.org/post -H "Content-Type: application/json" -d "{\"test\":true}"` komutuyla JSON gönderip yanıt başlıklarını incele.

---

## Bölüm 2: Subnetting ve Ağ Hesaplama

### Ödev 2.1 — Elle CIDR ve Alt Ağ Bölme Çalışması
**İlgili Rehberler:** [03 IP Adresleme, Subnetting ve CIDR](./konular/03-ip-adresleme-subnetting-ve-cidr.html)

**Görev:** Hesap makinesi/subnet aracı kullanmadan aşağıdaki 3 problemi kağıt üzerinde veya Markdown dosyasında çöz:
1. `10.10.20.0/25` ağının Subnet Mask, Network Adresi, Broadcast Adresi ve kullanılabilir host sayısını bul.
2. `192.168.100.0/24` ağını her biri en az 28 cihaz alabilecek 8 eşit alt ağa böl (yeni CIDR ve ilk 2 alt ağın aralığını yaz).
3. Şu IP'lerden hangilerinin Private, hangilerinin Public olduğunu işaretle: `10.0.5.1`, `172.16.0.1`, `172.32.0.1`, `192.168.1.1`, `100.64.1.1`, `8.8.8.8`.

- [ ] `10.10.20.0/25` için doğru Mask (`255.255.255.128`), Broadcast (`10.10.20.127`) ve 126 kullanılabilir host hesaplandı.
- [ ] `192.168.100.0/24` ağı `/27` (30 kullanılabilir host) olarak bölündü ve ilk 2 alt ağ aralığı yazıldı.
- [ ] Verilen 6 IP adresinin tamamı Private / Public / CGNAT olarak doğru sınıflandırıldı.

> **İpucu:** Kullanılabilir host sayısı formülü $2^{(32-N)} - 2$'dir.  
> **Bonus:** Kendi şirket/ev senaryon için Web (`/26`), Uygulama (`/26`) ve Veritabanı (`/28`) katmanlarına ayrılmış örnek bir VPC ağ planı çiz.

---

## Bölüm 3: DevTools Network ve Tarayıcı CRP Analizi

### Ödev 3.1 — Waterfall, Protokol (`h2`/`h3`), TLS ve Önbellekleme (`304`) Laboratuvarı
**İlgili Rehberler:** [07 HTTP](./konular/07-http-ve-https-1-1-2-3-quic.html) · [09 Tarayıcılar & CRP](./konular/09-tarayicilar-ve-kritik-olusturma-yolu.html) · [10 Önbellekleme](./konular/10-durum-yonetimi-onbellekleme-ve-cors.html) · [Lab 2: DevTools](./lablar/devtools-network-lab.html)

**Görev:** Chrome/Edge Gizli Pencere'de `https://developer.mozilla.org` ve `https://www.cloudflare.com` sitelerini incele.
- [ ] Network tablosunda `Protocol` sütunu açıldı; `h2` (HTTP/2) ve `h3` (HTTP/3 QUIC) istekleri gözlemlendi.
- [ ] Ana HTML isteğinin **Timing** sekmesinde DNS, TCP (Initial connection), SSL ve TTFB süreleri okundu.
- [ ] **Security** sekmesinden sertifika zinciri (Leaf → Intermediate → Root CA) incelendi.
- [ ] `Disable cache` kapatılıp `F5` ile yenileme yapılarak `(disk cache)` / `(memory cache)` veya `304 Not Modified` yanıtları doğrulandı.
- [ ] `Slow 3G` throttling ile `DOMContentLoaded` ve `Load` süreleri arasındaki fark gözlemlendi (sonra tekrar `No throttling` yapıldı).

> **İpucu:** `304 Not Modified` görmek için yanıt başlığında `ETag` veya `Last-Modified` olan bir kaynağı takip et.  
> **Bonus:** Kendi oluşturacağın küçük bir HTML dosyasında `<script>`, `<script async>` ve `<script defer>` etiketlerinin Network Waterfall ve `DOMContentLoaded` çizgisine etkisini karşılaştır.

---

## Bölüm 4: Wireshark ile Canlı Paket Analizi

### Ödev 4.1 — DNS, TCP 3-Way Handshake ve HTTP vs. TLS Paket İncelemesi
**İlgili Rehberler:** [02 OSI & TCP/IP](./konular/02-osi-ve-tcp-ip-modelleri.html) · [05 TCP & UDP](./konular/05-tasima-katmani-tcp-udp-ve-el-sikisma.html) · [08 TLS](./konular/08-tls-ssl-sertifikalar-ve-kriptografi-temelleri.html) · [Lab 3: Wireshark](./lablar/wireshark-paket-analizi.html)

**Görev:** Wireshark ile yalnızca kendi bilgisayarından çıkan 3 farklı trafiği yakala ve katmanlarını incele.
- [ ] `dns` filtresiyle `nslookup example.com 1.1.1.1` sorgusu ve yanıtı UDP Port 53 üzerinde yakalandı.
- [ ] `tcp.port == 80` filtresiyle `curl.exe http://example.com -o NUL` trafiğinde `SYN → SYN-ACK → ACK` 3-Way Handshake paketleri görüldü.
- [ ] Şifresiz HTTP paketinde **Follow → TCP Stream** ile HTML içeriğinin düz metin olarak okunabildiği doğrulandı.
- [ ] `tls.handshake` filtresiyle `curl.exe https://example.com -o NUL` trafiğinde ClientHello içindeki SNI alanı ve devamındaki şifreli Application Data gözlemlendi.

> **İpucu:** Paket yakalama işlemini yalnızca kendi cihazında ve kendi test komutlarınla gerçekleştir.  
> **Bonus:** TCP 4-Way Teardown (`FIN, ACK`) paketlerini yakalayıp hangi tarafın bağlantıyı başlattığını incele.

---

## Bölüm 5: Hata Teşhisi, Sınav ve Bitirme Görevi

### Ödev 5.1 — 5 Gerçek Hayat Arıza Senaryosu Raporu
**İlgili Rehberler:** [10 CORS](./konular/10-durum-yonetimi-onbellekleme-ve-cors.html) · [11 Proxy & LB](./konular/11-domain-hosting-proxy-load-balancer-cdn.html) · [Lab 4: Hata Teşhisi](./lablar/hata-teshisi-senaryolari.html)

**Görev:** Lab 4'teki 5 senaryonun her biri için (CORS, `502` vs `504`, DNS yayılımı, TLS sertifika hatası, `Connection Refused` vs `Timed Out`) **kök neden + teşhis komutu + kalıcı çözüm** içeren 1 sayfalık kısa bir "Olay Müdahale (Incident Runbook)" notu hazırla.

- [ ] CORS hatasının neden `curl`'de olmayıp tarayıcıda oluştuğu ve `OPTIONS` Preflight çözümü yazıldı.
- [ ] `502 Bad Gateway` ile `504 Gateway Timeout` ayrımı ve Nginx log ipuçları özetlendi.
- [ ] DNS önbelleği (`ipconfig /flushdns`, `hosts` dosyası ve TTL) kontrol adımları belgelendi.
- [ ] TLS sertifika hatalarının 4 temel nedeni (tarih, SAN, fullchain, sistem saati) listelendi.
- [ ] `Connection Refused` (TCP RST) ile `Timed Out` (Firewall DROP) farkı netleştirildi.

> **Bonus:** Bir API yanıtında `Cache-Control: no-cache` yerine `no-store` kullanılması gereken 3 gerçek veri örneği ekle.

---

### Ödev 5.2 — Phase 1 Değerlendirme Sınavı ve Mülakat Provası
**İlgili Rehberler:** [Lab 5: Sınav ve Mülakat Soruları](./lablar/sinav-ve-mulakat-sorulari.html)

**Görev:** Cevap anahtarına bakmadan Lab 5'teki 15 çoktan seçmeli soruyu çöz (hedef: en az **13/15**) ve 8 açık uçlu mülakat sorusunu kendi cümlelerinle sesli veya yazılı yanıtla.

- [ ] 15 çoktan seçmeli soru yardımsız çözüldü ve cevap anahtarıyla karşılaştırıldı.
- [ ] Yanlış yapılan her sorunun ilgili konu modülüne geri dönülüp nedeni anlaşıldı.
- [ ] 8 açık uçlu mülakat sorusunun tamamı kendi cümlelerinle yanıtlandı.

> **Bonus:** *"Tarayıcıya `https://ornek.com` yazıp Enter'a bastığında ne olur?"* sorusunu 3 dakikada sesli anlatma provası yap.

---

### Bitirme Görevi — Uçtan Uca Paket Yolculuğu Diyagramı ve Analiz Dosyası
**İlgili Rehberler:** Tüm 12 Modül ve 5 Lab

**Görev:** Seçtiğin gerçek bir web sitesine (ör. `https://github.com` veya `https://developer.mozilla.org`) yapılan tek bir ziyaretin uçtan uca yolculuğunu kendi CLI + DevTools ölçümlerinle belgeleyen tek bir Markdown raporu (`odev-cozumlerim/bitirme-raporu.md`) oluştur:
1. **URL & DNS:** URL bileşenleri + `Resolve-DnsName` ile çözümlenen IP, NS ve TTL değerleri.
2. **Ağ & Taşıma:** `tracert` hop sayısı, TCP 3-Way Handshake ve `curl.exe -w` DNS/TCP/TLS/TTFB süreleri.
3. **Güvenlik & Protokol:** TLS sürümü, sertifika otoritesi (CA), HTTP sürümü (`h2`/`h3`), durum kodu ve güvenlik başlıkları (`HSTS`, `CSP`, `Cache-Control`).
4. **Tarayıcı CRP:** DevTools `DOMContentLoaded`, `Load` süreleri ve önbellekleme (`304`/cache) gözlemi.
5. **Kendi ASCII veya Mermaid Diyagramın:** İstemci → DNS → Router/NAT → CDN/Reverse Proxy → Origin Sunucu akışı.

- [ ] Seçilen gerçek site için tüm CLI (`Resolve-DnsName`, `tracert`, `curl.exe -v/-w`) ölçümleri rapora eklendi.
- [ ] DevTools Network ve Security sekmesi bulguları (protokol, TLS, güvenlik başlıkları, CRP metrikleri) belgelendi.
- [ ] Uçtan uca süreci özetleyen özgün bir ASCII veya Mermaid diyagramı çizildi.
- [ ] Rapor baştan sona tutarlı Türkçe teknik terminolojiyle gözden geçirildi.

> **Bonus:** Raporun sonuna "Bu sitede `504 Gateway Timeout` veya `CORS` hatası alsaydım ilk 3 teşhis adımım ne olurdu?" başlıklı mini bir bölüm ekle.
