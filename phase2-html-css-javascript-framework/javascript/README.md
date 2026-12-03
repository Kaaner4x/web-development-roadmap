# Modern JavaScript Kapsamlı Modül Rehberleri

Bu klasör, JavaScript'i dil çekirdeğinden asenkron programlamaya, DOM/Web API'lerinden performans, güvenlik ve modern mimariye kadar adım adım anlatan **24 sıralı Türkçe rehber modülü** ve bir ana dizin sayfası ([index.html](./index.html)) içerir.

## Nasıl Kullanılır?

1. Tarayıcınızda **[index.html](./index.html)** dosyasını açarak 24 modülün tamamını kategorilere ayrılmış şekilde görebilir ve arama kutusuyla anında filtreleyebilirsiniz.
2. Her modülün üstündeki `.breadcrumb` bağlantısıyla dizine dönebilir, sayfa altındaki **Önceki / Dizin / Sonraki** çubuğuyla öğrenme sırasını takip edebilirsiniz.
3. Tüm dosyalar bağımsız HTML5 belgeleridir; herhangi bir derleyici veya sunucu gerekmeden doğrudan tarayıcıda açılıp içlerindeki canlı `<script>` demoları çalıştırılabilir.
4. Diğer rehber serilerine geçmek için [../html/README.md](../html/README.md) ([HTML Dizini](../html/index.html)) veya [../css/README.md](../css/README.md) ([CSS Dizini](../css/index.html)) sayfalarını kullanabilirsiniz.

## Her Modülde Neler Var?

* **Kavramsal Anlatım ve Karşılaştırma Tabloları:** Dil kuralları, API davranışları ve modern ES6+ / ES2025 özellikleri.
* **Canlı Etkileşimli JavaScript Demoları:** Sayfa içinde doğrudan butonlarla çalıştırılabilen, anlık konsol çıktısı (`.demo-output`) üreten örnekler.
* **Performans, Güvenlik ve Erişilebilirlik Notları:** XSS koruması, bellek sızıntısı önleme, tarayıcı desteği ve en iyi uygulamalar.
* **Sık Yapılan Hatalar (Anti-Patterns):** Gerçek projelerde en sık karşılaşılan JavaScript tuzakları ve doğru çözümler.

---

## Modül Sırası (01 – 24)

### 1. Temeller ve Dil Çekirdeği (01 – 06)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 01 | Sözdizimi, Script Yükleme & DevTools | [syntax-ve-ekleme.html](./syntax-ve-ekleme.html) | `<script>` `defer`/`async`/`type="module"`, Strict Mode, ASI, `console` metodları |
| 02 | Değişkenler & Veri Tipleri | [variables-and-data-types.html](./variables-and-data-types.html) | `var`/`let`/`const`, 7 primitif tip, `typeof`, değer vs referans, coercion, truthy/falsy |
| 03 | Operatörler & Kontrol Akışı | [operators-and-control-flow.html](./operators-and-control-flow.html) | `===` vs `==`, `??`, `?.`, kısa devre, `switch`, `for...of` vs `for...in` |
| 04 | Fonksiyonlar, Scope & Hoisting | [functions-and-scope.html](./functions-and-scope.html) | Declaration/Expression/Arrow, varsayılan & rest parametreler, Scope Chain, TDZ |
| 05 | Closures & `this` Bağlama Kuralları | [closures-and-this.html](./closures-and-this.html) | Lexical Environment, Closure, `call`/`apply`/`bind`, Arrow `this`, IIFE & Currying |
| 06 | String, Number, Math, Date & Intl | [strings-numbers-math-date.html](./strings-numbers-math-date.html) | Template Literals, IEEE 754, `BigInt`, `Math`, `Date` ve `Intl` yerelleştirme |

