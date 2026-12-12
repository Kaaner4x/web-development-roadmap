# HTML5 Sıfırdan İleri Seviyeye Adım Adım Ödev Listesi

Bu çalışma programı, **HTML5'e tamamen sıfırdan başlayıp** kullanımdan kaldırılmış (deprecated) eski etiketler hariç **modern ve deneysel 114 HTML etiketinin tamamını** (Kategori 1–9) somut örnek içerikler ve hedef formatlarla uygulayarak öğrenmen için hazırlanmıştır.

> **Etkileşimli Takip Sayfası:** Solda sade liste, sağda seçili ödev ve otomatik kayıt (`localStorage`) için **[odevler.html](./odevler.html)** dosyasını tarayıcında açabilirsin.  
> **Etiket Rehberleri:** Tüm rehberlerin ana dizini için **[index.html](./index.html)** veya **[README.md](./README.md)** dosyasına göz atabilirsin.

---

## Çalışma Kuralları

1. **Sırayla İlerle:** Zaman veya gün kısıtı yoktur. Bir adımın kabul kriterlerini tamamen bitirmeden sonraki adıma geçme.
2. **Önce Oku, Sonra Kodla:** Ödevdeki rehber linklerini tarayıcıda incele, ardından hedef formatı editöründe sıfırdan kendin yaz.
3. **Çözüm Klasörü:** Çözümlerini `odev-cozumlerim/modul-0/` … `odev-cozumlerim/bitirme-projesi/` yapısında tutabilirsin.
4. **Doğrulama:** Her `.html` dosyanı [W3C Validator](https://validator.w3.org/#validate_by_input) ile kontrol et (**0 hata** hedefle) ve fareye dokunmadan `Tab` / `Enter` ile test et.
5. **CSS / JS Kuralı:** Temel odak semantik HTML'dir; `<style>`, `<script>`, `<canvas>`, `<dialog>`, `<template>`, `<slot>`, `<custom-element>`, `<output>` ödevlerinde temel düzeyde CSS/JS yazman beklenir.

---

## Modül 0: Hazırlık, Kök ve Belge Üstverisi

### Adım 0.1 — İlk Geçerli HTML5 Belgesi ve Temel Üstveriler

* **Dosya:** `odev-cozumlerim/modul-0/ilk-sayfam.html`
* **Önce Okunacak Rehberler:** [`<html>`](./html.html) · [`<head>`](./head.html) · [`<title>`](./title.html) · [`<meta>`](./meta.html)
* **Görev:** Emmet kısayolu kullanmadan, tamamen elle yazarak aşağıdaki bilgileri içeren ilk geçerli HTML5 belgeni oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Tarayıcı Sekmesi Başlığı (<title>):
  Emir — İlk HTML5 Sayfam

<head> İçinde Olması Gerekenler:
  • Karakter seti : UTF-8
  • Viewport      : width=device-width, initial-scale=1.0
  • Açıklama      : "Sıfırdan HTML5 öğrenirken yazdığım ilk web sayfası."
  • Yazar         : Kendi adın

Sayfa Gövdesi (<body>):
  Merhaba Dünya!
  Türkçe karakter testi: ğ ü ş ı ö ç — Ğ Ü Ş İ Ö Ç
```

**Kabul Kriterleri:**
- [ ] Belgenin ilk satırında <!DOCTYPE html> bildirimi yer alıyor.
- [ ] <html lang="tr"> niteliği doğru tanımlandı.
- [ ] <head> içinde charset="UTF-8", viewport, description ve author meta etiketleri var.
- [ ] <title> tarayıcı sekmesinde "Emir — İlk HTML5 Sayfam" (veya kendi adınla) görünüyor.
- [ ] W3C Validator üzerinden 0 hata ile doğrulandı.

* **Erişilebilirlik & SEO:** lang="tr" niteliği ekran okuyucuların doğru telaffuz motorunu seçmesini sağlar.
* **İpucu & Sık Hata:** <meta charset="UTF-8"> etiketini <head> içinde en üst satıra koy; aksi hâlde Türkçe karakterler bozulabilir.
* **Bonus Görev:** Open Graph (og:title, og:description, og:type) ve theme-color meta etiketlerini ekle.

### Adım 0.2 — Harici Kaynaklar, Temel URL ve Belge İçi Stil

* **Dosya:** `odev-cozumlerim/modul-0/kaynaklar.html (+ stil.css, base-deneme.html)`
* **Önce Okunacak Rehberler:** [`<link>`](./link-tag.html) · [`<base>`](./base.html) · [`<style>`](./style.html)
* **Görev:** İki ayrı dosya oluşturarak harici CSS, favicon, belge içi stil ve <base> etiketinin etkisini birebir test et.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) kaynaklar.html + stil.css:
  • stil.css dosyasında: body arka planı #f8fafc, yazı rengi #1e293b olsun.
  • kaynaklar.html içinde <link rel="stylesheet" href="stil.css"> ile bağla.
  • <link rel="icon"> ile tarayıcı sekmesine bir simge ekle.
  • <style> içinde h1 rengini lacivert (#1d4ed8) yap.

2) base-deneme.html:
  • <head> içine: <base href="https://developer.mozilla.org/en-US/docs/Web/HTML/Element/" target="_blank">
  • <body> içine 3 göreceli link yaz:
      <a href="a">a etiketi</a>
      <a href="img">img etiketi</a>
      <a href="table">table etiketi</a>
  • Linklere tıklayıp MDN sayfalarının yeni sekmede açıldığını doğrula.
```

**Kabul Kriterleri:**
- [ ] <link rel="stylesheet" href="stil.css"> ile harici CSS başarıyla yüklendi.
- [ ] <link rel="icon" ...> ile tarayıcı sekmesi ikonu tanımlandı.
- [ ] <style> bloğu <head> içinde geçerli CSS kurallarıyla çalışıyor.
- [ ] base-deneme.html içindeki göreceli linkler MDN dokümanlarını yeni sekmede açıyor.

* **Erişilebilirlik & SEO:** <link rel="canonical" href="..."> etiketinin SEO'da kopya içerik sorununu nasıl çözdüğünü incele.
* **İpucu & Sık Hata:** <base> etiketi #bolum gibi sayfa içi çapa bağlantılarını da etkiler; bu yüzden ayrı bir test dosyasında denemek en güvenlisidir.
* **Bonus Görev:** <link rel="preconnect"> veya <link rel="preload"> ile harici bir yazı tipi için yükleme optimizasyonu ekle.

### Mini Proje 0 — SEO & Sosyal Medya Uyumlu Kişisel Kartvizit İskeleti

* **Dosya:** `odev-cozumlerim/modul-0/mini-proje-kartvizit.html`
* **Önce Okunacak Rehberler:** [`<html>`](./html.html) · [`<head>`](./head.html) · [`<title>`](./title.html) · [`<base>`](./base.html) · [`<link>`](./link-tag.html) · [`<meta>`](./meta.html) · [`<style>`](./style.html)
* **Görev:** Modül 0 etiketlerinin tamamını kullanarak aşağıdaki kart görünümünde tek dosyalık bir dijital kartvizit hazırla.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
+----------------------------------------------+
|  [Sekme İkonu] Adın Soyadın — Dijital Kart   |
+----------------------------------------------+
|                                              |
|          ADIN SOYADIN                        |
|          Web Geliştirici Adayı               |
|                                              |
|   "HTML5, CSS ve JavaScript öğreniyorum."    |
|                                              |
|   E-posta : ornek@mail.com                   |
|   GitHub  : github.com/kullaniciadin         |
|   Konum   : İstanbul, Türkiye                |
|                                              |
+----------------------------------------------+
* <style> ile kartı sayfada ortala (max-width: 480px),
  ince kenarlık ve rahat satır aralığı ver.
```

**Kabul Kriterleri:**
- [ ] DOCTYPE, html lang, head, title, meta (charset, viewport, description, author, OG), link ve style eksiksiz kullanıldı.
- [ ] DevTools cihaz simülatöründe hem mobil hem masaüstünde taşma olmadan okunuyor.
- [ ] W3C Validator: 0 hata.

* **Erişilebilirlik & SEO:** Metin ile arka plan arasında yeterli renk kontrastı olduğuna dikkat et.
* **İpucu & Sık Hata:** Harici CSS dosyası ile <style> bloğunun öncelik sırasını (hangisi alttaysa o kazanır) test et.
* **Bonus Görev:** <meta name="color-scheme" content="light dark"> ekleyip prefers-color-scheme ile koyu tema desteği yaz.

---

## Modül 1: Bölümleme ve Semantik Yapı

### Adım 1.1 — Sayfa İskeleti ve Landmark Bölgeleri

* **Dosya:** `odev-cozumlerim/modul-1/iskelet.html`
* **Önce Okunacak Rehberler:** [`<body>`](./body.html) · [`<header>`](./header.html) · [`<nav>`](./nav.html) · [`<main>`](./main.html) · [`<footer>`](./footer.html)
* **Görev:** Hiç <div> kullanmadan, yalnızca HTML5 landmark etiketleriyle aşağıdaki sayfa çatısını kur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
+---------------------------------------------------+
| <header>                                          |
|   Site Adı: "TeknoGünlük"                         |
|   <nav aria-label="Ana gezinme">                  |
|     Ana Sayfa | Makaleler | Hakkında | İletişim   |
|   </nav>                                          |
+---------------------------------------------------+
| <main>                                            |
|   Başlık: "Web Geliştirmeye Hoş Geldiniz"         |
|   2 kısa tanıtım paragrafı                        |
+---------------------------------------------------+
| <footer>                                          |
|   © 2026 TeknoGünlük — Tüm hakları saklıdır.      |
+---------------------------------------------------+
```

**Kabul Kriterleri:**
- [ ] Sayfada yalnızca bir adet görünür <main> elementi var.
- [ ] <header>, <nav>, <main> ve <footer> hiyerarşik olarak doğru yerleştirildi.
- [ ] <nav> etiketine aria-label="Ana gezinme" eklendi.
- [ ] DevTools Accessibility ağacında banner, navigation, main ve contentinfo rolleri doğrulandı.

* **Erişilebilirlik & SEO:** Ekran okuyucu kullanıcıları sayfa içinde doğrudan landmark bölgeleri arasında zıplayabilir.
* **İpucu & Sık Hata:** <main> elementini <article>, <aside>, <footer>, <header> veya <nav> içine koyma.
* **Bonus Görev:** Klavye kullanıcıları için "Ana içeriğe geç" (<a href="#ana-icerik">) bağlantısı ekle.

### Adım 1.2 — Başlık Hiyerarşisi ve İçerik Gruplama

* **Dosya:** `odev-cozumlerim/modul-1/blog-yapisi.html`
* **Önce Okunacak Rehberler:** [`<h1>–<h6>`](./heading.html) · [`<hgroup>`](./hgroup.html) · [`<section>`](./section.html) · [`<article>`](./article.html) · [`<aside>`](./aside.html)
* **Görev:** Aşağıdaki başlık hiyerarşisine ve blok düzenine sahip bir blog yazısı sayfası oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
<main>
  <article>
    <hgroup>
      <h1>Semantik HTML Neden Önemlidir?</h1>
      <p>Erişilebilirlik ve SEO için doğru etiket seçimi</p>
    </hgroup>

    <section>
      <h2>1. Tarayıcı ve Ekran Okuyucu Desteği</h2>
      <h3>1.1 Landmark Rolleri</h3>
      <h4>Klavye Kullanıcılarına Faydaları</h4>
    </section>

    <section>
      <h2>2. Arama Motoru Optimizasyonu (SEO)</h2>
      <h3>2.1 Başlık Hiyerarşisi</h3>
    </section>
  </article>

  <aside>
    <h2>İlgili Yazılar</h2>
    (3 adet örnek yazı başlığı)
  </aside>
</main>
```

**Kabul Kriterleri:**
- [ ] Başlık seviyeleri atlama yapmadan ilerliyor (h1 → h2 → h3 → h4).
- [ ] Her <section> kendi başlık etiketini içeriyor.
- [ ] <article> tek başına paylaşılsa bile anlamlı bir içerik barındırıyor.
- [ ] <hgroup> ve <aside> semantik rollerine uygun kullanıldı.

* **Erişilebilirlik & SEO:** Başlık etiketlerini asla yazı boyutu için seçme; yalnızca belge anahat (outline) hiyerarşisi için kullan.
* **İpucu & Sık Hata:** Sırf stil veya kutu sarmak için <section> değil <div> kullan.
* **Bonus Görev:** Ana <article> içinde 2 adet okuyucu yorumunu iç içe <article> bloklarıyla ekle.

### Adım 1.3 — İletişim Bilgisi ve Semantik Arama Bölümü

* **Dosya:** `odev-cozumlerim/modul-1/iletisim-arama.html`
* **Önce Okunacak Rehberler:** [`<address>`](./address.html) · [`<search>`](./search.html)
* **Görev:** Aşağıdaki iki bileşeni tek bir sayfada semantik kurallara tam uyarak oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Üst Kısımda Arama Bölgesi (<search>):
  +-----------------------------------------+
  | Site içi ara: [____________] [Ara]      |
  +-----------------------------------------+

2) Makale Altında Yazar İletişim Kutusu (<address>):
  Yazar: Ayşe Yılmaz
  E-posta: ayse@ornek.com (mailto: linki)
  GitHub : github.com/ayse

3) Sayfa <footer> İçinde Site İletişim (<address>):
  Editör Masası: editor@teknogunluk.com
  Telefon      : +90 212 000 00 00 (tel: linki)
```

**Kabul Kriterleri:**
- [ ] <search> etiketi arama veya filtreleme bölgesini kapsıyor.
- [ ] <address> yalnızca yazar veya site sahibi iletişim bilgileri için kullanıldı.
- [ ] <address> içine h1–h6, section veya footer gibi yasaklı etiketler konulmadı.

* **Erişilebilirlik & SEO:** Birden fazla <search> bölgesi kullanırsan her birini aria-label ile ayırt et.
* **İpucu & Sık Hata:** <address> rastgele fiziksel adres göstermek için değil, en yakın <article> veya <body> sahibinin iletişim bilgisi içindir.
* **Bonus Görev:** Hem site geneli arama hem de makale içi filtreleme için iki ayrı <search> bölgesi kur.

### Mini Proje 1 — Çok Bölümlü Teknoloji Haber / Blog Sayfası İskeleti

* **Dosya:** `odev-cozumlerim/modul-1/mini-proje-haber-sitesi.html`
* **Önce Okunacak Rehberler:** [`<body>`](./body.html) · [`<header>`](./header.html) · [`<footer>`](./footer.html) · [`<main>`](./main.html) · [`<nav>`](./nav.html) · [`<section>`](./section.html) · [`<article>`](./article.html) · [`<aside>`](./aside.html) · [`<h1>–<h6>`](./heading.html) · [`<hgroup>`](./hgroup.html) · [`<address>`](./address.html) · [`<search>`](./search.html)
* **Görev:** Modül 1'deki 12 etiketin tamamını kullanarak aşağıdaki yerleşime sahip bir teknoloji haber sayfası oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
+---------------------------------------------------------+
| <header>  TEKNO HABER   [Ana Sayfa] [Yapay Zeka] [Web]  |
|           <search> [Haberlerde ara...] [Ara] </search>  |
+------------------------------------+--------------------+
| <main>                             | <aside>            |
|  <article>                         |  En Çok Okunanlar  |
|   <hgroup>                         |  1. Haber Başlığı  |
|     <h1>Ana Haber Başlığı</h1>     |  2. Haber Başlığı  |
|     <p>Spot alt başlık</p>         |  3. Haber Başlığı  |
|   </hgroup>                        |                    |
|   <section><h2>Gelişme 1</h2>      |  Editör Notu       |
|   <section><h2>Gelişme 2</h2>      |                    |
|   <section><h2>Sonuç</h2>          |                    |
|   <address>Muhabir iletişimi</addr>|                    |
|  </article>                        |                    |
+------------------------------------+--------------------+
| <footer> © 2026 Tekno Haber · <address>İletişim</addr>  |
+---------------------------------------------------------+
```

**Kabul Kriterleri:**
- [ ] Modül 1'deki 12 etiketin tamamı semantik olarak doğru yerde kullanıldı.
- [ ] Gereksiz div yığını ("div soup") yok.
- [ ] Başlık hiyerarşisi kesintisiz ve W3C Validator: 0 hata.

* **Erişilebilirlik & SEO:** DevTools Accessibility sekmesinde tüm landmark bölgelerinin doğru listelendiğini kontrol et.
* **İpucu & Sık Hata:** İçerik yazarken gerçekçi Türkçe başlık ve paragraflar kullanmak semantik kararları kolaylaştırır.
* **Bonus Görev:** <style> ile temel 2 sütunlu (ana içerik + yan sütun) bir görünüm ekle.

---

## Modül 2: Metin İçeriği ve Listeler

### Adım 2.1 — Paragraflar, Ayrıcılar, Alıntılar ve Ön Biçimli Metin

* **Dosya:** `odev-cozumlerim/modul-2/metin-bloklari.html`
* **Önce Okunacak Rehberler:** [`<p>`](./paragraph.html) · [`<hr>`](./hr.html) · [`<pre>`](./pre.html) · [`<blockquote>`](./blockquote.html) · [`<div>`](./div.html)
* **Görev:** Aşağıdaki 4 bölümü içeren bir "Geliştirici Notları" sayfası oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Bölüm 1 (<p>):
  2 paragraflık kısa giriş yazısı.

--- (<hr> tematik ayrıcı) ---

Bölüm 2 (<blockquote> — cite="https://www.w3.org/"):
  "Web'in gücü evrenselliğindedir. Engellilik durumuna bakılmaksızın
   herkesin erişimi temel bir özelliktir." — Tim Berners-Lee

Bölüm 3 (<pre>):
  İstemci (Tarayıcı) ---> HTTP İsteği ---> Sunucu
  İstemci (Tarayıcı) <--- HTML Yanıtı <--- Sunucu

Bölüm 4 (<div> bilgi kartı):
  Kenarlıklı bir kutu içinde "Günün Notu: Boşluk için <br> değil CSS kullan."
```

**Kabul Kriterleri:**
- [ ] <hr> dekoratif çizgi olarak değil, tematik konu değişiminde kullanıldı.
- [ ] <blockquote> üzerinde cite="https://..." niteliği var.
- [ ] <pre> içinde girinti ve satır sonları korunuyor.
- [ ] <p> içine blok seviye etiket yerleştirilmedi.

* **Erişilebilirlik & SEO:** Boşluk oluşturmak için boş <p></p> etiketi ekleme; ekran okuyucular boş paragraflarda duraklayabilir.
* **İpucu & Sık Hata:** <pre> içinde HTML kodu göstereceksen < ve > işaretlerini &lt; ve &gt; olarak yaz.
* **Bonus Görev:** <blockquote> altına alıntının kaynağını belirten bir <figcaption> ile <figure> yapısı kur.

### Adım 2.2 — Sırasız, Sıralı ve Menü Listeleri

* **Dosya:** `odev-cozumlerim/modul-2/listeler.html`
* **Önce Okunacak Rehberler:** [`<ul>`](./ul.html) · [`<ol>`](./ol.html) · [`<li>`](./li.html) · [`<menu>`](./menu.html)
* **Görev:** Aşağıdaki 4 listeyi tek sayfada birebir oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Sırasız Liste (<ul> — iç içe liste dahil):
  • Meyveler
      - Elma
      - Muz
  • Sebzeler
      - Domates
      - Salatalık

2) Sıralı Liste (<ol start="3">):
  3. Projeyi indir
  4. index.html dosyasını aç
  5. Tarayıcıda test et

