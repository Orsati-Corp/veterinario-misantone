# Architettura: Ambulatorio Veterinario Misantone

- **Tipo sito:** statico HTML5 + Tailwind CSS + `nav.js` vanilla (Fascia 1 senza CMS).
- **Hosting:** Cloudflare Workers Static Assets (`wrangler.jsonc`).
- **Pagine:** `index.html`, `chi-siamo.html`, `servizi.html`, `contattaci.html`, `privacy.html`, `404.html`, `sitemap.xml`, `robots.txt`, `llms.txt`.
- **Controlli automatici:** `python3 controlla.py` verifica link, ancore, contrasti/immagini, header comuni e regole base.
