# Architettura: MasterBet

## Contesto

Web app gratuita di pronostici sulla pallavolo: gli utenti si sfidano in leghe private sui gironi FIPAV e
guadagnano punti quando il risultato diventa ufficiale. Problema, visione e fuori scope in
[IDEA.md](../ideation/IDEA.md); i termini con l'iniziale maiuscola sono definiti in
[GLOSSARY.md](../../GLOSSARY.md).

Vincoli che guidano il disegno:

- costo zero al lancio, con servizi potenziabili senza riscrivere l'app;
- finché la FIPAV non autorizza il riuso dei dati, l'app è accessibile solo su invito, risultati compresi;
- aggiungere un Girone non deve richiedere di rifare l'app.

## Componenti

| Componente | Responsabilità | Possiede |
|---|---|---|
| **App web** | PWA: mostra i dati, raccoglie i Pronostici, si installa sulla schermata Home. Non decide nulla di importante | Nessun dato. Solo sessione e iscrizione alle notifiche del dispositivo |
| **Database** | Conserva tutto e fa rispettare permessi e Chiusure ([ADR 0002](../adr/0002-punti-ricalcolati-e-regole-nel-database.md)). Fa partire i lavori periodici | Gironi, squadre, partite, Correzioni, profili, leghe, Pronostici, punti, avvisi, invitati, interruttore di apertura |
| **Accesso** | Login con Google. Fa entrare solo gli invitati finché l'interruttore è chiuso | Identità degli utenti |
| **Sincronizzazione** | Scarica i file FIPAV cambiati, aggiorna partite e Chiusure, fa ricalcolare i punti toccati, prepara gli avvisi sui risultati | Gli adattatori delle fonti |
| **Motore dei punti** | Funzione pura: da Pronostici, Regolamento e risultato ai punti | L'elenco fisso delle voci di Regolamento |
| **Avvisi** | Prepara i promemoria di Chiusura e spedisce le notifiche in attesa, ognuna una volta sola | Le chiavi per le notifiche push |
| **Backup** | Copia settimanale cifrata del Database, fuori dal repository. Destinazione: `da decidere` (Plan) | Le copie |

Previsti ma non progettati: **Amministrazione** (pagina con accesso per amministratori e moderatori),
**Commenti**, **Pagine squadra**. Si agganceranno a utente, squadra e partita, che per questo sono entità
a sé. Al lancio l'amministratore è uno solo e lavora dal pannello di Supabase.

### Fonti dei risultati

Ogni Girone dichiara la propria fonte; ogni fonte ha un adattatore che produce lo stesso formato interno.
Al lancio esiste solo quello nazionale.

| | Nazionale | Regionale siciliana (futura) |
|---|---|---|
| Campionati | A1, A2, A3, B, B1, B2 | Serie C e D |
| Indirizzo | `https://media.myvolley.net/public/json/{stagione}/{serie}/{sesso}/{girone}/calendario.json` | `https://sicilia.portalefipav.net/risultati-classifiche.aspx` |
| Formato | JSON, un file per Girone (circa 700 KB) | Pagine HTML, un Girone per `CId` |

Regole dell'adattatore nazionale, controllate sui file del 15/12/2026:

- **Passano solo i campi elencati esplicitamente.** Il file contiene nomi, email e telefoni dei dirigenti e
  nomi degli arbitri: non vanno salvati, scritti nei log né usati come dati di test.
- Gironi di lancio: `2026/B/M/H` e `2026/B2/F/L` (la stagione `2026` è la 2026/27).
- `id` della partita è unico nel Girone: la chiave è Girone più `id`.
- `ts_gara` è l'orario d'inizio in secondi Unix e coincide con data e ora italiane.
- Il risultato vale solo con `ris_ufficiale` uguale a `"1"`; i set sono in `team1-setwin` e
  `team2-setwin`.
- Le righe con una squadra di `id` `9999` ("RIPOSA") sono turni di riposo, non partite.
- Non c'è un campo per i rinvii: si vede solo il cambio di data e ora.
- Il server restituisce `ETag`, da usare per non riscaricare un file invariato. La cache della fonte dura
  fino a 4 ore, quindi una sincronizzazione più frequente di un'ora non serve.

