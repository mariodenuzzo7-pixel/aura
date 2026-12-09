# Aura — guida per Claude Code

Versione personale dell'app **"Aura - Feel Alive Again"** (App Store): tracker di abitudini gamificato.
Serve solo a Mario: web app installata sulla Home dell'iPhone, dati in locale sul telefono.
Repo **pubblico** `mariodenuzzo7-pixel/aura`, pubblicato con **GitHub Pages** (branch `main`, cartella radice) → `https://mariodenuzzo7-pixel.github.io/aura/`.

## Regole di lavoro
- Rispondi e scrivi testi, commenti e commit **in italiano**, brevi. Commit a nome di Mario (`Mario De Nuzzo`).
- Il repo è pubblico: niente dati personali, segreti o chiavi.
- Metodo scelto da Mario: prima studio e pianificazione, poi costruzione. Per funzioni nuove proponi prima, poi implementa.
- Stile scelto: **"Diario personale"**: chiaro, sobrio, carta calda (`#fbfaf7`), calendario a quadratini. Tema scuro disponibile. Niente effetti vistosi.
- Prova prima di dire "fatto": apri la pagina (Playwright o browser, viewport iPhone ~390×844), controlla errori in console e i flussi toccati.

## File
| File | Cosa fa |
|---|---|
| `index.html` | **Tutta** l'app (HTML+CSS+JS, ~87 KB, nessuna dipendenza, nessun build). |
| `sw.js` | Service worker: rete prima, cache come riserva. Costante `CACHE` (ora `aura-v5`). |
| `manifest.json` | PWA (standalone, icone). |
| `icon-180/192/512.png` | Icone (180 = apple-touch-icon). |
| `README.md` | Pubblicazione e installazione. |

**Aggiornamenti:** se cambi file diversi da `index.html`, **aumenta `CACHE` in `sw.js`** (es. `aura-v6`), altrimenti l'iPhone tiene la versione vecchia.

## Dati
- Tutto in `localStorage`, chiave `KEY = 'aura-diario-v1'`, oggetto `S` (vedi `blank()`).
- **Mai rompere i dati esistenti**: ogni campo nuovo va aggiunto in `blank()` e, se serve, sistemato in `migrate()` (versione schema `S.v`, ora 3).
- Backup: Profilo → Esporta backup (file JSON da salvare su iCloud Drive). L'app installata ha dati separati da Safari.
- Funzioni chiave: `load`, `save`, `migrate`, `commit`, `renderAll`.

## Meccaniche
- **Quattro aree** come l'originale: Personalità (`pers`), Corpo (`corpo`), Mente (`mente`), Anima (`anima`), valori 0–100.
- **Abitudini**: momento della giornata, giorni specifici (`days`), quantità (`target`, es. acqua con bicchiere animato), pausa. Tappe a **7/22/66 giorni**.
- **Penalità**: morbide di default (ferita solo dal 2° giorno mancato: −3 vita); **modalità Hard** per singola abitudine (150 punti invece di 100, −6 vita dal 1° giorno). Calcolo nel `rollover()` al cambio giorno.
- **Punti vita** (`hp`, max 50, +10 a liv. 12 e 18): a 0 si "muore" → si scende di un livello e si perde metà delle monete (`die`).
- **Aura (XP) e livelli**: soglia `lvFloor(L) = 250·L·(L−1)`; monete = XP/10; bonus monete a ogni livello nuovo; sblocchi in `UNLOCKS` (titoli, colori `ACCENTS`, 2ª side quest, timer 90 min…). Classe dal livello 10 (`CLASSES`, +20% su un'area).
- **Serie**: giornata perfetta = +100 aura; ogni 7 perfette un **gettone di riparazione** (max 3, 5 dal liv. 8). Ferie (`vac`, `vacDays`) congelano tutto.
- **Side quest** giornaliere (`QUESTS`, cambio una volta) + **quest personali**; **timer di concentrazione** (25/50/90 min, ricompense in `REW`).
- **Missioni dal vault** (`S.missions`: `{id,text,due,urg,done,got}`): Importa `missioni.json` (generato dal second brain di Mario, `tipo:'aura-missioni'`) → Fatta = 300/200/100 aura per urgenza r/g/v, +50 se entro scadenza; Annulla solo in giornata; Esporta fatte → `aura-missioni-fatte-*.json` (`tipo:'aura-missioni-fatte'`). A ogni import restano solo le missioni presenti nel file. **I contenuti delle missioni non vanno mai nel repo.**
- **Negozio premi** (ricompense con costo in monete), **trofei** (`TROPHIES`), **sfida e resoconto settimanale**, **grafico**.
- **Test iniziale** di 12 domande (`QS`) per le aree di partenza.
- Schede: **Oggi · Abitudini · Quest · Premi · Profilo**.

## Decisioni già prese (non riproporre)
- Niente **notifiche** per ora.
- Niente **bilancio serale** (secondo Mario serve a poco).
- Nessun backend o account: solo dati locali + backup manuale.

## Cronologia
- 06/12: prima versione; poi giorni, quantità, premi, trofei, settimana, tema scuro; acqua con bicchiere animato.
- 07/12: sfida settimanale senza sfide impossibili; punti vita e ricompense dei livelli.
- 09/12: missioni dal vault (import/export JSON), schema v3.
