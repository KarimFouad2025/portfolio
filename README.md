# موقع البورتفوليو — كريم فؤاد مصطفى

الصفحة الإنجليزية `index.html` · الصفحة العربية `ar/index.html` · الستايل المشترك `style.css` · صور الشاشة في `assets/`.

الموقع منشور على GitHub Pages من الريبو ده نفسه. أي تعديل تعمله على `index.html` أو `ar/index.html` بيتنشر لوحده بعد دقيقة، مفيش build ومفيش أدوات تتنصب.

Static portfolio site (English + Arabic). No build step: edit `index.html` or `ar/index.html`, commit, and GitHub Pages serves it.

## الصور والمعاينة

- `assets/karim.jpg` — الصورة الشخصية في أعلى الصفحة. مقاس ٨٠٠×١٠٠٠ (٤:٥).
- `assets/og-en.jpg` و`assets/og-ar.jpg` — كروت معاينة اللينك، ١٢٠٠×٦٣٠. دي اللي بتظهر لما اللينك يتبعت على واتساب أو لينكد إن.
- عمود الصور في الصفحة (`.photos`) بياخد أي عدد: زوّد `<figure class="photo">` جوّاه وحطّ الصورة في `assets/`، وشيل `photo--lead` من الصور الإضافية.
- لو غيّرت صورة الكارت، خلي المقاس ١٢٠٠×٦٣٠ بالظبط وحدّث `og:image:width` و`og:image:height`. واتساب بيكاش الصورة القديمة، فبعد التغيير ممكن تحتاج تجرّب اللينك بمتغيّر زيادة زي `?v=2`.

## Photos and link preview

- `assets/karim.jpg` — the portrait at the top of the page, 800x1000 (4:5).
- `assets/og-en.jpg` and `assets/og-ar.jpg` — the link preview cards, 1200x630. These are what WhatsApp and LinkedIn show when the link is pasted.
- The photo column (`.photos`) takes any number: add a `<figure class="photo">` inside it, drop the file in `assets/`, and remove `photo--lead` from the extra ones.
- If you replace a card, keep it exactly 1200x630 and update `og:image:width` and `og:image:height`. WhatsApp caches the old card, so after a change test the link with a query string like `?v=2`.