3) Tersten Sıralı Liste (<ol reversed>):
  3. Bronz Madalya
  2. Gümüş Madalya
  1. Altın Madalya

4) Araç Çubuğu (<menu>):
  [ Kaydet ]  [ Paylaş ]  [ Yazdır ]  [ Sil ]  (her biri <li><button>)
```

**Kabul Kriterleri:**
- [ ] <ul>, <ol> ve <menu> etiketlerinin doğrudan çocukları yalnızca <li> elementleri.
- [ ] İç içe liste doğru şekilde bir <li> elementinin içine yerleştirildi.
- [ ] <ol> üzerinde start ve reversed nitelikleri kullanıldı.
- [ ] <menu> etkileşimli komut/araç çubuğu listesi olarak kuruldu.

* **Erişilebilirlik & SEO:** Ekran okuyucular listelerde "Liste, 5 öğe" bilgisini otomatik anons eder.
* **İpucu & Sık Hata:** <ul> içine doğrudan alt <ul> açmak geçersiz HTML'dir; her zaman bir <li> içine aç.
* **Bonus Görev:** <menu> butonlarına küçük bir <script> ekleyip seçilen komutu sayfada göster.

### Adım 2.3 — Tanım Listeleri ve Açıklamalı Figürler

* **Dosya:** `odev-cozumlerim/modul-2/sozluk-ve-figurler.html`
* **Önce Okunacak Rehberler:** [`<dl>`](./dl.html) · [`<dt>`](./dt.html) · [`<dd>`](./dd.html) · [`<figure>`](./figure.html) · [`<figcaption>`](./figcaption.html)
* **Görev:** Aşağıdaki Web Terimleri Sözlüğü'nü (<dl>) ve 2 adet açıklamalı figürü (<figure>) oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Terimler Sözlüğü (<dl>):
  HTML   → Web sayfalarının yapısını tanımlayan işaretleme dili.
  CSS    → Web sayfalarının görsel stilini ve düzenini belirleyen dil.
  DOM    → Belge Nesne Modeli; HTML'in bellekteki ağaç temsili.
  HTTP / HTTPS → (2 <dt>, 1 ortak <dd>) Web'de veri aktarım protokolleri.
  API    → (1 <dt>, 2 ayrı <dd>)
           1. Yazılımların birbiriyle konuşmasını sağlayan arayüz.
           2. Web servislerinin sunduğu uç noktalar bütünü.

2) Figür 1 (<figure> + <pre> + <figcaption>):
  İçerik  : 3 satırlık basit HTML iskeleti (<pre> içinde)
  Başlık  : "Şekil 1: En temel HTML5 belge yapısı"

3) Figür 2 (<figure> + <blockquote> + <figcaption>):
  İçerik  : Kısa bir yazılım mühendisliği sözü
  Başlık  : "Alıntı: Martin Fowler"
```

