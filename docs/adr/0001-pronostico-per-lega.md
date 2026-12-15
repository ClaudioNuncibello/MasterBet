# Il pronostico vale per una sola lega

Ogni lega ha un proprio Regolamento, quindi i punti di leghe diverse non sono sommabili. Abbiamo deciso
che un Pronostico appartiene a un utente, a una partita e a una sola Lega, e che ogni Lega copre un solo
Girone. La Classifica generale non somma le leghe: è la classifica della Lega generale, una per Girone,
con Regolamento fisso e aperta a tutti.

## Considered Options

- **Un pronostico unico, valido in tutte le leghe.** Meno lavoro per chi gioca in più leghe e una
  classifica generale immediata, ma obbliga tutte le leghe allo stesso punteggio. Scartata perché la
  personalizzazione del punteggio è voluta.
- **Lega su più gironi.** Scartata: giornate e Chiusure di gironi diversi non sono allineate (la Serie A1
  gioca spesso a metà settimana).

## Consequences

- Chi gioca in più leghe dello stesso girone pronostica più volte la stessa partita.
- Per il codice la Lega generale è una lega come le altre, non un caso a parte.
