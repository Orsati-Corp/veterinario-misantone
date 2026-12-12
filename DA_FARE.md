# Da fare: sito Veterinario Misantone

## GEO (farsi trovare dalle AI: ChatGPT, Claude, Perplexity, Gemini)

Stato al 12/12/2026: robots.txt aperto a tutti (GPTBot, ClaudeBot, PerplexityBot e Google-Extended ricevono le pagine), sitemap presente, scheda `VeterinaryCare` in home, `FAQPage` con 5 domande in Servizi, descrizioni chiare su ogni pagina.

1. **llms.txt** nella radice: riassunto per le AI (chi sono, servizi, orari, numeri, indirizzo). Ricordarsi che `.assetsignore` esclude `*.md`, quindi il file deve essere `.txt`.
2. **Chi siamo**: dati strutturati `Person` (o `Veterinarian` dentro `VeterinaryCare`) per il Dott. Pasquale Misantone e il Dott. Gabriele Misantone: nome, ruolo, iscrizione all'Ordine.
3. **Scheda in home** (`VeterinaryCare`): aggiungere numero urgenze, `foundingDate` 1992, elenco servizi (`hasOfferCatalog` o `availableService`).
4. **Domande in più** in Servizi (bozza da far confermare allo studio): costo indicativo della visita, animali esotici sì/no, cosa portare alla prima visita.
5. **Fuori dal sito**: scheda Google Business con recensioni; stessi orari e numeri ovunque (Google, Facebook, Instagram, sito).

## SEO: domande lunghe da Search Console (12/12/2026)

1. **Search Console**: verificare che il sito sia registrato. Proprietario lo studio (il loro account Google), Andrea utente "Completo" (Impostazioni → Utenti e autorizzazioni → Aggiungi utente). Se manca, registrarlo subito: servono 2-3 mesi di dati.
2. **Ogni 3 mesi**: Rendimento → Risultati di ricerca → ultimi 16 mesi → filtro Query "personalizzata (regex)" `^(\S+\s+){4,}\S+$` (5 parole in su: le ricerche locali sono corte; 8 parole con `{7,}`) → ordinare per impressioni. Domande con molte impressioni e clic sotto l'1% su pagine in posizione 8-15: la domanda parola per parola come titolo nella pagina che già si posiziona, risposta nelle prime due frasi (vale anche per la GEO). Testi da far confermare allo studio.

## Search Console: cosa abbiamo visto il 12/12/2026 (da fare il 13/12 mattina)

- **La proprietà registrata era quella vecchia** (`https://www.veterinariomisantone.it/`, prefisso URL del sito Wix); il sito nuovo è su `veterinariomisantone.it` senza www (il www rimanda con 301). La sitemap registrata è quella Wix del 2023: "impossibile recuperare" dal 28/11.
- **Fatto il 12/12:** aggiunta in Search Console la proprietà **Dominio** `veterinariomisantone.it`, in attesa di verifica. Il DNS è su Cloudflare (`nina`/`dimitris.ns.cloudflare.com`).
- **Da fare:** Andrea entra in Cloudflare con l'account che gestisce il dominio → record **TXT** sulla radice con il valore `google-site-verification=...` che Search Console mostra (Proprietà → Verifica) → "Verifica" → inviare `https://veterinariomisantone.it/sitemap.xml`. Verifica manuale, non "autorizza Google su Cloudflare" (darebbe a Google accesso permanente al DNS).
- **Ricerche con molte visualizzazioni e pochi clic** (16 mesi): "veterinario teramo" 2.299 / 1,5% / pos. 5,1; "clinica veterinaria teramo" 1.634 / 0,3% / 8,1; "pronto soccorso veterinario teramo" 1.118 / 1% / 9,4; "veterinaria teramo" 581 / 0,2% / 8,3.
- **Testi da preparare (prova da far rivedere, niente pubblicazione):** titolo e descrizione della home con "Urgenze" e il numero; sezione "Pronto soccorso veterinario a Teramo" (cosa fare in caso di emergenza, quando chiamare); **niente "h24"** (lo studio gestisce le urgenze ma non è aperto 24 ore). Attenzione: il titolo della home dice "Clinica Veterinaria" ma lo studio è un **ambulatorio** (in Italia "clinica veterinaria" ha requisiti propri): far confermare allo studio prima di usarlo.
- **Fuori dal sito, il peso maggiore:** scheda Google Business (recensioni, foto, categoria, orari urgenze), stessi dati ovunque.
- Il sito è stato fatto con Antigravity: le modifiche si fanno insieme ad Andrea.

## Testi

- In Servizi resta "amico a quattro zampe": riscriverlo come in home.

## Regola nata il 12/12/2026

Dopo ogni modifica a `css/stile.css` o `nav.js` aggiornare `?v=AAAAMMGG` nei link di tutte le pagine (vedi CLAUDE.md).