**Kabul Kriterleri:**
- [ ] <dl> içinde en az 5 terim (<dt>) ve açıklama (<dd>) var.
- [ ] Hem çoklu <dt> → tek <dd> hem de tek <dt> → çoklu <dd> eşleşmesi yapıldı.
- [ ] <figure> kod bloğu ve alıntı için kullanıldı.
- [ ] <figcaption>, <figure> içinde ilk veya son çocuk olarak yer alıyor.

* **Erişilebilirlik & SEO:** <figure> + <figcaption> ilişkisi içeriğin başlığını programatik olarak bağlar.
* **İpucu & Sık Hata:** HTML5'te <dl> içinde terim-açıklama çiftlerini stil için <div> ile gruplamak geçerlidir.
* **Bonus Görev:** Bir kitap künye kartını (Yazar, Yıl, Sayfa, Yayınevi) <dl> içinde <div> gruplarıyla tasarla.

### Mini Proje 2 — Yemek Tarifi ve Mutfak Terimleri Sözlüğü Sayfası

* **Dosya:** `odev-cozumlerim/modul-2/mini-proje-tarif.html`
* **Önce Okunacak Rehberler:** [`<p>`](./paragraph.html) · [`<hr>`](./hr.html) · [`<pre>`](./pre.html) · [`<blockquote>`](./blockquote.html) · [`<div>`](./div.html) · [`<ol>`](./ol.html) · [`<ul>`](./ul.html) · [`<li>`](./li.html) · [`<menu>`](./menu.html) · [`<dl>`](./dl.html) · [`<dt>`](./dt.html) · [`<dd>`](./dd.html) · [`<figure>`](./figure.html) · [`<figcaption>`](./figcaption.html)
* **Görev:** Modül 2'deki 14 etiketin tamamını kullanarak aşağıdaki düzende "Ev Yapımı Mercimek Çorbası" tarif sayfasını oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Başlık      : Ev Yapımı Kırmızı Mercimek Çorbası
Araç Çubuğu : (<menu>) [Tarifi Yazdır] [Favoriye Ekle] [Paylaş]
Giriş       : (<p>) 2 cümlelik tanıtım + (<div>) Porsiyon/Süre özet kutusu
Malzemeler  : (<ul>) 6 malzeme (alt liste ile "Üzeri İçin: Tereyağı, Nane, Pul Biber")
Yapılışı    : (<ol>) 5 numaralı adım
--- (<hr>) ---
Şefin Notu  : (<figure> + <blockquote> + <figcaption>)
Ölçü Tablosu: (<figure> + <pre> + <figcaption>)
              1 Su Bardağı  = 200 ml
              1 Yemek Kaş.  =  15 ml
              1 Çay Kaşığı  =   5 ml
Sözlük      : (<dl>) "Meyane", "Kısık Ateş", "Sotelemek" terimleri
```

**Kabul Kriterleri:**
- [ ] Modül 2'deki 14 etiketin tamamı geçerli ve semantik biçimde kullanıldı.
- [ ] Modül 1'deki sayfa iskeleti (header, main, article, section, footer) korundu.
- [ ] W3C Validator: 0 hata.

* **Erişilebilirlik & SEO:** Malzemeler ve adımlar doğru liste türleriyle ayrıştırıldı.
* **İpucu & Sık Hata:** Sırası önemli olan yapılış aşamaları için <ol>, sırası önemsiz malzemeler için <ul> kullan.
* **Bonus Görev:** İç içe listelerle malzemeleri "Çorba İçin" ve "Sos İçin" alt kategorilerine ayır.

---

## Modül 3: Satır İçi Metin Anlambilimi ve Düzenlemeler

### Adım 3.1 — Bağlantılar, Satır Sonları ve Temel Metin Vurguları

* **Dosya:** `odev-cozumlerim/modul-3/baglantilar-ve-vurgu.html`
* **Önce Okunacak Rehberler:** [`<a>`](./link.html) · [`<br>`](./br.html) · [`<wbr>`](./wbr.html) · [`<strong>`](./strong.html) · [`<em>`](./em.html) · [`<b>`](./b.html) · [`<i>`](./i.html) · [`<u>`](./u.html) · [`<small>`](./small.html) · [`<span>`](./span.html)
* **Görev:** Aşağıdaki 4 mini bloğu tek sayfada oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Bağlantı Türleri (<a>):
  • Dış link (yeni sekmede): MDN HTML Dokümantasyonu (target="_blank" rel="noopener noreferrer")
  • Sayfa içi çapa         : "İletişim bölümüne git" (#iletisim)
  • E-posta                : info@ornek.com (mailto:)
  • Telefon                : +90 555 000 00 00 (tel:)
  • İndirme                : "Örnek Notu İndir" (download niteliği)

2) Satır Kırılmaları (<br> ve <wbr>):
  • 4 dizelik bir şiir kıtası (<br> ile)
  • Çok uzun bir URL: https://ornek.com/<wbr>dokumanlar/<wbr>html5/<wbr>satir-ici-etiketler

3) Vurgu Farkları:
  • <strong>: "Dikkat: Kaydedilmemiş veriler silinecektir!"
  • <em>    : "Ben bunu <em>bugün</em> bitirmeliyim, yarın değil."
  • <b>     : "Bu derste <b>HTML</b> ve <b>CSS</b> kavramlarını işliyoruz."
  • <i>     : "Bu geminin adı <i>Titanic</i> idi."
  • <u>     : "Cümlede <u>yanlıs</u> yazılmış kelime işaretlendi."
  • <span>  : Bir kelimenin rengini <span> ile vurgula.

4) Alt Dipnot (<small>):
  "* Fiyatlara %20 KDV dahildir."
```

**Kabul Kriterleri:**
- [ ] target="_blank" kullanılan dış bağlantılarda rel="noopener noreferrer" var.
- [ ] "Buraya tıklayın" gibi anlamsız link metni yok.
- [ ] strong vs b ve em vs i arasındaki anlamsal fark doğru örneklendi.
- [ ] <br> yalnızca şiir veya adres gibi anlamlı satır kırılmasında kullanıldı.

* **Erişilebilirlik & SEO:** Yeni sekmede açılan bağlantıları metinle kullanıcıya bildir (ör. "(yeni sekmede açılır)").
* **İpucu & Sık Hata:** <u> etiketini linklerle karıştırılmaması için altını çizme süsü olarak değil, özel ek açıklama/yazım hatası için kullan.
* **Bonus Görev:** Sayfa içi 4 bölüme atlayan ve her bölümden "Yukarı dön" bağlantısı olan İçindekiler listesi ekle.

### Adım 3.2 — Teknik Dokümantasyon ve Bilimsel Metin Etiketleri

* **Dosya:** `odev-cozumlerim/modul-3/teknik-rehber.html`
* **Önce Okunacak Rehberler:** [`<code>`](./code.html) · [`<kbd>`](./kbd.html) · [`<samp>`](./samp.html) · [`<var>`](./var.html) · [`<sub>`](./sub.html) · [`<sup>`](./sup.html) · [`<abbr>`](./abbr.html) · [`<dfn>`](./dfn.html)
* **Görev:** Aşağıdaki teknik rehber cümlelerini ilgili etiketlerle birebir işaretle.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Terminal Bölümü:
  • Komut (<code>)  : Terminale "git status" yazın.
  • Kısayol (<kbd>) : İşlemi durdurmak için Ctrl + C tuşlarına basın.
  • Çıktı (<samp>)  : Terminal çıktısı: "On branch main — nothing to commit"

