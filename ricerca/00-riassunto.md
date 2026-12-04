# Riassunto del progetto

*Aggiornato al 4 dicembre 2026. Il lavoro di ricerca è del 4 ottobre 2026.*

## In sintesi

- **Obiettivo:** trovare un piccolo software che una sola persona possa costruire e far rendere, in un filone parallelo e indipendente dal progetto precedente.
- **Fatto:** 122 segnali raccolti, scremati fino a 3 opportunità consigliate. Nessun software costruito.
- **Le 3 opportunità:**
  1. Tracker per MSP sui firewall dei clienti (65/100)
  2. Controllo delle fatture dei magazzini esterni per piccoli e-commerce (64/100)
  3. Kit CRA per piccoli produttori di firmware (58/100)
- **Limite principale:** nessuna delle tre ha ancora una prova che qualcuno sia disposto a pagare.
- **Da fare:**
  - decidere se la n. 2 è abbastanza diversa da un'idea esclusa;
  - fare la verifica tecnica e gli esperimenti con utenti reali.

## Cosa volevamo fare

L'obiettivo era trovare **un piccolo prodotto software che una sola persona possa costruire, mantenere e monetizzare**. Il traguardo iniziale era di circa 500 € al mese, con la possibilità di crescere fino a 5–20.000 € al mese senza un'organizzazione grande.

Era un **nuovo filone di ricerca, parallelo e indipendente** da un progetto precedente. I vincoli erano:

- non usare le conclusioni del vecchio progetto;
- escludere le tre idee già scelte lì, con le loro varianti cosmetiche:
  - confronto di listini fornitori;
  - verifica di pacchetti di documenti tecnici;
  - correzione dei file di caricamento dei cataloghi Amazon;
- **solo ricerca, nessun software**: fermarsi alla rosa finale e ai pacchetti da passare alla verifica tecnica;
- tenere sempre distinti i fatti osservati, le ipotesi e le cose ancora da verificare.

Il metodo seguito era quello delle istruzioni originali:

1. raccogliere 75–100 segnali reali di problemi;
2. raggrupparli in 20–30 problemi di fondo;
3. eliminare quelli già ben risolti da altri prodotti;
4. valutare i restanti su fattibilità, modello di guadagno, distribuzione, rischio di essere sostituiti da ChatGPT e argomenti contrari;
5. assegnare un punteggio su 100;
6. arrivare a una top 5 e alle 3 opportunità da passare alla verifica tecnica.

## Cosa è stato fatto

| Fase | Risultato |
|---|---|
| Raccolta dei segnali | **122 segnali** con data e fonte. Fonti: Reddit (consultato tramite un archivio pubblico, perché l'accesso diretto era bloccato), Hacker News, il forum di Shopify, le bacheche di richieste funzioni di Xero, Webflow e Calendly, e siti di settore |
| Raggruppamento | **28 problemi di fondo** |
| Filtro sulla concorrenza | **10 candidati**, di cui solo **3 con uno spazio di mercato credibile** |
| Valutazione completa | Fattibilità, costi, prezzi, clienti necessari per ogni livello di ricavo, come trovare i primi 100 e 1.000 clienti, resistenza a ChatGPT, rischi |
| Approfondimento | Verifica diretta di fonti dati, API e bandi pubblici per le 3 finaliste |

### La scoperta principale

Nel 2026 quasi ogni problema visibile online ha già da 2 a 10 piccoli prodotti che lo risolvono, spesso costruiti in poche settimane con l'AI. Inoltre molte domande del tipo "esiste un tool per…?" sono scritte da sviluppatori che sondano il mercato, non da clienti.

Per questo ho dato più peso a tre cose:

- problemi segnalati da utenti indipendenti, con discussioni partecipate;
- concorrenti costosi o che vendono solo tramite commerciali;
- problemi con una barriera tecnica o di settore che rende difficile copiare il prodotto.

## Risultato: le 3 opportunità consigliate

| # | Opportunità | Punteggio |
|---|---|---|
| 1 | **Tracker per MSP** (aziende di assistenza IT): segnala quali firewall e VPN dei clienti sono esposti a vulnerabilità note, sono a fine supporto o hanno la licenza scaduta, e conserva una prova datata utile per l'assicurazione | 65/100 |
| 2 | **Controllo delle fatture dei magazzini esterni (3PL)** per piccoli brand e-commerce: confronta ogni fattura con il contratto e con gli ordini reali | 64/100 |
| 3 | **Kit per il Cyber Resilience Act** per piccoli produttori di firmware: elenco dei componenti, gestione delle vulnerabilità, segnalazione entro 24 ore, documentazione | 58/100 |

Per ciascuna ci sono:

- una scheda completa: problema, prove con data, concorrenti, prodotto minimo, prezzi, scenari di ricavo, distribuzione, rischi;
- un esperimento di validazione con criteri chiari per decidere se procedere o abbandonare;
- un pacchetto da passare alla verifica tecnica.

La top 5 include anche due riserve **non consigliate**: le ore per i finanziamenti delle no-profit e le perdite sulle spedizioni Shopify.

## Cosa manca

- **Disponibilità a pagare:** nessuna delle tre opportunità ha ancora una prova concreta, cioè un pagamento, un pre-ordine o una lettera d'intenti. Gli esperimenti di validazione sono **proposte, non ancora eseguite**.
- **Decisione da prendere:** se l'opportunità n. 2 è abbastanza diversa dall'idea esclusa sui listini fornitori. Secondo me sì, perché controlla fatture di servizi logistici rispetto a un contratto e non confronta prezzi di prodotti tra fornitori. Ma la decisione spetta a te.
- **Fonti poco coperte:** X/Twitter, Discord, YouTube e le recensioni di G2, Capterra e degli app store.

## Prossimi passi suggeriti

1. Decidere sull'opportunità n. 2.
2. Avviare in parallelo:
   - la **verifica tecnica** delle 3 opportunità (API, architettura, rischi, tempi), senza ancora costruire il prodotto;
   - gli **esperimenti di validazione** con utenti reali (report gratuiti, controlli manuali offerti come servizio, interviste).
3. Decidere se costruire **solo dopo** i risultati di entrambi.

## Dove trovare i dettagli

Tutto è nella cartella `ricerca/` del repository, sul branch `claude/ricerca-755u6f`, in una pull request in bozza non ancora unita: https://github.com/teodrt/trovare-software-/pull/1

| File | Contenuto |
|---|---|
| `01-segnali.md`, `dati/segnali.tsv` | i 122 segnali |
| `02-cluster-e-concorrenza.md` | i 28 problemi e il filtro sulla concorrenza |
| `03-candidati-seri.md` | la valutazione dei 10 candidati |
| `04-punteggi.md`, `06-tabella-comparativa.md` | punteggi e confronto finale |
| `05-top5.md` | le schede della top 5 |
| `07-codex-handoff.md` | i pacchetti per la verifica tecnica |
| `08-approfondimenti.md` | le verifiche su fonti dati, API e bandi |
| `strumenti/` | gli script usati per la raccolta |