Una **Correzione** sta separata dal dato FIPAV e vince su di esso finché l'amministratore non la toglie:
la Sincronizzazione non può sovrascriverla.

## Comunicazione

```mermaid
flowchart LR
  FIPAV[File FIPAV] --> S[Sincronizzazione]
  DB[(Database)] -- "ogni ora" --> S
  DB -- "ogni 15 minuti" --> N[Avvisi]
  S --> P[Motore dei punti]
  S --> DB
  N --> DB
  N --> Push[Servizi push]
  Push --> App[App web]
  App <--> DB
  App --> G[Accesso con Google]
  DB --> B[Backup]
```

- **App web → Accesso:** login con Google tramite Supabase Auth.
- **App web ↔ Database:** letture e scritture dirette con l'identità dell'utente, filtrate dalla Row Level
  Security. I Pronostici di giornata si scrivono in un'unica operazione: o tutti o nessuno.
- **Database → Sincronizzazione e Avvisi:** `pg_cron` chiama via HTTP le funzioni server, che accettano solo
  richieste con un segreto condiviso.
- **Sincronizzazione → fonte FIPAV:** richiesta HTTP condizionata, solo lato server (la fonte non permette
  letture da un browser su un altro dominio).
- **Sincronizzazione → Motore dei punti:** chiamata di funzione nello stesso processo.
- **Sincronizzazione → Avvisi:** solo attraverso la tabella degli avvisi nel Database. Se un lavoro si
  ferma, l'altro riprende da dove era.
- **Correzione → punti:** la Sincronizzazione successiva la rileva e ricalcola, anche se il file FIPAV non è
  cambiato.
- **Avvisi → App web:** Web Push, attraverso i servizi push dei browser.

## Stack

- **TypeScript ovunque:** un solo linguaggio e tipi condivisi tra dati FIPAV, punteggio e schermate.
- **PWA, nessuno store:** niente account sviluppatore né revisione, e la stessa app si potrà impacchettare
  in seguito. Su iPhone le notifiche richiedono iOS 16.4 e l'app aggiunta alla schermata Home.
- **React con Vite:** l'app non deve farsi trovare dai motori di ricerca, quindi le pagine generate dal
  server di Next.js non servono.
- **Supabase e Vercel:** [ADR 0003](../adr/0003-supabase-per-i-dati-vercel-per-il-codice.md). Tutto in una
  regione UE; su Vercel va impostata, perché quella predefinita è negli Stati Uniti.
- **Solo login con Google:** nessuna password da proteggere e nessun servizio di invio email. Si chiedono
  solo i dati di base del profilo.
- **Librerie:** React Router (pagine), TanStack Query (dati dal server), Zod (validazione dei file FIPAV in
  ingresso), Tailwind CSS (stile), Vitest e Playwright (test).
- **Ambienti:** due progetti Supabase gratuiti, prova e produzione. Si sviluppa su quello di prova, senza
  database locale. Ogni modifica al database è una migrazione nel repository.
- **Indirizzo:** `masterbet-app.vercel.app`, libero al 15/12/2026 (`masterbet.vercel.app` è occupato). App
  installata e notifiche sono legate all'indirizzo: cambiarlo obbliga tutti a reinstallare. Da rivedere
  prima dell'apertura al pubblico.
- **Nessun tracciamento:** solo cookie tecnici, per i quali il Garante non chiede consenso né banner ma solo
  l'informativa.

Scelte di modello dei dati: [ADR 0001](../adr/0001-pronostico-per-lega.md).

## Ipotesi

Da `IDEA.md`:

- I gruppi che oggi fanno pronostici a mano passerebbero all'app: da verificare
- Vedere i punti il giorno dopo la partita, o più tardi, non toglie il gusto del gioco: da verificare
- La FIPAV autorizza il riuso dei dati: da verificare
- I campionati nazionali dalla A1 alla B2 usano lo stesso formato dei gironi di lancio: verificata (indice
  della stagione 2026 e 11 calendari di A1, A2, A3, B, B1 e B2 letti il 15/12/2026)