2) Matematik ve Kimya Bölümü:
  • Değişken (<var>) : Bir dikdörtgenin alanı a × b formülüyle bulunur.
  • Alt indis (<sub>): Suyun kimyasal formülü H2O, karbondioksit CO2'dir.
  • Üst indis (<sup>): Einstein denklemi E = mc2 ve 2^10 = 1024.

3) Kısaltma ve Tanım:
  • <abbr title="HyperText Markup Language">HTML</abbr>
  • <dfn>DOM</dfn>, tarayıcının HTML belgesinden ürettiği nesne ağacıdır.
```

**Kabul Kriterleri:**
- [ ] 8 etiketin tamamı gerçek teknik cümleler içinde doğru semantikle kullanıldı.
- [ ] <abbr title="..."> üzerinde tam açılım yazılı.
- [ ] <pre><code>...</code></pre> ile çok satırlı bir kod bloğu oluşturuldu.

* **Erişilebilirlik & SEO:** Kısaltmaların ilk kullanımında hem açık hâlini yazmak hem <abbr title="..."> kullanmak dokunmatik cihaz kullanıcılarına da yardımcı olur.
* **İpucu & Sık Hata:** <dfn> yalnızca terimin tanımlandığı ilk paragrafta kullanılır; sonraki geçişlerde tekrar sarılmaz.
* **Bonus Görev:** <dfn id="dom-tanimi"> oluşturup ilerleyen bir paragraftan <a href="#dom-tanimi"> ile geri bağlantı ver.

### Adım 3.3 — Alıntılar, Zaman, Veri ve Metin Düzenlemeleri

* **Dosya:** `odev-cozumlerim/modul-3/duzenlemeler-ve-veri.html`
* **Önce Okunacak Rehberler:** [`<cite>`](./cite.html) · [`<q>`](./q.html) · [`<time>`](./time.html) · [`<data>`](./data.html) · [`<mark>`](./mark.html) · [`<s>`](./s.html) · [`<del>`](./del.html) · [`<ins>`](./ins.html)
* **Görev:** Aşağıdaki ürün kampanya kartını ve kitap değerlendirmesini ilgili etiketlerle oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Ürün Kampanya Kartı:
  • Ürün Adı   : Mekanik Klavye (Stok Kodu: <data value="SKU-4092">KL-4092</data>)
  • Eski Fiyat : <s>2.499 TL</s>  →  Yeni Fiyat: 1.899 TL
  • Kampanya   : <time datetime="2026-12-31">31 Aralık 2026</time> tarihine kadar geçerli.
  • Arama Vurgu: "Kablosuz <mark>mekanik</mark> klavye, Türkçe Q dizilimli."

2) Kitap İncelemesi ve Revizyon:
  • Eser (<cite>) : Temiz Kod (Clean Code) kitabında yazar şöyle der:
  • Alıntı (<q>)  : Kod, yazıldığından çok daha fazla okunur.
  • Revizyon      : Teslim süresi <del datetime="2026-12-01">5 iş günü</del>
                    <ins datetime="2026-12-05">2 iş günü</ins> olarak güncellendi.
```

**Kabul Kriterleri:**
- [ ] <time datetime="YYYY-MM-DD"> geçerli ISO 8601 formatında.
- [ ] <data value="..."> makine okunabilir değer içeriyor.
- [ ] <s> (güncel olmayan) ile <del> (belgeden silinen) doğru ayrıştırıldı.
- [ ] <q> içine manuel tırnak işareti konulmadı.

* **Erişilebilirlik & SEO:** <del> ve <ins> değişikliklerini ekran okuyucuların her zaman varsayılan olarak anons etmediğini bil.
* **İpucu & Sık Hata:** <cite> kişi adı için değil, kitap/film/makale gibi eser başlıkları için kullanılır.
* **Bonus Görev:** Bir doküman maddesinde datetime niteliğiyle 3 farklı revizyon satırı ekle.

### Adım 3.4 — Çok Dilli Metin Yönü ve Fonetik Ek Açıklamalar

* **Dosya:** `odev-cozumlerim/modul-3/cok-dilli-metin.html`
* **Önce Okunacak Rehberler:** [`<bdi>`](./bdi.html) · [`<bdo>`](./bdo.html) · [`<ruby>`](./ruby.html) · [`<rt>`](./rt.html) · [`<rp>`](./rp.html)
* **Görev:** Aşağıdaki 3 çok dilli örneği tek sayfada oluştur ve tarayıcıdaki farkı gözlemle.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Skor Listesi (<bdi> karşılaştırması):
  • <bdi> OLMADAN: Kullanıcı إيان: 90 puan   (sayının yer değiştirdiğini gör!)
  • <bdi> İLE    : Kullanıcı <bdi>إيان</bdi>: 90 puan

2) Yön Ters Çevirme (<bdo>):
  • Normal : MERHABA HTML
  • <bdo dir="rtl">MERHABA HTML</bdo>  →  LMTH ABAHREM

3) Fonetik Ek Açıklama (<ruby>, <rt>, <rp>):
  • 漢 (kan) 字 (ji)   — <ruby>漢<rp>(</rp><rt>kan</rt><rp>)</rp>字<rp>(</rp><rt>ji</rt><rp>)</rp></ruby>
  • 東京 (Tōkyō)
```

**Kabul Kriterleri:**
- [ ] <bdi> kullanılan ve kullanılmayan iki satır karşılaştırmalı gösterildi.
- [ ] <bdo> üzerinde dir="rtl" veya dir="ltr" niteliği tanımlandı.
- [ ] <ruby> içinde <rp>(</rp><rt>...</rt><rp>)</rp> fallback yapısı eksiksiz kuruldu.

* **Erişilebilirlik & SEO:** Farklı dildeki kelimelere lang="ja" veya lang="ar" eklemek ekran okuyucu telaffuzunu iyileştirir.
* **İpucu & Sık Hata:** <bdo> etiketi dir niteliği olmadan hiçbir etki göstermez.
* **Bonus Görev:** Bir dil öğrenme kartında 3 farklı Japonca/Çince kelimenin okunuşunu <ruby> ile göster.

### Mini Proje 3 — Sürüm Notları (Changelog) ve Çok Dilli Teknik Makale

* **Dosya:** `odev-cozumlerim/modul-3/mini-proje-teknik-makale.html`
* **Önce Okunacak Rehberler:** [`<a>`](./link.html) · [`<abbr>`](./abbr.html) · [`<b>`](./b.html) · [`<bdi>`](./bdi.html) · [`<bdo>`](./bdo.html) · [`<br>`](./br.html) · [`<cite>`](./cite.html) · [`<code>`](./code.html) · [`<data>`](./data.html) · [`<dfn>`](./dfn.html) · [`<em>`](./em.html) · [`<i>`](./i.html) · [`<kbd>`](./kbd.html) · [`<mark>`](./mark.html) · [`<q>`](./q.html) · [`<ruby>`](./ruby.html) · [`<rt>`](./rt.html) · [`<rp>`](./rp.html) · [`<s>`](./s.html) · [`<samp>`](./samp.html) · [`<small>`](./small.html) · [`<span>`](./span.html) · [`<strong>`](./strong.html) · [`<sub>`](./sub.html) · [`<sup>`](./sup.html) · [`<time>`](./time.html) · [`<u>`](./u.html) · [`<var>`](./var.html) · [`<wbr>`](./wbr.html) · [`<del>`](./del.html) · [`<ins>`](./ins.html)
* **Görev:** Modül 3'teki 31 etiketin tamamını aşağıdaki 4 bölümden oluşan "KaanCLI v2.0 Sürüm Notları" sayfasında birleştir.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Bölüm 1 — Sürüm Özeti:
  Yayın tarihi (<time>), sürüm kodu (<data>), eski/yeni lisans fiyatı (<s>),
  önemli uyarı (<strong>, <em>, <mark>), kısaltma (<abbr>) ve terim tanımı (<dfn>).

Bölüm 2 — Kurulum & Komutlar:
  Komut (<code>), kısayol (<kbd>), çıktı (<samp>), parametre (<var>),
  performans formülü O(n^2) (<sup>) ve H2O örneği (<sub>), uzun URL (<wbr>).

Bölüm 3 — Değişiklik Geçmişi:
  Silinen/eklenen özellikler (<del>, <ins>), kitap referansı (<cite>, <q>),
  teknik terimler (<b>, <i>, <u>, <span>, <small>, <br>, <a>).

Bölüm 4 — Uluslararası Katkıda Bulunanlar:
  Arapça kullanıcı adı (<bdi>), ters metin testi (<bdo>) ve Japonca isim (<ruby>/<rt>/<rp>).
```

**Kabul Kriterleri:**
- [ ] Modül 3'teki 31 etiketin tamamı gerçekçi ve doğru semantikle kullanıldı.
- [ ] W3C Validator: 0 hata.

* **Erişilebilirlik & SEO:** Tüm bağlantılar açıklayıcı, tüm kısaltmalar tanımlı ve çok dilli ifadeler doğru işaretlendi.
* **İpucu & Sık Hata:** Önce 4 bölümü aç, her bölümdeki etiketleri işaretleyerek ilerle.
* **Bonus Görev:** Sayfanın altına bu sayfada kullandığın etiketlerin özetini içeren bir <dl> sözlüğü ekle.

---

## Modül 4: Görsel, Medya, Gömülü İçerik ve Betikler

### Adım 4.1 — Görseller, Duyarlı Görseller ve Görüntü Haritaları

* **Dosya:** `odev-cozumlerim/modul-4/gorseller.html`
* **Önce Okunacak Rehberler:** [`<img>`](./image.html) · [`<picture>`](./picture.html) · [`<source>`](./source.html) · [`<map>`](./map.html) · [`<area>`](./area.html)
* **Görev:** Aşağıdaki 3 görsel bileşenini tek sayfada oluştur (yerel görselin yoksa https://picsum.photos/800/400 veya basit SVG dosyası kullanabilirsin).

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Standart & Dekoratif Görsel (<img>):
  • İçerik görseli: width="400" height="250" loading="lazy" alt="Açıklayıcı metin"
  • Dekoratif ikon: alt="" (boş alt niteliği)

2) Duyarlı Görsel (<picture> + <source> + <img>):
  • Ekran >= 800px : Yatay geniş görsel (800x300)
  • Ekran < 800px  : Kare/dikey görsel (400x400) — yedek <img>

