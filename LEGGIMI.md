# Premamapp – web app per iPhone

Cartella pronta da pubblicare. Contiene solo il programma: i dati (date, voci, allegati) restano nella memoria del telefono di chi la usa e non passano mai dal sito.

## File

| File | A cosa serve |
|---|---|
| index.html | L'app |
| sw.js | Funzionamento offline (tiene in memoria il programma, mai i dati) |
| manifest.webmanifest | Nome e icona per la schermata Home |
| apple-touch-icon.png, icon-192.png, icon-512.png, icon-maskable-512.png | Icone |

## 1. Pubblicarla su GitHub Pages (gratis, circa 10 minuti)

1. Crea un account gratuito su github.com (se non lo hai).
2. In alto a destra: **+ › New repository**. Nome: `premamapp`. Visibilità: **Public**. Poi **Create repository**.
3. Nella pagina del repository tocca **uploading an existing file** e trascina tutti i file di questa cartella (i file, non la cartella). Poi **Commit changes**.
4. Vai su **Settings › Pages**. In *Build and deployment* scegli **Source: Deploy from a branch**, **Branch: main**, cartella **/(root)**, poi **Save**.
5. Dopo 1-2 minuti l'app è online all'indirizzo `https://TUO-NOME-UTENTE.github.io/premamapp/` (lo trovi in cima alla pagina Settings › Pages).

Nota privacy: il repository pubblico contiene solo il codice, nessun dato. Come ogni sito, GitHub registra l'indirizzo IP di chi scarica l'app. Il tuo nome utente GitHub compare nell'indirizzo: se preferisci, crea un account con un nome neutro.

## 2. Installarla sull'iPhone

1. Manda il link a tua moglie (anche su Telegram).
2. Se si apre dentro Telegram, tocca **⋯ › Apri in Safari**: l'installazione si fa solo da Safari.
3. In Safari: **Condividi** (quadrato con freccia) › **Aggiungi alla schermata Home** › **Aggiungi**.
4. Da qui in poi va aperta **dall'icona**. L'app installata e Safari hanno memorie separate: i dati vanno inseriti solo nell'app installata.

Al primo avvio chiede le date. Per riprendere quello che ha già scritto in MartinApp sul computer: manda il file MartinApp.html sul telefono, salvalo in File, poi in Premamapp **Profilo › Ripristina backup** e scegli quel file.

## 3. Backup (importante)

I dati esistono solo su quel telefono. **Profilo › Esporta backup** crea un unico file cifrato (AES-256, password scelta dall'utente) con date, voci e allegati. Va salvato in File o iCloud Drive. Lo stesso file serve per avere i dati su un altro telefono (**Ripristina backup**): i telefoni non si sincronizzano da soli, il ripristino sostituisce i dati presenti.

Senza password il backup non si apre: non esiste un modo per recuperarla.

## 4. Aggiornare l'app

Sostituisci `index.html` nel repository e in `sw.js` cambia il numero di versione nella prima riga di codice (es. `premamapp-v1.0` → `premamapp-v1.1`). I telefoni scaricano la nuova versione alla prima apertura con connessione e la usano da quella successiva. I dati non vengono toccati.
