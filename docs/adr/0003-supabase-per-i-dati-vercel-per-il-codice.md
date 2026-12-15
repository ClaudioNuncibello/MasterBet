# Supabase per i dati, Vercel per il codice

L'app deve costare zero al lancio. Supabase tiene database PostgreSQL, accesso con Google e sveglia dei
lavori periodici (`pg_cron`). Vercel ospita l'app e le funzioni server in Node.js. La sveglia sta in
Supabase e chiama Vercel via HTTP perché il cron gratuito di Vercel gira una sola volta al giorno.

## Considered Options

- **Tutto su Supabase, con le Edge Functions.** Un fornitore in meno, ma le funzioni girano su Deno: due
  ambienti diversi per codice e test condivisi con l'app.
- **Cloudflare Workers e D1.** Il piano gratuito concede 10 ms di CPU per esecuzione, troppo pochi per
  elaborare con margine file da circa 700 KB.
- **Firebase.** Il database non relazionale è scomodo per classifiche e ricalcoli.

## Consequences

- Il piano gratuito di Vercel vale solo per uso personale e non commerciale: se l'app genera ricavi serve
  il piano a pagamento.
- Il piano gratuito di Supabase non fa backup e sospende i progetti poco usati per 7 giorni.
- La chiave di servizio di Supabase, che scavalca la Row Level Security, vive nelle variabili d'ambiente
  di Vercel e non deve mai arrivare al codice dell'app.