3) Tıklanabilir Görüntü Haritası (<map> + <area>):
  +-------------------+-------------------+
  |  Sol Yarı (rect)  | Sağ Yarı (rect)   |
  |  coords: 0,0,     | coords: 200,0,    |
  |          200,200  |         400,200   |
  |  -> #bolum-sol    | -> #bolum-sag     |
  +-------------------+-------------------+
```

**Kabul Kriterleri:**
- [ ] Her <img> ve <area> üzerinde uygun alt metni var (dekoratif görselde alt="").
- [ ] <picture> içinde son çocuk olarak mutlaka yedek <img> yer alıyor.
- [ ] CLS önlemek için width ve height nitelikleri tanımlandı.
- [ ] Görüntü haritasındaki <area> bölgeleri tıklandığında ilgili bölüme gidiyor.

* **Erişilebilirlik & SEO:** alt metnine "fotoğrafı" veya "resmi" diye başlama; görselin ilettiği anlamı doğrudan yaz.
* **İpucu & Sık Hata:** Görüntü haritası koordinatları görselin doğal piksel boyutuna göredir; test ederken width="400" height="200" sabitle.
* **Bonus Görev:** <img> üzerinde srcset ve sizes nitelikleriyle farklı ekran çözünürlükleri (400w, 800w) tanımla.

### Adım 4.2 — Ses, Video ve Altyazı İzleri

* **Dosya:** `odev-cozumlerim/modul-4/medya.html (+ altyazi-tr.vtt)`
* **Önce Okunacak Rehberler:** [`<audio>`](./audio.html) · [`<video>`](./video.html) · [`<track>`](./track.html) · [`<source>`](./source.html)
* **Görev:** Aşağıdaki ses oynatıcıyı, altyazılı video oynatıcıyı ve .vtt altyazı dosyasını oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Ses Oynatıcı (<audio controls preload="metadata">):
  • 2 <source> (mp3 + ogg) ve desteklemeyen tarayıcı için indirme linki.

2) Video Oynatıcı (<video controls width="640" height="360" poster="...">):
  • 2 <source> (mp4 + webm)
  • <track src="altyazi-tr.vtt" kind="subtitles" srclang="tr" label="Türkçe" default>

3) altyazi-tr.vtt Dosyasının Birebir İçeriği:
  WEBVTT

  00:00:01.000 --> 00:00:04.000
  Merhaba! HTML5 video altyazı testine hoş geldiniz.

  00:00:04.500 --> 00:00:08.000
  Bu satır WebVTT dosyası ile <track> etiketinden yükleniyor.
```

**Kabul Kriterleri:**
- [ ] <audio> ve <video> üzerinde controls niteliği var (sesli autoplay yok).
- [ ] <video> için poster, width, height ve preload="metadata" tanımlandı.
- [ ] Geçerli bir .vtt dosyası (WEBVTT + en az 2 zaman aralığı) <track> ile bağlandı.

* **Erişilebilirlik & SEO:** İşitme engelliler için ses efektlerini de içeren betimlemeli altyazı (kind="captions") ile çeviri altyazı (kind="subtitles") farkını öğren.
* **İpucu & Sık Hata:** <track> dosyaları file:// üzerinde CORS nedeniyle engellenebilir; VS Code Live Server gibi yerel bir sunucuda test et.
* **Bonus Görev:** Videoya ikinci bir <track kind="chapters"> veya İngilizce (srclang="en") altyazı ekle.

### Adım 4.3 — Harici İçerik Gömme

* **Dosya:** `odev-cozumlerim/modul-4/gomulu-icerik.html`
* **Önce Okunacak Rehberler:** [`<iframe>`](./iframe.html) · [`<embed>`](./embed.html) · [`<object>`](./object.html)
* **Görev:** Aşağıdaki 3 gömülü içerik örneğini tek sayfada oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Güvenli <iframe>:
  • Kendi önceki ödevlerinden birini (ör. ../modul-0/ilk-sayfam.html)
    <iframe src="..." title="İlk HTML5 Sayfam Önizlemesi"
            width="100%" height="220" loading="lazy" sandbox="">
    şeklinde göm.

2) <object> (Yedek İçerikli):
  • Bir SVG veya PDF dosyasını <object data="..." type="..." width="300" height="200">
    ile göm; içine "Tarayıcınız bu nesneyi görüntüleyemiyor." yedek metnini koy.

3) <embed>:
  • Aynı SVG veya harici medya kaynağını <embed src="..." type="..." width="300" height="200">
    ile ekleyip <object> ile farkını karşılaştır.
```

**Kabul Kriterleri:**
- [ ] Her <iframe> üzerinde açıklayıcı title="..." niteliği bulunuyor.
- [ ] <iframe> üzerinde sandbox niteliğinin kısıtlamaları test edildi.
- [ ] <object> içinde kaynak yüklenemezse gösterilecek yedek metin/bağlantı mevcut.

* **Erişilebilirlik & SEO:** title niteliği olmayan bir <iframe>, ekran okuyucu kullanıcısı için ne içerdiği belirsiz bir kutu olarak görünür.
* **İpucu & Sık Hata:** sandbox="" tüm izinleri kapatır; yalnızca gerekenleri (ör. allow-scripts) tek tek aç.
* **Bonus Görev:** <iframe> üzerinde srcdoc="<h2>Satır İçi Çerçeve</h2><p>Ayrı dosya olmadan!</p>" örneğini ekle.

### Adım 4.4 — Betikler, Çizim Alanı, Vektör ve Matematik

* **Dosya:** `odev-cozumlerim/modul-4/grafik-ve-betik.html (+ cizim.js)`
* **Önce Okunacak Rehberler:** [`<script>`](./script.html) · [`<noscript>`](./noscript.html) · [`<canvas>`](./canvas.html) · [`<svg>`](./svg.html) · [`<math>`](./math.html)
* **Görev:** Aşağıdaki 4 grafik/betik öğesini tek sayfada birebir oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) <svg viewBox="0 0 200 120" role="img">:
  • <title>Basit Ev Çizimi</title>
  • Üçgen çatı (<polygon>), kare duvar (<rect>) ve yuvarlak güneş (<circle>).

2) <math> (İkinci Dereceden Denklem Kökü):
  x = (-b ± √(b² - 4ac)) / 2a   (<mfrac>, <msqrt>, <msup> kullanarak)

3) <canvas id="tuval" width="320" height="160"> + cizim.js (<script src="cizim.js" defer>):
  • Mavi bir dikdörtgen (fillRect)
  • Turuncu bir daire (arc)
  • Üzerine "HTML5 Canvas" yazısı (fillText)

4) <noscript>:
  • "Bu sayfadaki Canvas çizimi için JavaScript etkin olmalıdır."
```

**Kabul Kriterleri:**
- [ ] <script src="cizim.js" defer></script> ile harici JS engellemeden yüklendi.
- [ ] <canvas> üzerine JS ile dikdörtgen, daire ve yazı çizildi; yedek metin eklendi.
- [ ] <svg> içinde viewBox ve erişilebilirlik için <title> tanımlı.
- [ ] <math> bloğu kesir/kök/üs gösterimiyle düzgün render oluyor.
- [ ] DevTools'tan JS kapatıldığında <noscript> uyarısı göründü.

* **Erişilebilirlik & SEO:** <canvas> piksel tabanlıdır ve ekran okuyucular çizilen şekilleri görmez; içine veya yakınına açıklayıcı metin ekle.
* **İpucu & Sık Hata:** <canvas> boyutunu CSS ile değil HTML width/height nitelikleriyle belirle; yoksa çizim bulanıklaşır.
* **Bonus Görev:** <canvas> üzerine tıklandığında tıklanan noktaya renkli daire çizen basit bir click olayı ekle.

### Mini Proje 4 — Etkileşimli Medya ve İnfografik Galerisi

* **Dosya:** `odev-cozumlerim/modul-4/mini-proje-galeri.html`
* **Önce Okunacak Rehberler:** [`<img>`](./image.html) · [`<map>`](./map.html) · [`<area>`](./area.html) · [`<audio>`](./audio.html) · [`<video>`](./video.html) · [`<track>`](./track.html) · [`<picture>`](./picture.html) · [`<source>`](./source.html) · [`<iframe>`](./iframe.html) · [`<embed>`](./embed.html) · [`<object>`](./object.html) · [`<canvas>`](./canvas.html) · [`<script>`](./script.html) · [`<noscript>`](./noscript.html) · [`<svg>`](./svg.html) · [`<math>`](./math.html)
* **Görev:** Modül 4'teki 16 etiketin tamamını kullanarak aşağıdaki 5 bölümlü "Güneş Sistemi Sergisi" sayfasını oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1. Kapak Görseli   : Duyarlı <picture> + <source> + <img>
2. Gezegen Haritası: 2 tıklanabilir gezegenli <map> + <area>
3. Belgesel & Ses  : <audio> anlatım + <video> (<track> Türkçe altyazılı)
4. Bilim Kartları  : <svg> yörünge çizimi + <math> kütleçekim formülü (F = G·m1·m2 / r²)
                     + <canvas> yıldızlı gökyüzü (<script defer> + <noscript>)
