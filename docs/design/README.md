# Grafica di MasterBet

MasterBet è un'app gratuita per il telefono: gruppi di amici pronosticano i risultati in set (3-0, 3-1,
3-2...) delle partite di pallavolo e si sfidano in classifica. Si gioca solo per gloria.

Questa pagina dice cosa disegnare, come consegnarlo e cosa è già stato consegnato.

Si disegna solo per il telefono, a circa 390 px di larghezza. La versione per computer la adatta chi
sviluppa, con lo stesso stile.

## Da dove arrivano i dati

Per vedere le informazioni che l'app dovrà mostrare (squadre, giornate, orari, risultati in set,
classifiche) si può guardare il sito della FIPAV, nei due gironi del lancio:

- [Serie B maschile, girone H](https://www.federvolley.it/campionati/serie-a-b#home/2026/B/M/H)
- [Serie B2 femminile, girone L](https://www.federvolley.it/campionati/serie-a-b#home/2026/B2/F/L)

Serve come riferimento per i contenuti, non per lo stile: grafica e loghi non vanno ripresi.

## Regole per tutto

- **Leggibile prima che bello:** è ciò che deve distinguere l'app dalle concorrenti.
- **Niente che ricordi le scommesse:** fiches, quote, banconote, schedine. Nel gioco non ci sono soldi né
  premi.
- **Niente loghi della FIPAV, dei campionati o delle squadre:** serve il permesso dei proprietari.
- **Contrasto:** almeno 4,5:1 tra testo e sfondo, 3:1 per i testi grandi.
- **Elementi da toccare:** almeno 44x44 px.
- **Mai solo il colore per dare un'informazione:** giusto e sbagliato hanno anche un'icona o un testo.


### 1. Brand

- [ ] Logo completo, simbolo più nome
- [ ] Solo simbolo
- [ ] Icona dell'app: quadrata, 1024x1024 px, senza angoli arrotondati, con il disegno lontano dai bordi
  perché ogni telefono la ritaglia a modo suo
- [ ] Icona piccola per la scheda del browser, leggibile a 32 px
- [ ] Icona delle notifiche Android: solo bianco su trasparente

### 2. Stile di base

Solo tema chiaro: quello scuro per adesso puoi anche non farlo per il lancio.

- [ ] Colori principali, sfondi, testi e bordi
- [ ] Colori di significato: giusto, sbagliato, in attesa, avviso, errore
- [ ] Font, con dimensioni e pesi per tutti i testi in app, mi raccomando font con licenze utilizzabili.

### 3. Elementi del sito

- [ ] Pulsante principale, secondario, di eliminazione
- [ ] Campo di testo: vuoto, compilato, con errore
- [ ] Interruttore, casella di spunta, menu di scelta
- [ ] Barra di navigazione
- [ ] Selettore di girone e di giornata
- [ ] Scheda partita: da giocare, in attesa del risultato ufficiale, conclusa
- [ ] Selettore del pronostico: i sei risultati possibili, da 3-0 a 0-3
- [ ] Esito del pronostico: risultato esatto, solo squadra vincente, sbagliato
- [ ] Tempo rimasto alla chiusura dei pronostici
- [ ] Riga di classifica: normale, la mia, prime tre posizioni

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

Elenco provvisorio: contenuti e priorità si decidono in seguito.
- [ ] Home
- [ ] Accesso
- [ ] Creazione del profilo: nickname e avatar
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
