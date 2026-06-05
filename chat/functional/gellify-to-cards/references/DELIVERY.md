# DELIVERY — destinazione delle card

Le card vivono in un **modello canonico interno** (tipo, titolo, descrizione, AC, test case, layer, tassonomia Bug, AFK/HITL, dipendenze, riferimenti, marcatori `🔧 Soluzione ponte`). La destinazione è solo un **renderer** di quel modello.

Dopo l'approvazione (Fase 3) chiedi: **Jira / Markdown / Excel?**

---

## Jira (creazione diretta) — gated da capability probe

Mostra l'opzione Jira **solo se** la scrittura è possibile. Probe runtime:

1. `getAccessibleAtlassianResources` → verifica lo scope `write:jira-work` e ottieni il `cloudId`.
2. `getVisibleJiraProjects(cloudId, action="create")` → conferma ≥1 progetto con permesso di creazione.

Se il probe fallisce (niente connettore / niente scope / nessun progetto creabile) → **non mostrare** l'opzione Jira; offri il **fallback CSV import-Jira**.

Se l'utente sceglie Jira:
1. Chiedi il **progetto** (link o key); valida che sia tra i creabili.
2. **Risolvi a runtime gli id degli issue type del progetto** (variano per progetto): usa gli `issueTypes` già espansi da `getVisibleJiraProjects` o `getJiraProjectIssueTypesMetadata`. Mappa Story / Task / Bug → id reali.
3. Se il progetto **non ha** un tipo necessario (es. niente Story o niente Bug) → **avvisa** e proponi: mapping su un tipo presente, oppure fallback CSV/Markdown per quelle card.
4. Crea le card con `createJiraIssue` (Epic come parent dove serve). Mostra i link delle issue create.

> La descrizione Jira porta tutte le sezioni del modello canonico.

---

## Markdown (documento)

```
# [Prodotto] — [Modulo]: Card
> Riferimenti: PRD vX — data | Design: link | Approccio: tracer bullet verticali

## Valori liste predefinite
[tabella con tutte le liste e i valori confermati / 🔧 ponte]

## [ID] · [Titolo]
**Tipo:** Story / Task / Bug   **AFK/HITL:** …   **Bloccato da:** …

[anatomia del tipo come da CARD-FORMAT.md: User Story / Obiettivo / Comportamento,
 AC, Test Case, Layer, Tassonomia, Riferimenti]
```

Ordina le card per dipendenza (bloccanti prima); referenzia i blocchi per ID.

---

## Excel / CSV

Una **riga per card**. Colonne:

`ID | Tipo | Titolo | Persona | Descrizione | Criteri di accettazione | Test Case | Layer | Tassonomia Bug | AFK/HITL | Dipendenze | Riferimenti | DoR / Soluzioni ponte`

Il **CSV import-Jira** è anche il fallback quando il connettore non c'è: intestazioni compatibili con l'importer (`Summary`, `Issue Type`, `Description`, …), un campo per riga.
