# Phase 1: İnternet Nasıl Çalışır? (How Does the Internet Work?)

Bu klasör, bir web geliştiricinin sağlam temellerle ilerleyebilmesi için internetin fiziksel altyapısından başlayıp TCP/IP, DNS, HTTP/1.1–2–3, TLS 1.3, tarayıcı Kritik Oluşturma Yolu (CRP), CORS, CDN/Proxy ve web güvenliğine kadar tüm aşamaları kapsayan **12 kapsamlı Türkçe modül**, **5 uygulamalı lab rehberi** ve **etkileşimli ödev takip sistemi** içerir.

## Hızlı Başlangıç

1. Tarayıcında **[index.html](./index.html)** dosyasını açarak arama destekli ana dizine ulaş.
2. Konuları sırasıyla `konular/01` → `konular/12` şeklinde oku; her modülün sonundaki kontrol sorularını yanıtla.
3. Öğrendiklerini pekiştirmek için `lablar/` rehberlerini Windows PowerShell, DevTools ve Wireshark ile birebir uygula.
4. İlerlemeni adım adım işaretlemek için **[ODEVLER.md](./ODEVLER.md)** veya tarayıcıda ilerlemeyi `localStorage` ile otomatik kaydeden **[odevler.html](./odevler.html)** sayfasını kullan.

---

## Öğrenme Yol Haritası

```text
[01 İnternet & URI] → [02 OSI & TCP/IP] → [03 IP & Subnetting] → [04 Routing, NAT & Firewall]
        │
        ▼
[05 TCP/UDP & Handshake] → [06 DNS Sistemi] → [07 HTTP/1.1 → 2 → 3] → [08 TLS & Kriptografi]
        │
        ▼
[09 Tarayıcılar & CRP] → [10 Cookie, Cache & CORS] → [11 Proxy, LB & CDN] → [12 Real-Time & Güvenlik]
        │
        ▼
[5 Uygulamalı Lab + Bitirme Görevi] ──► Phase 2 (HTML5 · CSS · JavaScript)
```

---

## Konu Modülleri (12 Modül)

| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 01 | **İnternet Temelleri ve URI** | [01-internet-temelleri-ve-uri.html](./konular/01-internet-temelleri-ve-uri.html) | Paket anahtarlama, ISP Tier 1/2/3, Latency/Bandwidth, URI/URL/URN |
| 02 | **OSI ve TCP/IP Modelleri** | [02-osi-ve-tcp-ip-modelleri.html](./konular/02-osi-ve-tcp-ip-modelleri.html) | 7 katmanlı OSI vs 4 katmanlı TCP/IP, PDU'lar, Encapsulation |
| 03 | **IP Adresleme, Subnetting & CIDR** | [03-ip-adresleme-subnetting-ve-cidr.html](./konular/03-ip-adresleme-subnetting-ve-cidr.html) | IPv4/IPv6, Private/Public IP, Subnet Mask, CIDR hesaplama |
| 04 | **Yönlendirme, BGP, NAT & Firewall** | [04-yonlendirme-bgp-nat-portlar-ve-firewall.html](./konular/04-yonlendirme-bgp-nat-portlar-ve-firewall.html) | Switch vs Router, MAC & ARP, BGP, NAT/PAT, Portlar, Stateful/Stateless Firewall |
| 05 | **Taşıma Katmanı: TCP & UDP** | [05-tasima-katmani-tcp-udp-ve-el-sikisma.html](./konular/05-tasima-katmani-tcp-udp-ve-el-sikisma.html) | 3-Way Handshake, 4-Way Teardown, Flow/Congestion Control, TCP vs UDP |
| 06 | **DNS Sistemi ve Kayıt Türleri** | [06-dns-sistemi-ve-kayit-turleri.html](./konular/06-dns-sistemi-ve-kayit-turleri.html) | Recursive/Authoritative çözümleme, A/AAAA/CNAME/MX/TXT/NS/SOA/SRV, TTL, DNSSEC, DoH/DoT |
| 07 | **HTTP ve HTTPS (1.1 → 2 → 3)** | [07-http-ve-https-1-1-2-3-quic.html](./konular/07-http-ve-https-1-1-2-3-quic.html) | Request/Response, Metotlar (Idempotency), 1xx–5xx Kodlar, HTTP/2 & HTTP/3 QUIC |
| 08 | **TLS/SSL, Sertifikalar & Kriptografi** | [08-tls-ssl-sertifikalar-ve-kriptografi-temelleri.html](./konular/08-tls-ssl-sertifikalar-ve-kriptografi-temelleri.html) | Simetrik/Asimetrik, Hashing, X.509 & CA Zinciri, TLS 1.3, mTLS, HSTS |
| 09 | **Tarayıcılar ve Kritik Oluşturma Yolu** | [09-tarayicilar-ve-kritik-olusturma-yolu.html](./konular/09-tarayicilar-ve-kritik-olusturma-yolu.html) | DOM, CSSOM, Render Tree, Layout/Paint/Compositing, `async`/`defer`, Preload Scanner |
| 10 | **Durum Yönetimi, Önbellekleme & CORS** | [10-durum-yonetimi-onbellekleme-ve-cors.html](./konular/10-durum-yonetimi-onbellekleme-ve-cors.html) | Cookie (`HttpOnly`/`Secure`/`SameSite`), `Cache-Control`/`ETag`/`304`, SOP, CORS Preflight, CSP |
| 11 | **Domain, Hosting, Proxy, LB & CDN** | [11-domain-hosting-proxy-load-balancer-cdn.html](./konular/11-domain-hosting-proxy-load-balancer-cdn.html) | Registrar/NS, Forward vs Reverse Proxy (Nginx), Load Balancer algoritmaları, CDN & Anycast |
| 12 | **Gerçek Zamanlı İletişim & Güvenlik** | [12-gercek-zamanli-iletisim-ve-ag-guvenligi.html](./konular/12-gercek-zamanli-iletisim-ve-ag-guvenligi.html) | Polling, Long Polling, SSE, WebSocket, gRPC; MITM, DDoS, DNS Spoofing, XSS, CSRF, SSRF |

