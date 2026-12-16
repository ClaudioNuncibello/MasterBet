# Grafica di MasterBet

MasterBet è un'app gratuita per il telefono: gruppi di amici pronosticano i risultati in set (3-0, 3-1,
3-2...) delle partite di pallavolo e si sfidano in classifica. Si gioca solo per gloria.

Questa pagina dice cosa disegnare, come consegnarlo e cosa è già stato consegnato.

Si disegna solo per il telefono, a circa 390 px di larghezza. La versione per computer la adatta chi
sviluppa, con lo stesso stile.

## Regole per tutto

- **Leggibile prima che bello:** è ciò che deve distinguere l'app dalle concorrenti.
- **Niente che ricordi le scommesse:** fiches, quote, banconote, schedine. Nel gioco non ci sono soldi né
  premi.
- **Niente loghi della FIPAV, dei campionati o delle squadre:** serve il permesso dei proprietari.
- **Contrasto:** almeno 4,5:1 tra testo e sfondo, 3:1 per i testi grandi.
- **Elementi da toccare:** almeno 44x44 px.
- **Mai solo il colore per dare un'informazione:** giusto e sbagliato hanno anche un'icona o un testo.

## Come consegnare i file

- **Logo, icone e parti singole:** un SVG per elemento, con i testi del logo convertiti in tracciati.
- **Schermate:** per ognuna un SVG con i testi lasciati come testo, più un PNG per vedere il risultato
  atteso.
- **Colori:** in RGB, con il codice esadecimale (per esempio `#1A2B3C`), non in CMYK.
- **Font:** nome, pesi usati e licenza valida per il web.
- **Sorgenti** (`.ai`, `.psd` e simili): li conserva il grafico, qui vanno solo i file esportati.

## Cosa disegnare

Le sezioni da 1 a 5 si possono iniziare subito, partendo da brand e stile di base. Le schermate
(sezione 6) aspettano il via, una alla volta.

### 1. Brand

- [ ] Logo completo, simbolo più nome
- [ ] Solo simbolo
- [ ] Versione a un colore, chiara e scura
- [ ] Icona dell'app: quadrata, 1024x1024 px, senza angoli arrotondati, con il disegno lontano dai bordi
  perché ogni telefono la ritaglia a modo suo
- [ ] Icona piccola per la scheda del browser, leggibile a 32 px
- [ ] Icona delle notifiche Android: solo bianco su trasparente

### 2. Stile di base

Solo tema chiaro: quello scuro non serve al lancio.

- [ ] Colori principali, sfondi, testi e bordi
- [ ] Colori di significato: giusto, sbagliato, in attesa, avviso, errore
- [ ] Font, con dimensioni e pesi per titoli, testo, note e numeri (risultati e punti)
- [ ] Spaziature, angoli arrotondati, ombre

### 3. Elementi del sito

Ogni elemento da toccare va disegnato normale, premuto e disattivato.

- [ ] Pulsante principale, secondario, di eliminazione; versione in caricamento
- [ ] Campo di testo: vuoto, compilato, con errore
- [ ] Interruttore, casella di spunta, menu di scelta
- [ ] Barra in alto e barra di navigazione in basso, con la voce attiva
- [ ] Selettore di girone e di giornata
- [ ] Scheda partita: da giocare, in attesa del risultato ufficiale, conclusa
- [ ] Selettore del pronostico: i sei risultati possibili, da 3-0 a 0-3
- [ ] Esito del pronostico: risultato esatto, solo squadra vincente, sbagliato
- [ ] Tempo rimasto alla chiusura dei pronostici
- [ ] Riga di classifica: normale, la mia, prime tre posizioni
- [ ] Scheda di una lega
- [ ] Etichette di stato, messaggio di conferma, messaggio di errore, finestra di dialogo
- [ ] Segnaposto di caricamento

Il pulsante "Accedi con Google" non si disegna: si usa quello ufficiale.

### 4. Icone

Una sola famiglia, con lo stesso spessore.

- [ ] Navigazione: home, calendario, classifica, leghe, profilo
- [ ] Azioni: indietro, chiudi, aggiungi, modifica, elimina, condividi, impostazioni, esci
- [ ] Stati: giusto, sbagliato, in attesa, bloccato, avviso, notifiche attive e spente

### 5. Immagini

- [ ] Avatar predefiniti tra cui l'utente sceglie (numero da decidere)
- [ ] Segno neutro per le squadre, al posto del logo: per esempio una maglia o le iniziali
- [ ] Illustrazioni per le schermate vuote e per gli errori
- [ ] Anteprima mostrata quando si condivide un link su WhatsApp, 1200x630 px

### 6. Schermate

Elenco provvisorio: contenuti e priorità si decidono con la roadmap.

- [ ] Accesso
- [ ] Creazione del profilo: nickname e avatar
- [ ] App in prova, per chi non è ancora invitato
- [ ] Home
- [ ] Calendario e risultati del girone
- [ ] Classifica del girone
- [ ] Dettaglio della partita
- [ ] Le mie leghe
- [ ] Creazione di una lega e del suo regolamento
- [ ] Invito in una lega: invio e ingresso
- [ ] Pronostici di giornata
- [ ] Pronostici degli altri, dopo la chiusura
- [ ] Classifica di lega e classifica generale
- [ ] Profilo
- [ ] Impostazioni delle notifiche
- [ ] Guida per aggiungere l'app alla schermata Home
- [ ] Informativa privacy
- [ ] Pagina non trovata e assenza di connessione

Per ogni schermata servono gli stati che la riguardano: normale, vuota, in caricamento, errore. Provare
sempre nomi di squadra e nickname molto lunghi.

Più avanti: commenti, pagine squadra, amministrazione.

## Materiale consegnato

Ogni file aggiunto in questa cartella va elencato qui.

### Stile di base

Valori esatti di colori, font e spaziature.

| Elemento | Valore | Dove si usa |
|---|---|---|

### Parti singole

Logo, icona dell'app, pulsanti, campi, schede, barra di navigazione. Logo e icone in SVG.

| File | Cos'è | Dove si usa |
|---|---|---|

### Schermate pronte

Una riga per ogni stato della schermata: normale, vuota, in caricamento, errore. Si costruiscono solo le
schermate con la data di approvazione.

| File | Schermata | Stato mostrato | Approvata il |
|---|---|---|---|
