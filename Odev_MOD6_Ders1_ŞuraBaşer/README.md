# Kişisel Portföy Sitesi — Şura Başer

HTML5 semantik yapısı ve CSS Flexbox kullanılarak hazırlanmış, tek sayfalık kişisel portföy projesi.

## İçerik

- [`index.html`](index.html) — Hakkında, Projeler ve İletişim bölümlerini içeren tek sayfalık portföy sitesi.
- [`style.css`](style.css) — Sayfanın tüm görsel stilleri (Flexbox tabanlı kart listesi, sabit navigasyon, gradient arka plan, responsive breakpoint'ler vb.).
- [`sura-baser-cv.pdf`](sura-baser-cv.pdf) — İndirilebilir özgeçmiş dosyası.

Kullanılan semantik etiketler: `header`, `nav`, `main`, `section`, `article`, `footer`.

### CSS Özgüllük (Specificity) Örnekleri
CSS'te çakışan kuralların hangisinin kazanacağını gösteren üç kısa referans örneği:

| Dosya | Karşılaştırma | Kazanan |
|---|---|---|
| [`spec-cascade.html`](spec-cascade.html) | Aynı özgüllükte iki `.demo` kuralı | Kaynak sırasında sonra gelen kural |
| [`spec-id-class.html`](spec-id-class.html) | `#kimlik` vs `.sinif` | ID seçicisi (`#kimlik`) |
| [`spec-inline.html`](spec-inline.html) | Inline `style` vs `.metin` | Inline stil |

## Özellikler
- Responsive tasarım (mobil/tablet/masaüstü breakpoint'leri)
- Erişilebilir klavye navigasyonu (`:focus-visible` stilleri)
- Semantik HTML5 yapısı

## Kullanılan Teknolojiler
- HTML5
- CSS3 (Flexbox, CSS Custom Properties, gradient, backdrop-filter, media queries)

## Nasıl Çalıştırılır
Herhangi bir kurulum gerektirmez. `index.html` dosyasını tarayıcıda açmanız yeterlidir:

```bash
open index.html
```

## Geliştirici
**Şura Başer**
📧 [basersura@gmail.com](mailto:basersura@gmail.com)