5. Harici Kaynaklar: <iframe> önizleme + <object> ve <embed> dosya gömme
```

**Kabul Kriterleri:**
- [ ] Modül 4'teki 16 etiketin tamamı eksiksiz ve çalışır durumda.
- [ ] Tüm görsel, medya ve çerçevelerde alt, title veya yedek içerik mevcut.
- [ ] W3C Validator: 0 hata.

* **Erişilebilirlik & SEO:** Klavye ile medya oynatıcıları, görüntü haritası ve etkileşimli alanlar yönetilebiliyor.
* **İpucu & Sık Hata:** Yerel medya dosyan yoksa küçük bir test ses/video dosyası kullanabilir veya SVG/data URI ile test edebilirsin.
* **Bonus Görev:** <svg> içindeki gezegenlere <style> ile hover büyüme/renk değişimi ekle.

---

## Modül 5: Tablolar

### Adım 5.1 — Temel Semantik Tablo Yapısı

* **Dosya:** `odev-cozumlerim/modul-5/temel-tablo.html`
* **Önce Okunacak Rehberler:** [`<table>`](./table.html) · [`<caption>`](./caption.html) · [`<thead>`](./thead.html) · [`<tbody>`](./tbody.html) · [`<tfoot>`](./tfoot.html) · [`<tr>`](./tr.html) · [`<th>`](./th.html) · [`<td>`](./td.html)
* **Görev:** Birebir aşağıdaki formatta ve verilerle aylık bütçe tablosunu oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
<caption>2026 Aylık Harcama Tablosu</caption>
+-----------------+-----------+-----------+-----------+
| Kategori        | Ocak      | Şubat     | Mart      |  <-- <thead> (th scope="col")
+-----------------+-----------+-----------+-----------+
| Kira            | 15.000 ₺  | 15.000 ₺  | 15.000 ₺  |  <-- <tbody> (ilk hücre th scope="row")
| Market          |  6.500 ₺  |  7.200 ₺  |  6.800 ₺  |
| Faturalar       |  2.100 ₺  |  2.400 ₺  |  1.950 ₺  |
| Ulaşım          |  1.400 ₺  |  1.400 ₺  |  1.650 ₺  |
+-----------------+-----------+-----------+-----------+
| TOPLAM          | 25.000 ₺  | 26.000 ₺  | 25.400 ₺  |  <-- <tfoot> (th scope="row")
+-----------------+-----------+-----------+-----------+
```

**Kabul Kriterleri:**
- [ ] <caption> doğrudan <table> etiketinin ilk çocuğu olarak yazıldı.
- [ ] <thead>, <tbody> ve <tfoot> doğru ayrıldı.
- [ ] Sütun başlıklarında scope="col", satır başlıklarında scope="row" kullanıldı.
- [ ] Tablo sayfa düzeni için değil, yalnızca gerçek tablo verisi için kullanıldı.

* **Erişilebilirlik & SEO:** scope niteliği ekran okuyucunun her veri hücresini hangi sütun/satır başlığına ait olduğunu söylemesini sağlar.
* **İpucu & Sık Hata:** <th> zaten kalın gelir; içine ekstra <b> veya <strong> koyma.
* **Bonus Görev:** Tabloyu mobilde yatay kaydırılabilir ve erişilebilir (tabindex="0", role="region", aria-labelledby) bir kapsayıcıya sar.

### Adım 5.2 — Sütun Gruplama ve Karmaşık Erişilebilir Tablolar

* **Dosya:** `odev-cozumlerim/modul-5/karmasik-tablo.html`
* **Önce Okunacak Rehberler:** [`<colgroup>`](./colgroup.html) · [`<col>`](./col.html) · [`<th>`](./th.html) · [`<td>`](./td.html)
* **Görev:** colspan, rowspan ve <colgroup>/<col> kullanarak birebir aşağıdaki 2 seviyeli satış tablosunu oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
<caption>2025 vs 2026 Yarıyıl Satış Raporu (Adet)</caption>
+----------+--------------------+--------------------+
|          |        2025        |        2026        |  <-- colspan="2"
|  Ürün    +----------+---------+----------+---------+
| (rowspan |  1. Yarı | 2. Yarı |  1. Yarı | 2. Yarı |
|   ="2")  |          |         |          |         |
+----------+----------+---------+----------+---------+
| Laptop   |   120    |   145   |   160    |   190   |
| Telefon  |   310    |   340   |   380    |   410   |
| Tablet   |    95    |   110   |   105    |   130   |
+----------+----------+---------+----------+---------+
* <colgroup> ile:
  - 1. sütun (Ürün) : açık gri arka plan
  - 2–3. sütun (2025): açık mavi arka plan (<col span="2">)
  - 4–5. sütun (2026): açık yeşil arka plan (<col span="2">)
```

**Kabul Kriterleri:**
- [ ] <colgroup> ve <col> etiketi <caption>'dan hemen sonra, <thead>'dan önce yer alıyor.
- [ ] colspan="2" ve rowspan="2" birleştirmeleri satır/sütun sayısı hatası olmadan çalışıyor.
- [ ] Çok seviyeli başlıklarda scope="colgroup" veya id + headers doğru eşleştirildi.

* **Erişilebilirlik & SEO:** Çok karmaşık tabloları mümkünse iki basit tabloya bölmek her zaman daha erişilebilirdir.
* **İpucu & Sık Hata:** <col> üzerinde yalnızca background, border, width ve visibility gibi sınırlı CSS özellikleri çalışır.
* **Bonus Görev:** Aynı tabloda birden fazla <tbody> kullanarak ürünleri "Bilgisayarlar" ve "Mobil Cihazlar" diye iki gruba ayır.

### Mini Proje 5 — Haftalık Ders Programı ve Karşılaştırmalı Paket Tablosu

* **Dosya:** `odev-cozumlerim/modul-5/mini-proje-tablolar.html`
* **Önce Okunacak Rehberler:** [`<table>`](./table.html) · [`<caption>`](./caption.html) · [`<colgroup>`](./colgroup.html) · [`<col>`](./col.html) · [`<thead>`](./thead.html) · [`<tbody>`](./tbody.html) · [`<tfoot>`](./tfoot.html) · [`<tr>`](./tr.html) · [`<th>`](./th.html) · [`<td>`](./td.html)
* **Görev:** Modül 5'teki 10 etiketin tamamını kullanarak aşağıdaki iki tabloyu aynı sayfada oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
TABLO 1 — Haftalık Çalışma Programı (rowspan & colspan):
+-----------+-----------+-----------+-----------+-----------+-----------+
| Saat      | Pazartesi | Salı      | Çarşamba  | Perşembe  | Cuma      |
+-----------+-----------+-----------+-----------+-----------+-----------+
| 09:00     | HTML5     | HTML5     | Tekrar    | Proje     | Proje     |
| 10:00     | (rowspan2)| Pratik    | Pratik    | (rowspan2)| Değerl.   |
+-----------+-----------+-----------+-----------+-----------+-----------+
| 12:00     |                 ÖĞLE ARASI (colspan="5")                  |
+-----------+-----------+-----------+-----------+-----------+-----------+

TABLO 2 — Bulut Paketleri (<col> ile "Pro" sütunu vurgulu):
+---------------+-----------+-------------+-----------+
| Özellik       | Başlangıç | Pro (Öneri) | Kurumsal  |
+---------------+-----------+-------------+-----------+
| Depolama      | 10 GB     | 100 GB      | 1 TB      |
| Destek        | E-posta   | 7/24 Sohbet | Özel Ekip |
+---------------+-----------+-------------+-----------+
| Aylık Ücret   | Ücretsiz  | 199 ₺       | 799 ₺     |  <-- <tfoot>
+---------------+-----------+-------------+-----------+
```

**Kabul Kriterleri:**
- [ ] 10 tablo etiketinin tamamı geçerli ve erişilebilir biçimde kullanıldı.
- [ ] W3C Validator: 0 hata (sütun sayısı uyuşmazlığı uyarısı yok).

* **Erişilebilirlik & SEO:** Her iki tablonun da anlamlı <caption> başlığı bulunuyor.
* **İpucu & Sık Hata:** rowspan kullanırken sonraki satırlarda o sütunu tekrar yazmamaya dikkat et.
* **Bonus Görev:** <style> ile zebra satırlar (:nth-child(even)) ve sabitlenen başlık satırı (position: sticky) ekle.

---

## Modül 6: Formlar ve Kullanıcı Girdileri

### Adım 6.1 — Temel Form, Etiketleme ve Yerleşik HTML5 Doğrulama

* **Dosya:** `odev-cozumlerim/modul-6/kayit-formu.html`
* **Önce Okunacak Rehberler:** [`<form>`](./form.html) · [`<label>`](./label.html) · [`<input>`](./input.html) · [`<button>`](./button.html)
* **Görev:** Aşağıdaki alanlara ve doğrulama kurallarına sahip kullanıcı kayıt formunu birebir oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Form Alanları:
  1. Ad Soyad       : text     | required, minlength="3", autocomplete="name"
  2. E-posta        : email    | required, autocomplete="email"
  3. Şifre          : password | required, minlength="8"
  4. Telefon        : tel      | pattern="[0-9]{10}", placeholder="5551234567"
  5. Web Sitesi     : url      | isteğe bağlı
  6. Yaş            : number   | min="13", max="120"
  7. Doğum Tarihi   : date     | required
  8. Favori Renk    : color    | varsayılan #2563eb
  9. Deneyim (1-10) : range    | min="1", max="10", step="1"
 10. Profil Resmi   : file     | accept="image/*"
 11. Hesap Türü     : radio    | (Öğrenci / Geliştirici / Eğitmen — aynı name)
 12. Sözleşme Onayı : checkbox | required
 13. Gizli Alan     : hidden   | name="form_kaynak" value="web-v1"

Butonlar:
  [ Kayıt Ol (submit) ]  [ Temizle (reset) ]  [ Yardım (button) ]
```

**Kabul Kriterleri:**
- [ ] Her <input> elemanının for/id ile bağlı bir <label> etiketi var (sadece placeholder yok).
- [ ] Her form alanının name niteliği tanımlı.
- [ ] <button> etiketlerinde type="submit", "reset" ve "button" açıkça belirtildi.
- [ ] Tab ile tüm alanlar sırayla gezilebiliyor ve Enter ile doğrulama tetikleniyor.

* **Erişilebilirlik & SEO:** placeholder asla <label> yerine geçmez; kullanıcı yazmaya başladığında kaybolur.
* **İpucu & Sık Hata:** <form> içindeki <button>'a type vermezsen varsayılan olarak submit davranır!
* **Bonus Görev:** aria-describedby ile şifre kuralını (<small id="sifre-ipucu">En az 8 karakter</small>) bağla.

### Adım 6.2 — Seçim Listeleri, Çok Satırlı Metin ve Otomatik Tamamlama

* **Dosya:** `odev-cozumlerim/modul-6/secimler.html`
* **Önce Okunacak Rehberler:** [`<select>`](./select.html) · [`<optgroup>`](./optgroup.html) · [`<option>`](./option.html) · [`<textarea>`](./textarea.html) · [`<datalist>`](./datalist.html)
* **Görev:** Aşağıdaki 3 form kontrolünü içeren bir "Eğitim Tercihleri" formu oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Ana Odak Alanı (<select required> + <optgroup>):
  -- Seçiniz -- (value="")
  [Frontend]
    • HTML & CSS
    • JavaScript
  [Backend]
    • Node.js
    • Python

2) Yaşadığın Şehir (<input list="sehirler"> + <datalist id="sehirler">):
  Öneriler: İstanbul, Ankara, İzmir, Bursa, Antalya
  (Kullanıcı listede olmayan bir şehri de serbestçe yazabilmeli!)

3) Kendini Tanıt (<textarea>):
  rows="5", cols="40", maxlength="300", spellcheck="true"
```

