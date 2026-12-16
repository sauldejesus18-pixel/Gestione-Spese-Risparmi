# Gestione Spese & Risparmi

Applicazione web progressiva (PWA) in italiano per la gestione personale di entrate, uscite, budget e obiettivi di risparmio.

## Pubblicazione su GitHub Pages
1. Crea un repository GitHub, ad esempio `gestione-spese-risparmi`.
2. Carica nella root del repository tutti i file contenuti in questa cartella.
3. Apri **Settings → Pages**.
4. In **Build and deployment**, seleziona **Deploy from a branch**.
5. Seleziona il branch `main` e la cartella `/ (root)`, quindi salva.
6. Attendi la pubblicazione e apri l'indirizzo GitHub Pages generato.

## Installazione su Android
Apri il sito pubblicato con Chrome, premi il menu ⋮ e scegli **Installa app** oppure **Aggiungi a schermata Home**.

## Icona app
Il progetto include l’icona scelta (numero 5, portafoglio minimal su fondo scuro) in formato PNG: `icon-192.png` e `icon-512.png` per l’installazione PWA, `apple-touch-icon.png` per i dispositivi Apple e `favicon.png` per le schede del browser.

## Funzioni
- Dashboard mensile con entrate, uscite e disponibilità.
- Registro movimenti con inserimento, modifica, ricerca e cancellazione.
- Stipendio mensile di riferimento e percentuale di risparmio suggerita.
- Budget per categoria.
- Obiettivi di risparmio e registrazione degli accantonamenti.
- Esportazione backup JSON, ripristino backup e CSV dei movimenti.
- Interfaccia responsive e cache offline tramite service worker.

## Dati e privacy
I dati sono salvati nel `localStorage` del browser sul dispositivo. Non vengono inviati a un server. La modalità attuale non sincronizza automaticamente dispositivi diversi. Esporta periodicamente un backup JSON e conservalo in un luogo sicuro.

## Nota contabile
Il valore "disponibilità" è calcolato come entrate registrate meno uscite registrate nel mese selezionato. Gli accantonamenti agli obiettivi sono tracciati separatamente e non vengono sottratti una seconda volta dalle spese. Lo stipendio nelle impostazioni è un riferimento: per aggiornare i totali del mese, registra anche l'entrata stipendio nel registro movimenti.


## Aggiornamento funzionalità

- Categorie di entrata e uscita personalizzabili; rinomina aggiorna i movimenti e i budget collegati.
- Eliminazione categoria con riassegnazione dei movimenti a una categoria esistente.
- Suggerimento mensile automatico per ogni obiettivo, in base alla scadenza oppure alla percentuale di risparmio.
- Piano di risparmio in dashboard con target, accantonato effettivo e avanzamento mensile.
- Blocco del pull-to-refresh verticale e barra di navigazione inferiore fissa su mobile.
- Migrazione automatica dei dati precedenti e mantenimento del backup JSON.
