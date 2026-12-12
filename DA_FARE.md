# Da fare: sito Veterinario Misantone

## GEO (farsi trovare dalle AI: ChatGPT, Claude, Perplexity, Gemini)

Stato al 12/12/2026: robots.txt aperto a tutti (GPTBot, ClaudeBot, PerplexityBot e Google-Extended ricevono le pagine), sitemap presente, scheda `VeterinaryCare` in home, `FAQPage` con 5 domande in Servizi, descrizioni chiare su ogni pagina.

1. **llms.txt** nella radice: riassunto per le AI (chi sono, servizi, orari, numeri, indirizzo). Ricordarsi che `.assetsignore` esclude `*.md`, quindi il file deve essere `.txt`.
2. **Chi siamo**: dati strutturati `Person` (o `Veterinarian` dentro `VeterinaryCare`) per il Dott. Pasquale Misantone e il Dott. Gabriele Misantone: nome, ruolo, iscrizione all'Ordine.
3. **Scheda in home** (`VeterinaryCare`): aggiungere numero urgenze, `foundingDate` 1992, elenco servizi (`hasOfferCatalog` o `availableService`).
4. **Domande in più** in Servizi (bozza da far confermare allo studio): costo indicativo della visita, animali esotici sì/no, cosa portare alla prima visita.
5. **Fuori dal sito**: scheda Google Business con recensioni; stessi orari e numeri ovunque (Google, Facebook, Instagram, sito).

## Testi

- In Servizi resta "amico a quattro zampe": riscriverlo come in home.

## Regola nata il 12/12/2026

Dopo ogni modifica a `css/stile.css` o `nav.js` aggiornare `?v=AAAAMMGG` nei link di tutte le pagine (vedi CLAUDE.md).