**Kabul Kriterleri:**
- [ ] <select> içinde en az 2 <optgroup label="..."> grubu var.
- [ ] <datalist id="..."> ile <input list="..."> eşleşiyor ve öneriler açılıyor.
- [ ] <textarea> içinde istenmeyen başlangıç boşluğu bırakılmadı.

* **Erişilebilirlik & SEO:** İlk boş seçenek için <option value="">Seçiniz...</option> kullanmak zorunlu doğrulamanın düzgün çalışmasını sağlar.
* **İpucu & Sık Hata:** <select> kullanıcıyı listeyle sınırlar; <datalist> ise sadece otomatik tamamlama önerisi sunar.
* **Bonus Görev:** <textarea> altına küçük bir <script> ile "Kalan karakter: 300" sayacı ekle.

### Adım 6.3 — Form Gruplama ve Canlı Çıktı / Ölçüm Elementleri

* **Dosya:** `odev-cozumlerim/modul-6/gruplama-ve-olcum.html`
* **Önce Okunacak Rehberler:** [`<fieldset>`](./fieldset.html) · [`<legend>`](./legend.html) · [`<output>`](./output.html) · [`<progress>`](./progress.html) · [`<meter>`](./meter.html)
* **Görev:** Aşağıdaki 3 etkileşimli bölümü tek sayfada oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) Kargo Seçimi (<fieldset> + <legend>Teslimat Yöntemi</legend>):
  ( ) Standart Kargo (Ücretsiz)
  ( ) Hızlı Kargo (+50 TL)
  ( ) Aynı Gün Teslimat (+120 TL)

2) Canlı Fiyat Hesaplayıcı (<output>):
  Saatlik Ücret (number, varsayılan 500) × Çalışma Saati (range 1–40)
  = Toplam Tutar: <output name="toplam" for="ucret saat">5000</output> TL
  (Sürgüyü kaydırdıkça anında güncellenmeli!)

3) Süreç vs Ölçüm (<progress> ve <meter>):
  • Dosya Yükleme İlerlemesi : <progress value="65" max="100">65%</progress>
  • Belirsiz Yükleniyor      : <progress>Yükleniyor...</progress>
  • Disk Kullanımı           : <meter min="0" max="100" low="30" high="80" optimum="20" value="85">85%</meter>
```

**Kabul Kriterleri:**
- [ ] <legend>, <fieldset> etiketinin ilk çocuğu olarak yerleştirildi.
- [ ] <output for="..."> girdi değiştikçe canlı güncelleniyor.
- [ ] <progress> (ilerleme) ile <meter> (ölçüm) arasındaki semantik fark doğru uygulandı.

* **Erişilebilirlik & SEO:** Radio buton gruplarını <fieldset> + <legend> içine almak ekran okuyucunun soruyu her seçenekle birlikte okumasını sağlar.
* **İpucu & Sık Hata:** <progress> value olmadan kullanıldığında "belirsiz yükleniyor" animasyonu gösterir.
* **Bonus Görev:** Şifre uzunluğuna göre <meter> değerini ve <output> metnini (Zayıf/Orta/Güçlü) canlı güncelleyen bir <script> yaz.

### Mini Proje 6 — Çok Bölümlü İş Başvuru ve Canlı Ücret Hesaplama Formu

* **Dosya:** `odev-cozumlerim/modul-6/mini-proje-basvuru-formu.html`
* **Önce Okunacak Rehberler:** [`<form>`](./form.html) · [`<input>`](./input.html) · [`<label>`](./label.html) · [`<button>`](./button.html) · [`<select>`](./select.html) · [`<optgroup>`](./optgroup.html) · [`<option>`](./option.html) · [`<textarea>`](./textarea.html) · [`<datalist>`](./datalist.html) · [`<fieldset>`](./fieldset.html) · [`<legend>`](./legend.html) · [`<output>`](./output.html) · [`<progress>`](./progress.html) · [`<meter>`](./meter.html)
* **Görev:** Modül 6'daki 14 etiketin tamamını kullanarak aşağıdaki 3 bölümlü başvuru formunu oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Üst Bilgi: Form Tamamlanma Durumu (<progress>)

[Fieldset 1: Kişisel Bilgiler]
  Ad Soyad, E-posta, Telefon, Şehir (<datalist>), Portfolyo URL

[Fieldset 2: Pozisyon & Yetenekler]
  Pozisyon (<select> + <optgroup>), Deneyim Yılı (range) + Profil Skoru (<meter>),
  Ön Yazı (<textarea>), CV Yükle (file)

[Fieldset 3: Freelance Teklif Hesaplayıcı]
  Günlük Ücret × Tahmini Gün Sayısı = <output> TL
  Çalışma Şekli (radio: Uzaktan / Hibrit / Ofis)

[ Başvuruyu Gönder ]  [ Formu Sıfırla ]
```

**Kabul Kriterleri:**
- [ ] Modül 6'daki 14 etiketin tamamı çalışır ve erişilebilir durumda.
- [ ] Formun tamamı yalnızca klavyeyle doldurulabiliyor.
- [ ] W3C Validator: 0 hata.

* **Erişilebilirlik & SEO:** Zorunlu alanları yalnızca renkle değil, metin veya işaret + required ile belirt.
* **İpucu & Sık Hata:** Karmaşık formları mantıksal <fieldset> bölümlerine ayırmak kullanıcı deneyimini ciddi ölçüde artırır.
* **Bonus Görev:** Bir onay kutusu işaretlenmeden [Fieldset 3]'ün <fieldset disabled> olarak pasif kalmasını (JS ile açılmasını) sağla.

---

## Modül 7: Etkileşimli Elementler ve Web Bileşenleri

### Adım 7.1 — Yerleşik Açılır Paneller ve Modal Pencereler

* **Dosya:** `odev-cozumlerim/modul-7/etkilesimli-paneller.html`
* **Önce Okunacak Rehberler:** [`<details>`](./details.html) · [`<summary>`](./summary.html) · [`<dialog>`](./dialog.html)
* **Görev:** Aşağıdaki 2 etkileşimli bileşeni tek sayfada oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) JS Olmadan SSS Akordeonu (<details name="sss"> + <summary>):
  [v] HTML5 öğrenmek ne kadar sürer?  (open ile açık başlasın)
      -> Düzenli pratikle birkaç haftada sağlam temel atabilirsin.
  [>] CSS olmadan HTML çalışır mı?
  [>] W3C Validator nedir?
  [>] Erişilebilirlik neden önemlidir?
  (Aynı name="sss" sayesinde biri açılınca diğeri otomatik kapanmalı!)

2) Onay Modalı (<dialog id="silModal">):
  [ Hesabı Sil ] butonuna basılınca showModal() ile açılsın:
  +--------------------------------------+
  | Emin misiniz?                        |
  | Bu işlem geri alınamaz.              |
  |   [ Vazgeç (cancel) ] [ Onayla (ok) ]|  <-- <form method="dialog">
  +--------------------------------------+
```

**Kabul Kriterleri:**
- [ ] <summary>, <details> içinde ilk çocuk ve en az biri open niteliğiyle açık başlıyor.
- [ ] <dialog> showModal() ile açılıyor, Esc ile kapanıyor.
- [ ] ::backdrop pseudo-elementi <style> içinde koyu yarı saydam stillendirildi.

* **Erişilebilirlik & SEO:** showModal() arka planı otomatik inert yapar ve odağı modal içinde tutar.
* **İpucu & Sık Hata:** Modal pencereler için dialog.show() yerine her zaman dialog.showModal() kullan.
* **Bonus Görev:** dialog'un close olayını dinleyip dialog.returnValue sonucunu ("Kullanıcı Onayladı / Vazgeçti") sayfada göster.

### Adım 7.2 — Şablonlar, Slotlar ve Özel Web Bileşenleri

* **Dosya:** `odev-cozumlerim/modul-7/web-bileseni.html`
* **Önce Okunacak Rehberler:** [`<template>`](./template.html) · [`<slot>`](./slot.html) · [`<custom-element>`](./custom-elements.html)
* **Görev:** Aşağıdaki <template> çoğaltıcısını ve kendi özel <bilgi-karti> HTML etiketini oluştur.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
1) <template id="not-sablonu">:
  • Sayfa yüklendiğinde görünmez.
  • [ + Yeni Not Ekle ] butonuna her basıldığında cloneNode(true) ile
    listeye yeni bir not kartı ekler.

2) Özel HTML Elementi (<bilgi-karti>):
  HTML içinde şu şekilde kullanılabilmeli:
  <bilgi-karti>
    <span slot="baslik">HTML5 Semantik Yapı</span>
    Bu kart Shadow DOM ve slot kullanılarak oluşturuldu!
  </bilgi-karti>

  • Eğer slot="baslik" verilmezse varsayılan "Başlıksız Kart" yazsın.
  • Shadow DOM içinde kartın kenarlığı, gölgesi ve dolgusu olsun.
```

