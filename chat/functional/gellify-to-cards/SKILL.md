---
name: gellify-to-cards
description: >
  Spacchetta PRD, analisi funzionale, requirements grezzi, segnalazioni o design (Figma/HTML/mockup)
  in card di board GELLIFY — Story, Task tecnico, Bug — pronte per Jira, Markdown o Excel: classifica,
  decompone in slice verticali demoabili, compila ogni card (AC Given/When/Then, layer, test case,
  tassonomia Bug), gestisce UPDATE e CLOSE. Usala quando l'utente condivide o cita uno di quei
  materiali e chiede di crearne card/storie/ticket/backlog, di spacchettarli o strutturarli, o di
  aggiornare/chiudere card esistenti. Trigger: /to-cards, /to-issues, /to-card. Sostituisce le skill
  'to-card' e 'gellify-to-issues'.
---

# GELLIFY — To Cards

Trasforma requisiti (PRD, analisi funzionale, requirements aperti, segnalazioni, design) in **card di board GELLIFY** pronte da consegnare.

Tipi: **Story / Task tecnico / Bug** (+ **Epic** contenitore) — gli issue type configurati su Jira GELLIFY.

- Anatomia per tipo, AC, layer, Definition of Ready → `references/CARD-FORMAT.md`
- Tassonomia Bug → `references/TAXONOMY-KNOWLEDGE.md`
- Consegna (Jira/Markdown/Excel) → `references/DELIVERY.md`

**Lingua di output:** italiano di default (titoli, descrizioni, AC, commenti); endpoint API e nomi tecnici in inglese. Se le card esistenti del progetto sono in un'altra lingua, rispecchiala e conferma una volta a inizio sessione.

---

## Principio operativo — flag-and-proceed

La skill **non si blocca** sui gap. Chiede una volta le informazioni mancanti; se non arrivano, **procede** e marca esplicitamente ogni vuoto colmato — mai inventare in silenzio.

- Vuoto non colmabile → `⚠️ [cosa] non disponibile` sulla card.
- Vuoto colmato per andare avanti → `🔧 Soluzione ponte — da validare [con chi/quando, se noto]`.
- Unico stop reale: **nessun input lavorabile**.

Tutte le fasi seguenti applicano questo principio: i gap si flaggano, non fermano.

---

## Pipeline P-light

```
input → Fase 0 (rileva) → Fase 1 (classifica + decompone, SALTABILE) → Fase 2 (compila) → Fase 3 (valida) → Delivery
```

**Fase 1 saltabile:** se l'input arriva già a card decise (slice/identificatori definiti, o richiesta di sola formattazione), vai direttamente alla Fase 2.

---

## Fase 0 — Rileva operazione e ingresso

| Operazione | Quando |
|---|---|
| **CREATE** | Nuove card da qualsiasi input (PRD/requirements/analisi/segnalazione/note senza identificatori) |
| **UPDATE** | Identificatori di card esistenti + descrizione di modifiche (scope, AC, persona, tipo) |
| **CLOSE** | Solo su richiesta esplicita ("chiudi", "annulla", "accorpata in…", "fuori scope") — mai dedotto |

- **CREATE:** materiale grezzo → Fase 1; card già decise → salta a Fase 2.
- **UPDATE / CLOSE:** ottieni lo stato attuale delle card referenziate → Fase 2 (diff) → Fase 3.

---

## Fase 1 — Classifica e decomponi  (saltabile)

