# HTML5 Kapsamlı Etiket Rehberleri

Bu klasör, **HTML5 (WHATWG HTML Living Standard)** ile aktif olarak kullanılan tüm standart etiketlerin yanı sıra yabancı ad alanı (`<svg>`, `<math>`), özel elementler (Custom Elements), deneysel öneriler ve kullanımdan kaldırılmış (deprecated/obsolete) eski HTML etiketlerinin tamamını kapsayan **145 adet tek başına açılabilir Türkçe rehber** içerir.

## Nasıl Kullanılır?

1. Tarayıcınızda **[index.html](./index.html)** dosyasını açarak kategorilere ayrılmış ana dizine ulaşabilirsiniz.
2. `index.html` içindeki arama kutusuyla istediğiniz etiketi adına göre anında filtreleyebilirsiniz.
3. Herhangi bir `.html` dosyasını doğrudan tarayıcıda açarak harici bir sunucu veya kütüphane gerekmeden canlı örnekleri inceleyebilirsiniz.
4. Adım adım uygulamalı öğrenme için **[ODEVLER.md](./ODEVLER.md)** (veya tarayıcıda ilerlemeyi kaydeden **[odevler.html](./odevler.html)**) ödev listesini takip edebilirsiniz.
5. Diğer rehberlere geçmek için [../css/README.md](../css/README.md) ([CSS Dizini](../css/index.html)) veya [../javascript/README.md](../javascript/README.md) ([JavaScript Dizini](../javascript/index.html)) sayfalarını kullanabilirsiniz.

## Her Rehberde Neler Var?

* **Tanım ve Semantik Rol:** Etiketin amacı ve HTML5 belgesindeki yeri.
* **Nitelikler (Attributes) ve Tarayıcı Varsayılanları:** Önemli özellikler tablosu ve User-Agent stil davranışları.
* **Canlı Demolar ve Kod Örnekleri:** Sayfa içinde doğrudan çalışan etkileşimli örnekler.
* **Erişilebilirlik (a11y) ve SEO Notları:** Ekran okuyucu, klavye erişimi ve en iyi uygulamalar.
* **Sık Yapılan Hatalar / Modern Alternatifler:** Anti-pattern örnekleri; kullanımdan kaldırılan etiketlerde ise neden kaldırıldığı ve modern HTML5/CSS karşılıkları.

> **Dosya Adlandırma Notları:** `<a>` etiketi [link.html](./link.html), `<link>` metadata etiketi [link-tag.html](./link-tag.html); `<img>` etiketi [image.html](./image.html), eski `<image>` takma adı [image-deprecated.html](./image-deprecated.html); `<h1>–<h6>` başlıkları [heading.html](./heading.html); `<p>` etiketi ise [paragraph.html](./paragraph.html) dosyasındadır.

---

## Kategori Dizini (145 Rehber)

### 1. Kök ve Belge Üstverisi (7)
| Etiket | Dosya | Açıklama |
| --- | --- | --- |
| `<html>` | [html.html](./html.html) | Belgenin kök elementi |
| `<head>` | [head.html](./head.html) | Belge üstveri konteyneri |
| `<title>` | [title.html](./title.html) | Belge başlığı |
| `<base>` | [base.html](./base.html) | Göreceli URL'ler için temel adres ve hedef |
| `<link>` | [link-tag.html](./link-tag.html) | Harici kaynak bağlantısı (CSS, icon, preload vb.) |
| `<meta>` | [meta.html](./meta.html) | Karakter seti, viewport, SEO ve Open Graph üstverileri |
| `<style>` | [style.html](./style.html) | Belge içi CSS tanımları |

### 2. Bölümleme ve Semantik Yapı (12)
* [`<body>`](./body.html) · [`<header>`](./header.html) · [`<footer>`](./footer.html) · [`<main>`](./main.html) · [`<nav>`](./nav.html) · [`<section>`](./section.html) · [`<article>`](./article.html) · [`<aside>`](./aside.html) · [`<h1>–<h6>`](./heading.html) · [`<hgroup>`](./hgroup.html) · [`<address>`](./address.html) · [`<search>`](./search.html)

### 3. Metin İçeriği ve Listeler (14)
* [`<p>`](./paragraph.html) · [`<hr>`](./hr.html) · [`<pre>`](./pre.html) · [`<blockquote>`](./blockquote.html) · [`<div>`](./div.html) · [`<ol>`](./ol.html) · [`<ul>`](./ul.html) · [`<li>`](./li.html) · [`<menu>`](./menu.html) · [`<dl>`](./dl.html) · [`<dt>`](./dt.html) · [`<dd>`](./dd.html) · [`<figure>`](./figure.html) · [`<figcaption>`](./figcaption.html)

