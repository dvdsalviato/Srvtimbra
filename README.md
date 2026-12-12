# Timbrature

Timbracartellino personale: Entrata/Uscita, calendario, storico, riepilogo mensile
(ordinarie, straordinari a quarti d'ora, ferie, permessi, malattia, mancanti).
Firebase Hosting + Firestore + login Google. Installabile come app su PC e telefono.

## File
- `index.html` – tutta l'app
- `firebase-config.js` – configurazione web del progetto Firebase
- `firestore.rules` – ogni utente vede solo `users/{uid}/...`
- `manifest.webmanifest`, `sw.js`, `icon-*.png` – installazione come app (PWA)
- `.github/workflows/deploy.yml` – pubblica su Firebase a ogni push su `main`

## Dati
- `users/{uid}/days/{AAAA-MM-GG}` → `{punches:[{in,out}], abs:[{type,from,to}], note, t}`
- `users/{uid}/meta/settings` → orario aziendale, arrotondamento, tolleranza, patrono

## Setup (una volta)
1. Firebase: nuovo progetto, Authentication → Google abilitato, Firestore creato,
   regole da `firestore.rules`, app Web registrata → config in `firebase-config.js`.
2. GitHub → Settings → Secrets and variables → Actions:
   - secret `FIREBASE_SERVICE_ACCOUNT` = JSON della chiave dell'account di servizio
   - variable `FIREBASE_PROJECT_ID` = id del progetto
3. Push su `main` → online su `https://<id-progetto>.web.app`

## Backup
Orari → Copia di sicurezza → Esporta/Importa JSON.