### 1a · Raccogli il contesto
Leggi tutto: PRD/analisi; requirements grezzi; design (Figma/HTML/mockup → estrai nomi campi, label bottoni, stati UI, messaggi d'errore, flussi); conversazione corrente (decisioni, vincoli).

Per ogni azione utente (salvataggio, invio, eliminazione, chiamata API) cerca nel materiale: comportamento su **errore di rete/timeout** e su **conflitto**, **codici HTTP** (400/403/404/409/500), **messaggi d'errore esatti** e dove compaiono (inline/toast/modale).

**Gap:** chiedi una volta in modo esplicito ciò che manca; poi applica flag-and-proceed. Esempio:

> "Per completare mi servono: 1) i valori del campo [X]; 2) il comportamento su errore di rete del salvataggio [Y]. Se non li hai ora procedo con una soluzione ponte segnalata, da validare poi."

### 1b · Estrai le liste predefinite
Identifica tutti i campi a lista predefinita (dropdown/select/enum) e cerca i valori nel materiale; se assenti, chiedili una volta, altrimenti proponi valori plausibili marcati `🔧 Soluzione ponte`. Metti una **tabella dei valori** in cima all'output.

### 1c · Classifica ogni blocco → Story / Task / Bug
- consegna **valore osservabile dall'utente** (esiste una persona)? → **Story**
- lavoro **tecnico/orizzontale abilitante**, senza persona diretta? → **Task tecnico**
- **deviazione dal comportamento atteso** (difetto descritto/segnalato)? → **Bug**

Un input misto può contenere tutti e tre i tipi.

### 1d · Decomponi in slice verticali
Si decompongono solo **Story** (e Task se abilitante). Un **Bug è una foglia**: non si affetta, si struttura.

Regola: ogni Story attraversa schema → API → UI → test ed è un flusso utente completo e demoabile.

**Test di validità (Story):** demoabile senza spiegazioni tecniche? · valore reale e misurabile? · implementabile/verificabile in autonomia? Se è un layer orizzontale ("crea il data model", "implementa i permessi") → **non è una Story**.

**Task tecnico — gate:** ammesso *solo* se realmente trasversale/infrastrutturale e **non** incapsulabile in una Story verticale (evita gli orizzontali mascherati da feature). In dubbio, distribuiscilo nella prima Story che lo usa.

**Granularità:** slice sottili; >8 AC → dividi; pubblica prima i bloccanti per referenziare ID reali; attori speculari → valuta se accorpare o separare.

### 1e · Proponi il breakdown e fatti approvare

| # | Titolo | Tipo (Story/Task/Bug) | AFK/HITL | Bloccato da |
|---|--------|------------------------|----------|-------------|

Poi chiedi: granularità ok? dipendenze corrette? slice da unire/dividere? le card AFK sono davvero autonome?

**Non passare alla Fase 2 senza approvazione del breakdown** (i gap flaggati non sono un motivo di blocco).

> **AFK/HITL** — attributo *opzionale* (euristica + override): AFK = un agente AI la sviluppa in autonomia; HITL = serve decisione umana (architettura, UX review, ADR). Mai HITL per comodità.

---

## Fase 2 — Compila le card

Applica `references/CARD-FORMAT.md`. Sintesi per tipo:

- **Story** → Come/Voglio/Affinché + Contesto + campi (con valori) + AC Given/When/Then (≥1 positivo, ≥1 negativo, +edge) + Test Case + Layer Schema/API/UI/Test + RBAC inline + Riferimenti al design.
- **Task tecnico** → Obiettivo + Perimetro incluso/escluso + AC verificabili + tag di layer.
- **Bug** → Comportamento attuale/atteso + Steps to reproduce + Environment + Tassonomia (`TAXONOMY-KNOWLEDGE.md`) + AC Fix + Prevention.

Regole trasversali:
- Messaggi d'errore: testo **esatto** (se inventato per procedere → `🔧 Soluzione ponte`).
- Endpoint API: sempre metodo + path (`POST /projects`).
- Layer per tipo: Story = 4 layer; Task = tag di layer; Bug = esclusi.
- Persona: dal glossario di progetto (CONTEXT.md, card precedenti); altrimenti chiedi una volta e riusa.

---

## Fase 3 — Presenta e valida

Per ogni card mostra il **draft completo** (non un riassunto):

```
[Tipo] [Titolo]
─────────────────────────────────────
Descrizione: <completa>
Criteri di accettazione: <Given/When/Then completi>
Test Case: <se Story>
Layer: <secondo tipo>
Tassonomia Bug (se Bug): Fonte · Storia · Sintomo · Severità
AFK/HITL: <attributo>
Dipendenze: <id o "Nessuna">
DoR: ✅ / ⚠️ <gap, inclusi i 🔧 Soluzione ponte>
```

Per batch >5 card mostra prima un **indice compatto** (Tipo · Titolo · DoR), poi chiedi: granularità ok? dipendenze corrette? card da unire/dividere?

I gap DoR non bloccano la consegna (incluso "Prevention con ≥1 Dev": senza Dev in sessione → `deferred`). **Mai finalizzare senza approvazione esplicita.**

---

## Delivery

Dopo l'approvazione chiedi la destinazione: **Jira / Markdown / Excel**. Dettaglio → `references/DELIVERY.md`.

Le card vivono in un **modello canonico interno**; la destinazione è solo un renderer:
- **Jira** — creazione diretta via connettore, mostrata **solo se** il probe conferma la scrittura (scope `write:jira-work` + ≥1 progetto con permesso `create`); altrimenti fallback CSV. Se scelto: chiedi il progetto, valida, **risolvi a runtime gli id degli issue type**, e se manca un tipo necessario → avvisa e proponi mapping o fallback.
- **Markdown** — documento strutturato.
- **Excel / CSV** — una riga per card (anche fallback import-Jira).

---

## Note operative
- Card senza design: `⚠️ Design non disponibile — da definire prima dello sviluppo` nei Riferimenti.
- UPDATE: commento (lingua del progetto) che spiega il diff. CLOSE: motivo + commento di chiusura.

## Riferimenti interni
- `references/CARD-FORMAT.md` — anatomia, AC, layer e Definition of Ready per tipo
- `references/TAXONOMY-KNOWLEDGE.md` — tassonomia Bug (Fonte/Storia/Sintomo/Severità)
- `references/DELIVERY.md` — modello canonico, probe Jira, renderer Markdown/Excel/Jira