### 2. Veri Yapıları, Koleksiyonlar ve OOP (07 – 13)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 07 | Diziler (Arrays) & Modern Metodlar | [arrays-and-methods.html](./arrays-and-methods.html) | `map`/`filter`/`reduce`/`flatMap`, ES2023 `toSorted`/`toReversed`/`with` |
| 08 | Nesneler (Objects) & Destructuring | [objects-and-descriptors.html](./objects-and-descriptors.html) | Destructuring, Spread/Rest, `Object.entries`/`freeze`, descriptors, `structuredClone` |
| 09 | Map, Set, WeakMap, WeakSet & Symbol | [collections-map-set-symbol.html](./collections-map-set-symbol.html) | `Map` vs `Object`, `Set` küme metodları, `WeakMap`/`WeakSet`, `Symbol` |
| 10 | İteratörler, Generator'lar & RegExp | [iterators-generators-regex.html](./iterators-generators-regex.html) | `Symbol.iterator`, `function*`/`yield`, `RegExp` ve canlı test aracı |
| 11 | Prototipler & ES6 Sınıfları (Classes) | [prototypes-and-classes.html](./prototypes-and-classes.html) | Prototip zinciri, `class`, `extends`/`super`, `#private`, `static`, Composition |
| 12 | Hata Yönetimi & Hata Ayıklama | [error-handling-and-debugging.html](./error-handling-and-debugging.html) | `try`/`catch`/`finally`, özel `Error` sınıfları, `cause`, stack trace, `debugger` |
| 13 | ES Modülleri (ESM) & Kod Organizasyonu | [modules-and-esm.html](./modules-and-esm.html) | `import`/`export`, dinamik `import()`, Top-Level `await`, CommonJS, Tree-Shaking |

### 3. Asenkron JavaScript ve Ağ İletişimi (14 – 16)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 14 | Event Loop, Call Stack & Görev Kuyrukları | [event-loop-and-concurrency.html](./event-loop-and-concurrency.html) | Call Stack, Web APIs, Microtask vs Macrotask, `queueMicrotask`, `rAF` |
| 15 | Promise'ler & `async`/`await` | [promises-and-async-await.html](./promises-and-async-await.html) | `Promise.all`/`allSettled`/`race`/`any`, sıralı vs paralel `await`, hata yakalama |
| 16 | Fetch API, AbortController & Ağ İletişimi | [fetch-and-network-apis.html](./fetch-and-network-apis.html) | `fetch()`, `response.ok`, `AbortController`, CORS, WebSockets ve SSE |

### 4. DOM, Olaylar ve Tarayıcı Web API'leri (17 – 20)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 17 | DOM Seçimi & Manipülasyonu | [dom-manipulation.html](./dom-manipulation.html) | `querySelector`, `textContent` vs `innerHTML`, `classList`, `dataset`, `DocumentFragment` |
| 18 | Olaylar (Events) & Event Delegation | [events-and-delegation.html](./events-and-delegation.html) | Capturing/Bubbling, `target` vs `currentTarget`, Delegation, `CustomEvent` |
| 19 | Formlar, Doğrulama & Debounce/Throttle | [forms-and-validation.html](./forms-and-validation.html) | `FormData`, Constraint Validation API, gerçek zamanlı doğrulama, Debounce/Throttle |
| 20 | Tarayıcı Depolama & Modern Web API'leri | [browser-storage-and-apis.html](./browser-storage-and-apis.html) | `localStorage`/`sessionStorage`, Cookies, `IndexedDB`, `URL`, `Clipboard`, `IntersectionObserver` |

### 5. Modern JavaScript, Performans, Güvenlik & Mimari (21 – 24)
| # | Modül | Dosya | Öne Çıkan Konular |
| --- | --- | --- | --- |
| 21 | Fonksiyonel Programlama & Değişmezlik | [functional-programming-and-immutability.html](./functional-programming-and-immutability.html) | Pure Functions, Immutability, Higher-Order Functions, Composition, Memoization |
| 22 | Metaprogramlama: `Proxy` & `Reflect` | [metaprogramming-proxy-reflect.html](./metaprogramming-proxy-reflect.html) | Proxy tuzakları, `Reflect`, mini Reactive State, doğrulama/loglama desenleri |
| 23 | Performans, Bellek Yönetimi & Web Workers | [performance-memory-and-workers.html](./performance-memory-and-workers.html) | Garbage Collection, Memory Leaks, Layout Thrashing, Web Workers, `performance.now()` |
| 24 | Güvenlik, Test, Mimari & TypeScript'e Geçiş | [security-testing-and-architecture.html](./security-testing-and-architecture.html) | XSS/CSRF, Prototype Pollution, Observer/Module desenleri, test ve TypeScript'e geçiş |
