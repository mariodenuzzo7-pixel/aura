# Aura — versione personale (fase 1)

App web da aggiungere alla Home dell'iPhone. I dati restano sul telefono; il backup si esporta da Profilo → Esporta backup e si salva su iCloud Drive.

## Pubblicarla gratis con GitHub Pages

1. Crea un repository su GitHub, per esempio `aura`.
2. Carica questi file nella cartella principale: `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-192.png`, `icon-512.png`.
3. Nel repository: Settings → Pages → Branch `main`, cartella `/ (root)` → Save.
4. Dopo un minuto l'app è su `https://<tuo-utente>.github.io/aura/`.

## Installarla sull'iPhone

1. Apri l'indirizzo in **Safari**.
2. Tocca Condividi → Aggiungi alla schermata Home.
3. Aprila sempre dall'icona: i dati dell'app installata sono separati da quelli di Safari.

## Aggiornamenti

Sostituisci `index.html` nel repository. Se cambi altri file, aumenta il numero in `CACHE` dentro `sw.js` (per esempio `aura-v2`).
