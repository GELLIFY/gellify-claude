# TAXONOMY-KNOWLEDGE — Bug

Vocabolario controllato per arricchire le segnalazioni di difetto al momento del carding. Descrive **come arriva** e **cosa si vede**, non ciò che emerge dopo l'analisi.

Severità ≠ Priorità. La priorità è decisa altrove (triage / board).

---

## Modello

| Asse | Cardinalità | Obbligo |
|---|---|---|
| Fonte | singolo | sì |
| Storia | multi | no |
| Sintomo | multi | sì (≥1) |
| Severità | singolo | sì |

Multi-valore = co-occorrenze ammesse senza tie-break (un difetto reale è spesso multi-sintomo).

---

## Fonte

| Valore | Definizione | Campi minimi |
|---|---|---|
| Cliente | Segnalazione esterna via supporto, ticket, mail, chiamata. | Canale ingresso · Contatto reporter · Descrizione testuale · Frequenza percepita · Quando osservato |
| Monitoring | Alert automatico, metrica fuori soglia, log d'errore. | Sorgente alert · Metrica/regola · Soglia · Finestra temporale · Link dashboard/log |
| Interno | Dev, QA, PO, BA in sviluppo, test, demo. | Ambiente · Steps verificati · Commit/PR sospetto se noto |

Una segnalazione cliente confermata da monitoring resta `Cliente`: la conferma è analisi, non cambia l'origine.

---

## Storia

| Valore | Definizione |
|---|---|
| Nuovo | Comportamento mai funzionato come atteso. |
| Regressione | Comportamento prima funzionante, ora rotto dopo un cambio. |
| Latente | Difetto preesistente, scoperto ora per nuove condizioni d'uso. |

Co-occorrenza tipica: `Regressione + Latente` (cambio recente espone difetto antico). Lasciare vuoto se ignoto.

---

## Sintomo

| Valore | Definizione | Esempio |
|---|---|---|
| Funzionalità | Flusso non si completa o esito diverso dallo specificato. | "Salva" non persiste. |
| Dati | Flusso completato, output o stato persistito incoerente o errato. | Totale fattura sbagliato. |
| Prestazioni | Risposta corretta ma fuori dai vincoli di tempo o risorsa. | Pagina in 12s. |
| Disponibilità | Sistema o funzione inaccessibile, errore terminale, blocco d'uso. | 500 ricorrente; loop. |
| UI/UX | Flusso e output corretti, presentazione o usabilità compromessa. | Bottone tagliato; label fuorviante non bloccante. |
| Sicurezza | Esposizione, escalation, leak, auth bypass. | Endpoint senza auth. |

Almeno un valore va sempre presente. Più valori ammessi quando la segnalazione li implica simultaneamente.

---

## Severità

Criterio: impatto utente osservato.

| Valore | Definizione |
|---|---|
| Bloccante | Molti utenti non possono procedere; nessun workaround praticabile. |
| Alta | Molti utenti degradati, o pochi utenti bloccati. |
| Media | Pochi utenti degradati; uso possibile con frizione. |
| Bassa | Cosmetico o marginale; nessun impatto operativo. |

---

## Regole d'uso

- DoR Bug: Fonte, ≥1 Sintomo, Severità sempre presenti; Storia se nota.
- Multi-valore: separare con virgola (`Disponibilità, Sicurezza`).
- Evoluzione: i valori dell'asse Storia possono essere aggiunti dopo l'analisi senza riaprire il DoR.
