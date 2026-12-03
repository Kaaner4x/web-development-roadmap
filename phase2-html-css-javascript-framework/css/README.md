# CSS Kapsamlı Modül Rehberleri

Bu klasör, CSS'i temellerden modern özelliklere ve ölçeklenebilir mimariye kadar adım adım anlatan **23 sıralı Türkçe rehber modülü** ve bir ana dizin sayfası ([index.html](./index.html)) içerir. HTML klasöründeki etiket tabanlı rehberlerden farklı olarak CSS konuları **kavram ve modül odaklı** düzenlenmiştir.

## Nasıl Kullanılır?

1. Tarayıcınızda **[index.html](./index.html)** dosyasını açarak 23 modülün tamamını sıralı şekilde görüntüleyebilirsiniz.
2. Her modülün üstünde yer alan `.breadcrumb` bağlantısıyla dizine dönebilir, sayfa altındaki **Önceki / Dizin / Sonraki** gezinme çubuğuyla öğrenme sırasını takip edebilirsiniz.
3. Tüm dosyalar bağımsız HTML5 belgeleridir; derleyici veya harici paket olmadan doğrudan tarayıcıda açılıp canlı demolar denenebilir.
4. Diğer rehberlere geçmek için [../html/README.md](../html/README.md) ([HTML Dizini](../html/index.html)) veya [../javascript/README.md](../javascript/README.md) ([JavaScript Dizini](../javascript/index.html)) sayfalarını kullanabilirsiniz.

## Her Modülde Neler Var?

* **Kavramsal Anlatım ve Özellik Tabloları:** Temel sözdizimi, değerler ve tarayıcı davranışları.
* **Canlı Etkileşimli Demolar:** Sayfa içinde doğrudan çalışan görsel karşılaştırmalar ve örnekler.
* **Tarayıcı Desteği ve `@supports` Kullanımı:** Özellikle yeni/deneysel CSS özelliklerinde güvenli ilerleme (progressive enhancement) örnekleri.
* **Performans ve Erişilebilirlik (a11y) Notları:** `prefers-reduced-motion`, WCAG kontrast, odak göstergeleri ve GPU dostu animasyon ilkeleri.
* **Sık Yapılan Hatalar (Anti-Patterns):** Gerçek projelerde en çok karşılaşılan tuzaklar ve doğru çözümler.

---

## Modül Sırası (01 – 23)

### Temeller ve Kaskad (01 – 04)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 01 | Sözdizimi & CSS Ekleme | [syntax-ve-ekleme.html](./syntax-ve-ekleme.html) | Inline/internal/external CSS, kural yapısı, yorumlar, yükleme sırası |
| 02 | Seçiciler | [selectors.html](./selectors.html) | Temel, nitelik ve birleştirici seçiciler (`>`, `+`, `~`), modern seçiciler |
| 03 | Kaskad, Özgüllük & Kalıtım | [cascade-specificity-inheritance.html](./cascade-specificity-inheritance.html) | Özgüllük hesabı, `@layer`, `!important`, `inherit`/`initial`/`unset`/`revert` |
| 04 | Sözde Sınıflar & Elementler | [pseudo-classes-and-elements.html](./pseudo-classes-and-elements.html) | `:hover`, `:focus-visible`, `:nth-child`, `:is()`, `:where()`, `:has()`, `::before`/`::after` |

### Kutu, Birimler ve Görsel Stil (05 – 11)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 05 | Kutu Modeli | [box-model.html](./box-model.html) | `content-box` vs `border-box`, margin çökmesi (margin collapse), `aspect-ratio` |
| 06 | Birimler & Değerler | [units-and-values.html](./units-and-values.html) | `px`, `rem`, `em`, `vh`/`svh`/`dvh`, `ch`, `calc()`, `min()`, `max()`, `clamp()` |
| 07 | Renkler & Arka Planlar | [colors-and-backgrounds.html](./colors-and-backgrounds.html) | `hex`, `rgb`, `hsl`, `oklch`, `color-mix()`, `currentColor`, gradyanlar, `background-*` |
| 08 | Tipografi | [typography.html](./typography.html) | Font yığınları, `@font-face`, değişken fontlar, `line-clamp`, `text-wrap` |
| 09 | Listeler & Sayaçlar | [lists-and-counters.html](./lists-and-counters.html) | `list-style`, `::marker`, `@counter-style`, `counter-reset`/`counter()`/`counters()` |
| 10 | Kenarlıklar, Gölgeler & Efektler | [borders-shadows-effects.html](./borders-shadows-effects.html) | `border-radius`, `outline` vs `border`, katmanlı `box-shadow`, `text-shadow`, `opacity` |
| 11 | Filtreler, Maskeler & Karışım Modları | [filters-masks-blend.html](./filters-masks-blend.html) | `filter`, `backdrop-filter`, `mix-blend-mode`, `clip-path`, `mask-image`, `isolation` |

### Düzen (Layout) ve Duyarlı Tasarım (12 – 16)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 12 | Normal Akış, Display & Overflow | [display-and-flow.html](./display-and-flow.html) | `block`/`inline`/`inline-block`/`flow-root` (BFC), `overflow: clip`, `sr-only` |
| 13 | Konumlandırma & z-index | [positioning-and-stacking.html](./positioning-and-stacking.html) | `relative`/`absolute`/`fixed`/`sticky`, `inset`, stacking context tuzakları |
| 14 | Flexbox | [flexbox.html](./flexbox.html) | Ana/çapraz eksen, `flex-grow`/`shrink`/`basis`, `gap`, `min-width: 0` çözümü |
| 15 | Grid | [grid.html](./grid.html) | `fr`, `repeat()`, `minmax()`, `auto-fit` vs `auto-fill`, `grid-template-areas`, `subgrid` |
| 16 | Duyarlı Tasarım & Sorgular | [responsive-and-queries.html](./responsive-and-queries.html) | Mobile-first, `@media` aralık sözdizimi, `prefers-*`, Container Queries (`@container`) |

### Hareket, Etkileşim ve Modern CSS (17 – 23)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 17 | Dönüşümler | [transforms.html](./transforms.html) | `translate`/`rotate`/`scale`/`skew`, bağımsız özellikler, 3D `perspective` ve kart çevirme |
| 18 | Geçişler & Animasyonlar | [transitions-and-animations.html](./transitions-and-animations.html) | `transition`, `@keyframes`, `cubic-bezier`, `prefers-reduced-motion`, scroll-driven animations |
| 19 | Kaydırma & Kullanıcı Etkileşimi | [scroll-and-interaction.html](./scroll-and-interaction.html) | `scroll-snap`, `scroll-margin`, `overscroll-behavior`, `scrollbar-*`, `cursor`, `touch-action` |
| 20 | Özel Özellikler & Nesting | [custom-properties-and-nesting.html](./custom-properties-and-nesting.html) | `var()`, JS ile dinamik tema, `@property`, yerleşik CSS Nesting (`&`) |
| 21 | Mantıksal Özellikler, Tablolar & Formlar | [logical-properties-and-tables-forms.html](./logical-properties-and-tables-forms.html) | `writing-mode`, `margin-inline`/`padding-block`, tablo ve modern form stillendirme |
| 22 | Modern CSS Özellikleri | [modern-css-features.html](./modern-css-features.html) | `@scope`, Anchor Positioning, Popover API, View Transitions, `@starting-style`, `content-visibility` |
| 23 | CSS Mimarisi & En İyi Uygulamalar | [css-architecture-and-best-practices.html](./css-architecture-and-best-practices.html) | BEM, Utility-first, `@layer` mimarisi, reset vs normalize, performans ve Stylelint |
