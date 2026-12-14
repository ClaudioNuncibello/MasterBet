# IDEA: MasterBet

App gratuita di pronostici sulla pallavolo, sul modello del fantacalcio: chi ha un profilo crea leghe
private, gioca con gli amici e compare in una classifica generale. Si gioca solo per gloria, con i
risultati ufficiali FIPAV.

Fonte di partenza: il documento "Social del volley: Serie B e B2 in Sicilia e Calabria"
(https://claude.ai/artifact/SrAngLyWzWo6ZbQN6cydoe). Ricerca su alternative, dati FIPAV e confini
legali: [RESEARCH-ALTERNATIVES.md](RESEARCH-ALTERNATIVES.md).

## Problema

Chi ama sfidare gli amici sui pronostici non ha un modo comodo per farlo sulla pallavolo di Serie B
maschile e B2 femminile in Sicilia e Calabria. Nessuna app copre questi campionati. Oggi il gruppo
WhatsApp fa tutto a mano: qualcuno raccoglie i pronostici, aspetta il risultato FIPAV e tiene la
classifica su un foglio. È scomodo, porta a errori e non va oltre la cerchia di amici.

L'idea nasce proprio da uno di questi gruppi.

## Visione

**Per chi:** gli appassionati di pronostici. Tifosi, familiari e società vengono dopo.

**Cosa fa, a regime:**

- **Risultati per tutti, senza account:** calendari, risultati e classifiche dei campionati coperti.
- **Gioco dei pronostici (FantaVolley):** prima di ogni partita l'utente indovina il risultato in set
  (3-0, 3-1, 3-2...) e guadagna punti quando la FIPAV lo rende ufficiale. Ogni utente può creare una
  lega privata, il suo "circolo", e invitare altre persone. Ci sono due classifiche: quella del circolo
  e quella generale, tra tutti gli utenti.
- **Commenti sotto ogni partita**, anche mentre si gioca. Restano separati dal risultato ufficiale.
- **Pagine squadra** con i profili social e il link alla diretta, gestite da referenti che gli
  amministratori hanno verificato.

**Ruoli:**

| Ruolo | Risultati | Pronostici e commenti | Pagina squadra |
|---|---|---|---|
| Visitatore | Consulta | No | Consulta |
| Utente registrato | Consulta | Partecipa | Consulta |
| Referente verificato di squadra | Consulta | Partecipa | Modifica la propria |
| Amministratore del sito | Consulta | Modera | Verifica i referenti |

**Ordine di arrivo:** al lancio il gioco dei pronostici e i risultati pubblici, che si ottengono
quasi gratis dagli stessi dati che servono al gioco. Commenti e pagine squadra arrivano dopo, quando
ci sono utenti. Il documento di partenza faceva il contrario e metteva il gioco per ultimo.

**Campionati coperti:** al lancio solo i due gironi della stagione 2026/27 con squadre siciliane e
calabresi:

- Serie B maschile, girone H (13 squadre, 156 partite);
- Serie B2 femminile, girone L (14 squadre, 182 partite).

L'app però va costruita fin dall'inizio per aggiungere, uno alla volta, altri campionati FIPAV come
moduli: per esempio la Serie C e la Serie D regionali, oppure la SuperLega. Aggiungere un
campionato non deve richiedere di rifare l'app.

**Vincoli fissi:**

- **Solo dati ufficiali FIPAV.** Nessuna partita né risultato inserito dagli utenti. I punti si
  assegnano solo sul risultato ufficiale.
- **Niente in palio dentro l'app.** Niente quote d'iscrizione, niente premi (nemmeno offerti da
  sponsor), niente pubblicità di scommesse. Se gli amici di una lega si giocano qualcosa, lo
  organizzano loro, fuori dall'app, come succede nel fantacalcio.
- **È un'app, e il telefono è al centro.** Niente bot né giochi dentro le chat.
- **Gratuita e senza ricavi al lancio.** Eventuali ricavi si valutano più avanti, mai legati alle
  scommesse.

## Cosa la rende diversa

- **Le leghe di pronostici tra amici sui gironi locali.** Nessuna app le offre per questi campionati.
  I risultati invece li danno già altri (Spike Volley, l'app FWM, il sito FIPAV), quindi non sono il
  motivo per scaricare l'app.
- **Un design molto leggibile e semplice da usare.** Spike Volley, il concorrente più vicino, secondo
  l'utente non è per niente user friendly.

## Strumenti e scoperte

Dettagli e fonti in [RESEARCH-ALTERNATIVES.md](RESEARCH-ALTERNATIVES.md). In breve:

- **I dati FIPAV sono in file JSON pubblici**, uno per girone: calendario, classifica, risultato in set
  con i parziali e un indicatore di risultato ufficiale. L'indirizzo del calendario del girone H 2026/27
  è stato controllato a mano e risponde. Non ci sono una API documentata, una licenza o dei termini
  d'uso. Il formato può cambiare senza preavviso. Un browser su un altro dominio non può leggere quei
  file direttamente: serve un passaggio lato server.
- **I file contengono dati personali dei dirigenti** (email, telefoni). Non vanno salvati né pubblicati.
- **Il risultato ufficiale arriva di solito entro un giorno** (mediana di circa 16-17 ore dall'inizio
  della partita), in un caso dopo circa 12 giorni. Non c'è un punteggio in diretta.
- **Riusare l'intera banca dati FIPAV è tutelato dalla legge** (diritto sui generis, L. 633/1941
  art. 102-bis), anche se i file sono pubblici.
- **Concorrenza:** Kicktipp permette campionati inseriti a mano, ma non ha la pallavolo né un punteggio
  a set. Superbru non copre la pallavolo. I fantasy italiani coprono solo la Serie A e mettono in palio
  premi. Spike Volley ha risultati, live, un fanta e il pubblico delle serie minori, ma non risulta che
  offra pronostici tra amici: è il rischio principale.
- **Confine legale:** gratis e senza premi, il gioco non è regolato. Ognuno di questi elementi lo
  farebbe uscire da quel campo: una quota d'iscrizione con premio (gioco riservato allo Stato, reato
  senza concessione), un premio di uno sponsor (concorso a premio, DPR 430/2001), la pubblicità di
  scommesse (vietata).