---

## Uygulamalı Lablar ve Değerlendirme (5 Rehber)

| # | Lab | Dosya | İçerik |
| --- | --- | --- | --- |
| 1 | **CLI Ağ Araçları** | [cli-ag-araclari.html](./lablar/cli-ag-araclari.html) | Windows PowerShell'de `ipconfig`, `ping`, `tracert`, `nslookup`, `curl.exe`, `netstat` |
| 2 | **DevTools Network Lab** | [devtools-network-lab.html](./lablar/devtools-network-lab.html) | Waterfall, `h2`/`h3`, TLS Security, `304`/Disk Cache, Slow 3G CRP analizi |
| 3 | **Wireshark Paket Analizi** | [wireshark-paket-analizi.html](./lablar/wireshark-paket-analizi.html) | Canlı DNS, TCP 3-Way Handshake, düz metin HTTP vs şifreli TLS yakalama |
| 4 | **Hata Teşhisi Senaryoları** | [hata-teshisi-senaryolari.html](./lablar/hata-teshisi-senaryolari.html) | CORS, `502` vs `504`, DNS yayılımı, TLS sertifika hatası, Refused vs Timeout |
| 5 | **Sınav ve Mülakat Soruları** | [sinav-ve-mulakat-sorulari.html](./lablar/sinav-ve-mulakat-sorulari.html) | 15 çoktan seçmeli soru + 8 teknik mülakat sorusu ve detaylı cevap anahtarı |

---

## Ödevler ve Sonraki Aşama (Phase 2)

- **Ödev Listesi (Markdown):** [ODEVLER.md](./ODEVLER.md)
- **Etkileşimli Ödev Takip (Tarayıcı):** [odevler.html](./odevler.html)
- **Phase 2 — HTML5 Rehberleri:** [../phase2-html-css-javascript-framework/html/README.md](../phase2-html-css-javascript-framework/html/README.md) ([HTML Dizini](../phase2-html-css-javascript-framework/html/index.html))
- **Phase 2 — CSS Rehberleri:** [../phase2-html-css-javascript-framework/css/README.md](../phase2-html-css-javascript-framework/css/README.md) ([CSS Dizini](../phase2-html-css-javascript-framework/css/index.html))
- **Phase 2 — JavaScript Rehberleri:** [../phase2-html-css-javascript-framework/javascript/README.md](../phase2-html-css-javascript-framework/javascript/README.md) ([JS Dizini](../phase2-html-css-javascript-framework/javascript/index.html))