- La Serie C e la Serie D siciliane sono pubblicate in un formato utilizzabile: da verificare (il portale
  elenca i gironi 2026/27, ma solo in HTML; non controllato se distingue i risultati ufficiali)
- La Serie C e la Serie D calabresi sono pubblicate in un formato utilizzabile: da verificare (sito non
  trovato; `calabria.portalefipav.net` non risponde)
- Spike Volley non aggiunge pronostici tra amici prima del lancio: da verificare
- Il nome "MasterBet", confermato, non crea problemi con la FIPAV: da verificare

Dall'intervista:

- Le notifiche arrivano in modo affidabile su un iPhone con l'app aggiunta alla schermata Home: da
  verificare
- La fonte FIPAV risponde anche alle richieste che partono dai server di Vercel: da verificare
- L'`id` di una partita resta lo stesso quando la FIPAV la sposta: da verificare
- I lavori periodici bastano a evitare la sospensione di Supabase durante la pausa estiva: da verificare
  (se accade, si riattiva a mano entro un anno)
- Google accetta di verificare nome e logo per un indirizzo `vercel.app`: da verificare
- Esiste una fonte ufficiale 2026/27, come i comunicati, da cui ricavare una Correzione: da verificare

## Domande per la roadmap

Regole del gioco:

- Quali voci ha il Regolamento e con quali valori predefiniti? Motore dei punti (propensione: risultato
  esatto, squadra vincente, bonus giornata perfetta; 3 punti per l'esatto e 1 per la sola vincente)
- Quando si blocca il Regolamento di una lega? Database (propensione: alla Chiusura della prima giornata
  giocata dalla lega)
- Quante ore prima della prima partita cade la Chiusura? Sincronizzazione (propensione: un numero fisso,
  uguale per tutte le leghe)
- Cosa succede a pronostici, punti e bonus se una partita è rinviata dopo la Chiusura, o anticipata prima?
  Sincronizzazione, Motore dei punti
- Cosa vede l'utente se un risultato ufficiale tarda giorni, o viene corretto dopo l'assegnazione dei punti?
  App web, Avvisi
- Si può inviare una giornata incompleta, e modificarla fino alla Chiusura? App web, Database
- Quando si vedono i pronostici degli altri? Database (propensione: solo dopo la Chiusura)
- Come si risolvono i pari merito in classifica? Motore dei punti
- Chi entra in una lega a stagione iniziata parte da zero? Database

Leghe e utenti:

- Come si invita qualcuno, e chi può uscire, essere rimosso o chiudere una lega? Database, App web
- L'ingresso nella Lega generale è automatico o volontario? Database
- Si possono copiare i pronostici da un'altra lega dello stesso girone? App web
- Cosa chiede la registrazione? Accesso (propensione: nickname, scelta tra alcuni avatar predefiniti,
  informativa e autorizzazioni; mai nome, foto o email di Google visibili agli altri)
- Qual è l'età minima, e cosa succede sotto quell'età? Accesso
- Quali nickname sono ammessi, e si possono cambiare? Accesso
- Cosa resta di pronostici e classifiche quando un utente cancella il profilo? Database
- Cosa vede chi non è nella lista invitati? Accesso (propensione: un messaggio "app in prova", nessun
  risultato)

Avvisi:

- Quanto prima della Chiusura arriva il promemoria, e a chi? Avvisi (propensione: solo a chi non ha ancora
  inviato)
- L'avviso "hai indovinato" arriva per partita o per giornata, e cosa succede a chi gioca la stessa partita
  in più leghe? Avvisi
- Gli avvisi si possono disattivare uno per uno? Avvisi (propensione: sì)
- Come si guida chi ha un iPhone ad aggiungere l'app alla schermata Home? App web

Funzioni successive:

- Cosa possono fare i moderatori e cosa solo gli amministratori? Amministrazione
- Come funzionano segnalazione e rimozione dei commenti e blocco degli utenti, anche quando si parla di
  atleti minorenni? Commenti
- Come dimostra un referente di rappresentare la società? Pagine squadra