## Ipotesi da verificare

- I gruppi che oggi fanno pronostici a mano su questi gironi passerebbero all'app. Si verifica prima
  con il gruppo da cui nasce l'idea.
- Vedere i punti il giorno dopo la partita, e a volte giorni dopo, non toglie il gusto del gioco.
- La FIPAV concede l'autorizzazione al riuso dei dati. Fino ad allora si lavora e si prova solo in
  privato.
- Gli altri campionati FIPAV, regionali compresi, sono pubblicati in un formato utilizzabile. Per ora
  è verificato solo per la Serie B nazionale. La Serie C e la Serie D dipendono dai comitati regionali,
  e i siti dei comitati FIPAV di Sicilia e Calabria non sono stati individuati.
- Spike Volley non aggiunge pronostici tra amici prima del lancio.
- Il nome "MasterBet" non crea problemi con gli store o con la FIPAV, anche se "bet" significa
  scommessa. Il nome resta questo e potrà cambiare.

## Fuori scope

Direzioni scartate:

- **Usare uno strumento esistente** (Kicktipp o simili): non ha la pallavolo né il punteggio a set,
  tutte le partite e i risultati vanno inseriti a mano e non nasce un'app propria.
- **Il gioco dentro una chat** (bot Telegram o WhatsApp): l'obiettivo è un'app.
- **Partite e risultati inseriti dagli utenti**, per qualunque campionato minore: i dati devono essere
  quelli ufficiali FIPAV.
- **Solo il gioco dei pronostici**, senza il resto: è confluito nella direzione scelta come punto di
  partenza, ma la visione resta il social completo.

Esclusi anche:

- un fantasy con le rose di atleti, come il fantacalcio vero: servirebbero statistiche per atleta,
  che per la Serie B non risultano pubblicate;
- soldi, premi e scommesse di qualunque tipo;
- un punteggio in diretta fornito dall'app;
- l'app Beach Volley Catania: è un progetto chiuso e non c'entra.

## Domande aperte

**Regole del gioco: vanno decise tutte prima di progettare qualsiasi dato**, quindi nel Refine della
prima milestone, anche se il gioco arriva dopo.

- **Punteggio.** Proposta del documento di partenza: 3 punti per il risultato esatto in set, 1 punto
  per la sola squadra vincente.
- **Chiusura dei pronostici.** Proposta: all'orario di inizio della partita.
- **Classifiche.** Una per ogni campionato o una unica che li somma. E cosa succede quando si
  aggiungono campionati nuovi.
- **Partita in sospeso** (rinviata, o con il risultato ufficiale in ritardo di giorni): cosa succede ai
  pronostici e ai punti.

Altre domande:

- **Moderazione dei commenti:** segnalazione, rimozione dei commenti, blocco degli utenti. Serve anche
  perché si può parlare di atleti minorenni. Da decidere nella milestone dei commenti.
- **Verifica dei referenti di squadra:** come un referente dimostra di rappresentare la società. Da
  decidere nella milestone delle pagine squadra.
- **Web app o app negli store.** Il centro è il telefono e l'utente preferisce una web app. La scelta
  finale spetta alla fase di architettura.
- **Se la FIPAV cambia il formato dei file o li toglie:** serve un ripiego? Per esempio un
  amministratore che inserisce a mano i risultati ufficiali. Non sarebbe in contrasto con il vincolo
  "solo dati ufficiali", perché i risultati resterebbero quelli FIPAV.
- **Dove la FIPAV pubblica i comunicati ufficiali 2026/27**: i vecchi link non funzionano più.
