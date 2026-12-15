# Punti sempre ricalcolati, permessi e scadenze nel database

La FIPAV può correggere un risultato già ufficiale e l'app gira su telefoni che chiunque può manomettere.
Per questo i punti non si incrementano mai: si ricalcolano da zero da Pronostici, Regolamento e
risultato, con un modulo TypeScript puro eseguito solo sul server. I permessi e le Chiusure li fa
rispettare PostgreSQL con la Row Level Security: il database rifiuta un pronostico in ritardo e la
lettura anticipata di quelli altrui.

## Considered Options

- **Sommare i punti all'arrivo di ogni risultato.** Più semplice, ma una correzione lascia la classifica
  sbagliata.
- **Controlli nell'app o in un'API davanti al database.** Nell'app si aggirano. Un'API dedicata aggiunge
  un componente che, con l'accesso diretto di Supabase, non serve.

## Consequences

- I punti salvati sono una copia derivata: si possono cancellare e ricreare in ogni momento.
- Cambiare il Regolamento riscrive anche i punti passati.
- Le regole di accesso vanno testate contro un database vero, non solo con test sul codice.
