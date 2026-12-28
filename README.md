# AI Nero ERP — təqdimat saytı

Statik sayt (build addımı yoxdur). Dillər: AZ / EN / RU. Ünvan: https://aineroerp.online/

## Fayllar

| Fayl | Nə üçün |
|---|---|
| `index.html` | Bütün sayt (CSS, JS, modul məlumatı `<script id="productData">`-da) |
| `guides/*.pdf` | Modul bələdçiləri |
| `og-image.png` | Sosial şəbəkə önizləməsi (1200x630) |
| `sitemap.xml`, `robots.txt` | Axtarış sistemləri üçün (`/guides/` indekslənmir) |
| `CNAME` | GitHub Pages-də `aineroerp.online` domeni |
| `.nojekyll` | GitHub Pages-in Jekyll emalını söndürür |

## GitHub Pages-də yayımlamaq

1. Bütün faylları və `guides/` qovluğunu repo-nun KÖKÜNə yüklə (köhnə `index.html`-i əvəz et). `CNAME` olmasa domen hər yükləmədə sıfırlanır.
2. Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)`.
3. Custom domain: `aineroerp.online` (CNAME faylı onu avtomatik yazır). `Enforce HTTPS` qutusunu işarələ.
4. DNS: `aineroerp.online` üçün GitHub Pages A qeydləri (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153); `www` üçün `<istifadəçi>.github.io`-ya CNAME.

## Məzmunu dəyişmək

- Modullar, alt bölmələr, sənəd növləri, addımlar: `productData` JSON-u (hər sahə `az/en/ru`).
- İnterfeys mətnləri: `ui` obyekti (`az`, `en`, `ru` açarları, `data-t` atributu ilə bağlıdır).
- Bələdçi kartları: `<section id="guides">`; mətnlər `ui`-da `g1t..g6d` açarlarıdır.
- `sitemap.xml`-də `lastmod`-u kontent dəyişəndə yenilə.
