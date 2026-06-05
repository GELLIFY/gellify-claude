# CARD FORMAT — GELLIFY

Specifica di formato delle card. Contenuto in italiano (o lingua del progetto); endpoint e nomi tecnici in inglese.

Tipi: **Story**, **Task tecnico**, **Bug**, **Epic** (contenitore, nessun template).

**Indice:** Titolo · Story · Task tecnico · Bug · Layer per tipo · Definition of Ready

---

## Titolo

- **Story / Bug:** `[Persona] — Verbo + oggetto + contesto` — es. `[DM] — Crea un progetto`
- **Task tecnico:** `Verbo + oggetto + contesto` (nessuna persona) — es. `Espone l'endpoint di sincronizzazione fasi`
- Una riga. Tag di dominio ammesso ma non sostituisce la struttura. Persona obbligatoria per Story/Bug (dal glossario; se assente chiedi una volta).

---

## Story — anatomia completa

### User Story
```
Come [persona del prodotto],
voglio [azione specifica e concreta],
affinché [beneficio reale e misurabile per l'utente].
```
> Il beneficio **non può essere tecnico** ("avere i dati nel DB"): dev'essere valore visibile all'utente.

### Descrizione
Prosa del flusso end-to-end: ingresso → azione → cosa vede → cosa succede al salvataggio.

**Campi obbligatori:** `[Nome] — [tipo: testo / lista / data / booleano] — valori se lista: [v1, v2, v3]`
**Campi opzionali:** `[Nome] — [tipo]`

### Criteri di Accettazione — Dato / Quando / Allora
≥1 positivo + ≥1 negativo (input invalido / permesso negato / errore) + ≥1 edge se valori limite, stati vuoti o concorrenza. **Un criterio di validazione per ogni campo obbligatorio** (messaggio d'errore esatto + nessun salvataggio).

| ID | Scenario | Given | When | Then |
|----|----------|-------|------|------|
| 1 | [Happy path] | [stato sistema/utente] | [azione] | [risultato esatto e verificabile] |
| 3 | [Validazione campo X] | [form, campo vuoto] | Clicca "Salva" | Mostra "[X] obbligatorio" sotto il campo; nessun salvataggio |
| N | [RBAC se rilevante] | [ruolo non autorizzato] | Chiama `[METODO /endpoint]` | 403 Forbidden |

Regole: `Allora` non misurabile → riscrivi; `Dato che` su stato interno → Note Tecniche; `Quando` con >1 azione → dividi; nessun path testabile → scarta. Errore inventato per procedere → `🔧 Soluzione ponte`.

### Test Case
| ID | Tipo | Precondizioni | Passi | Risultato atteso | Note |
|----|------|---------------|-------|-----------------|------|

Sempre: **Funzionale** (happy path), **Validazione** (uno per campo obbligatorio), **Sicurezza/RBAC** (se restrizioni di ruolo). Se rilevanti: **Edge case**, **Integrazione**.

### Layer coinvolti
- **Schema:** [tabelle + campi chiave]
- **API:** [endpoint con metodo, es. `POST /projects`]
- **UI:** [componenti]
- **Test:** [cosa testare]

(`⚠️` dove ignoto, mai bloccare)

### Riferimenti
- **Design:** [link Figma + node-id / file HTML / `⚠️ Design non disponibile — da definire prima dello sviluppo`]
- **Stati UI documentati:** [default / empty / error / loading / success — solo quelli presenti]
- **PRD:** [RF-XX]
- **RBAC inline:** i permessi NON sono una card separata — ogni Story include i propri scenari di accesso negato dove rilevante.

---

## Task tecnico
```
Obiettivo: [cosa viene consegnato — una frase]
Perimetro incluso: [in scope]
Perimetro escluso: [esplicitamente fuori scope]
Layer (tag): [Schema | API | UI | Test — quale/i tocca]
```
AC = affermazioni verificabili (es.: il file esiste al path [X] · la CI passa · tempo di risposta ≤ [X ms] in condizioni [Y] · l'agente risponde correttamente al termine [X]).

---

## Bug
```
Comportamento attuale: [cosa succede oggi]
Comportamento atteso: [cosa dovrebbe succedere]
Steps to reproduce:
  1. [step]
  2. [step]
Environment: [ambiente · browser/device · ruolo utente · stato dei dati]
Tassonomia: TAXONOMY-KNOWLEDGE.md → Fonte · Storia · Sintomo (≥1) · Severità
```
AC — Fix:
```
Dato che [condizione che riproduceva il bug],
quando [azione],
allora [comportamento atteso ripristinato].
```
**Prevention** (conversazione, non scrittura): con ≥1 Dev, come prevenire la ricorrenza (test automatici | aggiornamento SKILL dell'agente | best-practice → nuova Story). Senza Dev in sessione → `deferred`.

---

## Layer tecnici per tipo (non uniformi)
- **Story** → 4 layer Schema/API/UI/Test.
- **Task tecnico** → **tag di layer** (quale/i tocca), non i 4 layer pieni.
- **Bug** → esclusi; al più "layer sospetto" come indizio.

---

## Definition of Ready

I gap **non bloccano**: si flaggano e si procede; i `🔧 Soluzione ponte` compaiono nella lista gap.

### Base — tutti i tipi
- [ ] Titolo nel formato del tipo
- [ ] Tipo impostato
- [ ] Dipendenze elencate (o `Nessuna`); bloccanti risolti o nello stesso Sprint
- [ ] Un Dev senza contesto può iniziare senza domande

### Story
- [ ] Come/Voglio/Affinché + Persona presenti; Contesto ≥2 frasi
- [ ] ≥1 AC positivo + ≥1 negativo; ogni `Allora` misurabile; ≤8 AC
- [ ] Layer (o `⚠️`); Riferimenti design (o `⚠️`); Test Case presenti

### Task tecnico
- [ ] Obiettivo in una frase; Perimetro incluso + escluso; ≥1 AC verificabile
- [ ] Un agente AI riconosce obiettivo, confine, criterio di successo

### Bug
- [ ] Comportamento attuale + atteso; Steps to reproduce (obbligatori se Fonte = Interno); Environment
- [ ] Tassonomia: Fonte, ≥1 Sintomo, Severità (Storia se nota)
- [ ] AC Fix verificabile; Prevention discussa con ≥1 Dev (o `deferred`)
