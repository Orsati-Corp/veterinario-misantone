# Runbook di subentro: Ambulatorio Veterinario Misantone

Procedura per controllare e pubblicare da zero `veterinariomisantone.it`.

## 1. Asset e proprietà

- **Dominio:** `veterinariomisantone.it` su **Register.it** (intestato al cliente).
- **Posta aziendale:** `mail.register.it` (`MX` su Cloudflare: **non toccare mai**).
- **Cloudflare Workers & DNS:** account Cloudflare del cliente.
- **Stack:** sito statico HTML + Tailwind (`css/stile.css`, `nav.js`, `controlla.py`).

## 2. Requisiti e controllo locale

```bash
cd "Veterinario Misantone 2026"
python3 controlla.py
node --check nav.js
```

Se si modifica `tailwind.input.css`, rigenerare `css/stile.css` e aggiornare `?v=AAAAMMGG` in tutte le pagine HTML.

## 3. Pubblicazione su Cloudflare Workers (da copia pulita, solo con ok cliente)

```bash
npx wrangler login
npx wrangler whoami   # verifica che sia l'account del cliente
npx wrangler deploy
```

*(I file `.md`, `.github`, `.git`, `foto-originali/` e `controlla.py` restano esclusi dal deploy tramite `.assetsignore`.)*
