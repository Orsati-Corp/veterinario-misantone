# Sicurezza: Ambulatorio Veterinario Misantone

- **CSP (`_headers`):** `script-src 'self'` (zero script inline eseguibili); `frame-src` ristretto a `https://maps.google.com https://www.google.com`.
- **File esclusi dal deploy:** `.assetsignore` impedisce la pubblicazione di `*.md`, `.github`, `DNS.md`, `controlla.py` e `foto-originali/`.
- **Posta (`mail.register.it`):** record `MX` su Cloudflare mai gestito con Email Routing; nessun modulo con salvataggio dati sul sito.
- **Vincoli L. 145/2018:** nessun termine *"clinica"*, *"h24"* o promozionale riferito alla struttura.