**Kabul Kriterleri:**
- [ ] Özel element adı tire (-) içeriyor (bilgi-karti).
- [ ] <template> sayfa ilk açıldığında görünmüyor, yalnızca klonlandığında ekleniyor.
- [ ] Varsayılan <slot> ve adlandırılmış <slot name="baslik"> doğru çalışıyor.
- [ ] Slot boş bırakıldığında varsayılan "Başlıksız Kart" metni görünüyor.

* **Erişilebilirlik & SEO:** Özel elementlerin içinde de mümkün olduğunca yerleşik semantik HTML etiketleri kullan.
* **İpucu & Sık Hata:** Shadow DOM içindeki <style> kuralları dış sayfaya sızmaz; kapsülleme etkisini test et.
* **Bonus Görev:** observedAttributes ve attributeChangedCallback ile <bilgi-karti tema="koyu"> desteği ekle.

### Mini Proje 7 — SSS Akordeonu, Modal Onay ve Özel Kart Bileşeni

* **Dosya:** `odev-cozumlerim/modul-7/mini-proje-bilesenler.html`
* **Önce Okunacak Rehberler:** [`<details>`](./details.html) · [`<summary>`](./summary.html) · [`<dialog>`](./dialog.html) · [`<template>`](./template.html) · [`<slot>`](./slot.html) · [`<custom-element>`](./custom-elements.html)
* **Görev:** Modül 7'deki 6 kavram/etiketin tamamını tek bir "Proje Vitrinim" sayfasında birleştir.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Bölüm 1 — Proje Kartları (3 adet <bilgi-karti> özel bileşeni):
  • Kart 1: Kişisel Kartvizit  [ Detay Gör -> <dialog> açar ]
  • Kart 2: Yemek Tarifi       [ Detay Gör -> <dialog> açar ]
  • Kart 3: Başvuru Formu      [ Detay Gör -> <dialog> açar ]

Bölüm 2 — Proje Detay Modalı (<dialog>):
  • Tıklanan projenin başlığını, açıklamasını ve [ Kapat ] butonunu gösterir.

Bölüm 3 — Sıkça Sorulan Sorular (<details> + <summary>):
  • 3 soruluk akordeon.
```

**Kabul Kriterleri:**
- [ ] 6 etiketin/kavramın tamamı aktif olarak çalışıyor.
- [ ] Klavye ile tüm akordeonlar ve modal sorunsuz yönetiliyor.
- [ ] W3C Validator: 0 hata.

* **Erişilebilirlik & SEO:** Modal kapandığında odağın onu açan butona geri döndüğünü doğrula.
* **İpucu & Sık Hata:** Özel bileşen içinde buton tıklamasını custom event veya doğrudan modal çağrısıyla bağlayabilirsin.
* **Bonus Görev:** Modal içine "Yeni Proje Ekle" formu koy ve gönderildiğinde sayfaya dinamik <bilgi-karti> ekle.

---

## Modül 8: Deneysel ve Yeni Önerilen Elementler

### Adım 8.1 — Geleceğin HTML'ini Keşfetme ve Progressive Enhancement

* **Dosya:** `odev-cozumlerim/modul-8/deneysel-etiketler.html`
* **Önce Okunacak Rehberler:** [`<selectedcontent>`](./selectedcontent.html) · [`<fencedframe>`](./fencedframe.html) · [`<permission>`](./permission.html) · [`<model>`](./model.html)
* **Görev:** Aşağıdaki 4 deneysel etiketi kendi fallback (yedek) stratejileriyle tek bir laboratuvar sayfasında dene.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
Her etiket için 1 <section> (toplam 4 bölüm):
  1. <selectedcontent> : Özelleştirilebilir <select> içinde seçili öğeyi yansıtma
                         + standart <select> fallback.
  2. <fencedframe>     : Gizlilik korumalı çerçeve sözdizimi
                         + standart <iframe> açıklaması.
  3. <permission>      : <permission type="geolocation"> örneği
                         + desteklemeyen tarayıcı için standart <button> fallback.
  4. <model>           : 3B sahne gömme sözdizimi
                         + içinde yedek <img> fallback.

Her bölümün altında küçük bir JS tespiti:
  "Bu tarayıcıda destek durumu: Destekleniyor / Desteklenmiyor"
```

**Kabul Kriterleri:**
- [ ] 4 deneysel etiketin tamamı doğru sözdizimiyle örneklendi.
- [ ] Her etiket için JS ile tarayıcı destek kontrolü eklendi.
- [ ] Desteklemeyen tarayıcılarda sayfa bozulmadan anlamlı fallback gösteriyor.

* **Erişilebilirlik & SEO:** Deneysel etiketlerde yedek içerik (fallback) sağlamak tüm kullanıcılar için erişilebilirliği korur.
* **İpucu & Sık Hata:** Deneysel etiketler W3C Validator'da uyarı verebilir; bu modülün amacı web platformunun yönünü ve güvenli fallback yaklaşımını öğrenmektir.
* **Bonus Görev:** Chrome/Edge üzerinde appearance: base-select ile <selectedcontent> davranışını canlı dene.

### Mini Proje 8 — Tarayıcı Özellik Desteği (Feature Detection) Rapor Sayfası

* **Dosya:** `odev-cozumlerim/modul-8/mini-proje-ozellik-raporu.html`
* **Önce Okunacak Rehberler:** [`<selectedcontent>`](./selectedcontent.html) · [`<fencedframe>`](./fencedframe.html) · [`<permission>`](./permission.html) · [`<model>`](./model.html) · [`<table>`](./table.html)
* **Görev:** Semantik <table> ile aşağıdaki uyumluluk raporunu sayfa açıldığında JS ile otomatik dolduran bir araç yap.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
<caption>Tarayıcı HTML5+ Özellik Desteği Raporu</caption>
+-------------------+-----------------+------------------------+
| Özellik / Etiket  | Tarayıcı Desteği| Önerilen Fallback      |
+-------------------+-----------------+------------------------+
| <selectedcontent> | (JS tespit eder)| Standart <select>      |
| <fencedframe>     | (JS tespit eder)| sandbox'lı <iframe>    |
| <permission>      | (JS tespit eder)| Buton + Permissions API|
| <model>           | (JS tespit eder)| Yedek <img> / <canvas> |
| <dialog>          | (JS tespit eder)| ARIA modal             |
| <search>          | (JS tespit eder)| role="search"          |
+-------------------+-----------------+------------------------+
```

**Kabul Kriterleri:**
- [ ] Tablo semantik (caption, thead, tbody, th scope) olarak doğru kuruldu.
- [ ] 4 deneysel etiketin her biri için destek durumu JS ile otomatik tespit edilip yazılıyor.

* **Erişilebilirlik & SEO:** Destek durumunu yalnızca yeşil/kırmızı renkle değil, "Destekleniyor / Desteklenmiyor" metniyle göster.
* **İpucu & Sık Hata:** !(document.createElement("model") instanceof HTMLUnknownElement) kontrolü ile destek testi yapabilirsin.
* **Bonus Görev:** "Raporu Kopyala" butonu ekleyip tarayıcı bilgisini ve destek özetini panoya kopyala.

---

## Bitirme Projesi (Capstone)

### Bitirme Projesi — 5 Sayfalı, Erişilebilir, W3C Doğrulamalı Portfolyo Sitesi

* **Dosya:** `odev-cozumlerim/bitirme-projesi/`
* **Önce Okunacak Rehberler:** [`HTML5 Dizini`](./index.html) · [`ODEVLER.md`](./ODEVLER.md)
* **Görev:** Modül 0–8 boyunca öğrendiğin tüm HTML5 kategorilerini aşağıdaki 5 sayfalı gerçek bir sitede birleştir.

**Ödevde Oluşturulacak Format / Örnek İçerik:**

```text
bitirme-projesi/
├── index.html      -> Hero (<hgroup>), öne çıkan 3 <bilgi-karti> (Web Component),
│                      site içi <search>, <nav> (aria-current="page")
├── makale.html     -> Uzun teknik yazı: <blockquote>, <pre><code>, <kbd>, <abbr>,
│                      <time>, <figure>, <del>/<ins>, <aside>
├── projeler.html   -> <picture> galeri, <video> + <track>, <svg>, <math>, <canvas>,
│                      karşılaştırmalı yetenek/proje tablosu (<colgroup>, <tfoot>)
├── iletisim.html   -> Doğrulamalı iletişim formu (<fieldset>, <datalist>, <output>,
│                      <progress>, <meter>), SSS (<details>) ve onay modalı (<dialog>)
├── sozluk.html     -> HTML5 terimler sözlüğü (<dl>/<dt>/<dd>) + Modül 8 deneysel raporu
├── stil.css        -> Tüm sayfalarca paylaşılan sade okunabilirlik stilleri
└── app.js          -> Dialog, Canvas, Output ve Custom Element etkileşimleri
```

**Kabul Kriterleri:**
- [ ] 5 sayfa (index, makale, projeler, iletisim, sozluk) <nav> üzerinden bağlantılı ve aktif sayfada aria-current="page" var.
- [ ] Her sayfada eksiksiz DOCTYPE, lang="tr", head üstverileri, tek <main>, doğru h1–h4 hiyerarşisi ve "Ana içeriğe geç" bağlantısı bulunuyor.
- [ ] Modül 0–8'deki tüm temel ve ileri kategoriler 5 sayfa genelinde doğal biçimde kullanıldı.
- [ ] Sitenin tamamı yalnızca klavyeyle gezilebiliyor; tüm görsellerde alt, tüm formlarda label, tüm iframe'lerde title mevcut.
- [ ] Tüm 5 sayfa W3C Validator'dan 0 hata ile geçiyor (deneysel not bölümü hariç).
- [ ] Dosya adları kebab-case, bozuk link veya kayıp kaynak yok.

* **Erişilebilirlik & SEO:** Chrome DevTools → Lighthouse çalıştırıp Accessibility ve SEO puanlarını ölç.
* **İpucu & Sık Hata:** Önce 5 sayfanın ortak <header>, <nav> ve <footer> iskeletini kurup bağlantıları doğrula, sonra her sayfanın içeriğini tek tek doldur.
* **Bonus Görev:** Lighthouse Accessibility & SEO'da 95+ puan al ve projeyi GitHub Pages üzerinde canlı yayınla!

---