### 4. Satır İçi Metin Anlambilimi ve Düzenlemeler (31)
* [`<a>`](./link.html) · [`<abbr>`](./abbr.html) · [`<b>`](./b.html) · [`<bdi>`](./bdi.html) · [`<bdo>`](./bdo.html) · [`<br>`](./br.html) · [`<cite>`](./cite.html) · [`<code>`](./code.html) · [`<data>`](./data.html) · [`<dfn>`](./dfn.html) · [`<em>`](./em.html) · [`<i>`](./i.html) · [`<kbd>`](./kbd.html) · [`<mark>`](./mark.html) · [`<q>`](./q.html) · [`<ruby>`](./ruby.html) · [`<rt>`](./rt.html) · [`<rp>`](./rp.html) · [`<s>`](./s.html) · [`<samp>`](./samp.html) · [`<small>`](./small.html) · [`<span>`](./span.html) · [`<strong>`](./strong.html) · [`<sub>`](./sub.html) · [`<sup>`](./sup.html) · [`<time>`](./time.html) · [`<u>`](./u.html) · [`<var>`](./var.html) · [`<wbr>`](./wbr.html) · [`<del>`](./del.html) · [`<ins>`](./ins.html)

### 5. Görsel, Medya, Gömülü İçerik ve Betikler (16)
* [`<img>`](./image.html) · [`<map>`](./map.html) · [`<area>`](./area.html) · [`<audio>`](./audio.html) · [`<video>`](./video.html) · [`<track>`](./track.html) · [`<picture>`](./picture.html) · [`<source>`](./source.html) · [`<iframe>`](./iframe.html) · [`<embed>`](./embed.html) · [`<object>`](./object.html) · [`<canvas>`](./canvas.html) · [`<script>`](./script.html) · [`<noscript>`](./noscript.html) · [`<svg>`](./svg.html) · [`<math>`](./math.html)

### 6. Tablolar (10)
* [`<table>`](./table.html) · [`<caption>`](./caption.html) · [`<colgroup>`](./colgroup.html) · [`<col>`](./col.html) · [`<thead>`](./thead.html) · [`<tbody>`](./tbody.html) · [`<tfoot>`](./tfoot.html) · [`<tr>`](./tr.html) · [`<th>`](./th.html) · [`<td>`](./td.html)

### 7. Formlar (14)
* [`<form>`](./form.html) · [`<input>`](./input.html) · [`<label>`](./label.html) · [`<button>`](./button.html) · [`<select>`](./select.html) · [`<optgroup>`](./optgroup.html) · [`<option>`](./option.html) · [`<textarea>`](./textarea.html) · [`<datalist>`](./datalist.html) · [`<fieldset>`](./fieldset.html) · [`<legend>`](./legend.html) · [`<output>`](./output.html) · [`<progress>`](./progress.html) · [`<meter>`](./meter.html)

### 8. Etkileşimli Elementler ve Web Bileşenleri (6)
* [`<details>`](./details.html) · [`<summary>`](./summary.html) · [`<dialog>`](./dialog.html) · [`<slot>`](./slot.html) · [`<template>`](./template.html) · [`<custom-element>`](./custom-elements.html)

### 9. Deneysel ve Yeni Önerilen Elementler (4)
* [`<selectedcontent>`](./selectedcontent.html) · [`<fencedframe>`](./fencedframe.html) · [`<permission>`](./permission.html) · [`<model>`](./model.html)

### 10. Kullanımdan Kaldırılan Eski Elementler (31)
> Bu etiketler modern projelerde kullanılmamalıdır; rehberler geriye dönük uyumluluk bilgisi ve modern HTML5/CSS alternatiflerini gösterir.

* [`<acronym>`](./acronym.html) · [`<applet>`](./applet.html) · [`<basefont>`](./basefont.html) · [`<bgsound>`](./bgsound.html) · [`<big>`](./big.html) · [`<blink>`](./blink.html) · [`<center>`](./center.html) · [`<dir>`](./dir.html) · [`<font>`](./font.html) · [`<frame>`](./frame.html) · [`<frameset>`](./frameset.html) · [`<image>`](./image-deprecated.html) · [`<isindex>`](./isindex.html) · [`<keygen>`](./keygen.html) · [`<listing>`](./listing.html) · [`<marquee>`](./marquee.html) · [`<menuitem>`](./menuitem.html) · [`<multicol>`](./multicol.html) · [`<nextid>`](./nextid.html) · [`<nobr>`](./nobr.html) · [`<noembed>`](./noembed.html) · [`<noframes>`](./noframes.html) · [`<param>`](./param.html) · [`<plaintext>`](./plaintext.html) · [`<portal>`](./portal.html) · [`<rb>`](./rb.html) · [`<rtc>`](./rtc.html) · [`<spacer>`](./spacer.html) · [`<strike>`](./strike.html) · [`<tt>`](./tt.html) · [`<xmp>`](./xmp.html)
