# Lezione 6 – Descrivere un bug o un incidente

!!! abstract "Obiettivo"
    Alla fine di questa lezione saprai descrivere in inglese un bug o un incidente in produzione: cosa è successo, che impatto ha, cosa stai facendo e quando sarà risolto.

## 1. Vocabolario

| Inglese | Italiano |
|---|---|
| bug / issue | errore / problema |
| incident | incidente (problema in produzione) |
| outage / downtime | interruzione del servizio |
| impact | impatto |
| root cause | causa principale |
| to investigate | indagare |
| to roll back | tornare alla versione precedente |
| hotfix | correzione urgente |
| to deploy | rilasciare |
| affected users / records | utenti / record coinvolti |
| post-mortem | analisi dopo l'incidente |
| to crash / to hang | bloccarsi / restare appeso |

## 2. Dialogo

> **Mark (Team Lead):** Jose, what's happening with the monthly report? The business says the numbers are wrong.
>
> **Jose:** Yes, I'm on it. This morning we noticed that the totals for December are about 20% too high.
>
> **Mark:** What's the impact?
>
> **Jose:** It affects only the December report. About 3,000 records are duplicated. The other months are fine.
>
> **Mark:** Do you know the root cause?
>
> **Jose:** We're still investigating, but it looks like the extract ran twice on 14 December, so the same data was loaded two times.
>
> **Mark:** OK. What's the plan?
>
> **Jose:** First, I'm going to remove the duplicates and re-run the report. That should take about an hour. Then I'll add a check to block a second load on the same day.
>
> **Mark:** Great. Can you send an update to the business when it's fixed?
>
> **Jose:** Sure. And I'll write a short post-mortem so it doesn't happen again.

## 3. Frasi utili

=== "Cosa succede"
    - *We noticed that…*
    - *The job failed at step 3.*
    - *The report shows wrong values for…*
    - *The system is down / slow.*

=== "Impatto"
    - *It affects about 3,000 records.*
    - *Only the December report is affected.*
    - *Users can't log in.*
    - *There's no impact on production.*

=== "Causa"
    - *We're still investigating.*
    - *It looks like… / It seems that…*
    - *The root cause was…*
    - *It was caused by…*

=== "Soluzione"
    - *I'm on it.*
    - *We've rolled back to the previous version.*
    - *A fix will be deployed tonight.*
    - *It should be fixed within an hour.*

## 4. Grammatica minima

**Past simple vs present perfect** quando racconti un incidente:

- ***Past simple*** per il momento preciso: *The job **failed** at 2 am. The extract **ran** twice.*
- ***Present perfect*** per lo stato attuale: *We'**ve fixed** the issue. We'**ve rolled back**.*

**Linguaggio prudente** quando non sei sicuro:
*It **looks like** the extract ran twice.* · *It **might be** a network issue.* · *It **seems** to be fixed.*

!!! warning "Errore tipico"
    ❌ *The job has failed yesterday.*
    ✅ *The job **failed** yesterday.*
    Con un tempo preciso nel passato (*yesterday, at 2 am, on Monday*) si usa il past simple.

## 5. Esercizi

### Esercizio A – Completa

*root cause · roll back · hotfix · affected · outage*

1. The ______ lasted two hours and nobody could access the portal.
2. Only 50 customers were ______.
3. We'll deploy a ______ tonight.
4. If the new version doesn't work, we'll ______.
5. The ______ was a wrong configuration file.

??? success "Soluzioni"
    1. outage · 2. affected · 3. hotfix · 4. roll back · 5. root cause

### Esercizio B – Past simple o present perfect?

1. The server ______ (crash) at 3 am.
2. We ______ (already / fix) the problem.
3. The client ______ (call) us this morning.
4. We ______ (not find) the root cause yet.

??? success "Soluzioni"
    1. crashed · 2. have already fixed · 3. called · 4. haven't found

### Esercizio C – Rendi la frase più prudente

1. It's a network problem.
2. The bug is in the new script.
3. It will be fixed today.

??? success "Soluzioni possibili"
    1. It **looks like** a network problem.
    2. The bug **seems to be** in the new script.
    3. It **should be** fixed today.

### Esercizio D – Il tuo turno

Scrivi un breve aggiornamento per il business (5 frasi) su un incidente: cosa è successo, impatto, causa (anche solo probabile), cosa state facendo, quando sarà risolto.
