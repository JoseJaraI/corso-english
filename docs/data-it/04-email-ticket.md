# Lezione 4 – Email tecniche e ticket

!!! abstract "Obiettivo"
    Alla fine di questa lezione saprai scrivere in inglese un'email tecnica chiara e un ticket ben fatto: oggetto, contesto, richiesta, prossimi passi.

## 1. Vocabolario

| Inglese | Italiano |
|---|---|
| subject line | oggetto |
| to request | richiedere |
| attached / please find attached | in allegato |
| to escalate | portare il problema a un livello superiore |
| priority | priorità |
| steps to reproduce | passi per riprodurre (un problema) |
| expected / actual result | risultato atteso / ottenuto |
| workaround | soluzione temporanea |
| to assign | assegnare |
| to close / resolve a ticket | chiudere / risolvere un ticket |
| asap (as soon as possible) | il prima possibile |
| FYI (for your information) | per conoscenza |

## 2. Esempi

### Email: richiesta di accesso

> **Subject:** Access request – production logs (data sync project)
>
> Hi Mark,
>
> I hope you're well. I'm working on the data sync between GCM and SAP, and I need read access to the production logs to investigate some duplicate records.
>
> Could you please grant me access to the following folder?
> `/prod/logs/sync/`
>
> Ideally I would need it by Thursday, as we have a review on Friday.
>
> Thanks in advance,
> Jose

### Ticket: segnalazione di un problema

> **Title:** Nightly load fails on CUSTOMER table – duplicate key error
>
> **Priority:** High
>
> **Description:**
> Since 15 December, the nightly load fails on the CUSTOMER table.
>
> **Steps to reproduce:**
> 1. Run the job `load_customer` with the latest extract
> 2. Check the log at step 3 (insert)
>
> **Expected result:** all records are loaded.
> **Actual result:** the job stops with "duplicate key" error.
>
> **Workaround:** we are currently removing duplicates manually.
>
> **Attachments:** log file, sample of duplicate records.

## 3. Frasi utili

=== "Aprire"
    - *Hi Mark, / Hi team,*
    - *I hope you're well.*
    - *I'm writing to ask about…*
    - *Following our call this morning,…*

=== "Chiedere"
    - *Could you please…?*
    - *Would it be possible to…?*
    - *I'd appreciate it if you could…*
    - *Could you let me know by Thursday?*

=== "Informare"
    - *Just a quick update on…*
    - *Please find attached…*
    - *FYI, the job will be down tonight.*
    - *As discussed, …*

=== "Chiudere"
    - *Let me know if you have any questions.*
    - *Thanks in advance.*
    - *Best regards, / Kind regards,*
    - *Thanks, Jose*

## 4. Grammatica minima

**Could / Would** per richieste cortesi:
*Can you send me the file?* → ***Could** you send me the file?* → ***Would** it be possible to send me the file?*

**Imperativo + please** nei ticket e nelle istruzioni: va benissimo, è normale.
*Please **check** the log. **Restart** the job after the fix.*

**Since / from**:

- *Since 15 December* → da allora a oggi (il problema continua)
- *From 15 to 20 December* → periodo chiuso

!!! warning "Errore tipico"
    ❌ *I attach the file.* / *In attach the file.*
    ✅ ***Please find attached** the file.* / *I've **attached** the file.*

## 5. Esercizi

### Esercizio A – Completa con la parola giusta

*escalate · workaround · attached · FYI · priority*

1. Please find ______ the latest report.
2. ______, the server will be restarted at 6 pm.
3. If we don't get an answer by Friday, we'll ______ the issue.
4. There's no fix yet, but there's a ______.
5. This ticket has high ______ because it blocks the release.

??? success "Soluzioni"
    1. attached · 2. FYI · 3. escalate · 4. workaround · 5. priority

### Esercizio B – Rendi l'email più cortese

> Send me the file now. I need it. Jose

??? success "Soluzione possibile"
    Hi Anna,
    Could you please send me the file when you have a moment? I need it to finish the report by tomorrow.
    Thanks in advance,
    Jose

### Esercizio C – Scrivi il titolo del ticket

Per ogni problema scrivi un titolo chiaro (massimo 10 parole).

1. Il report mensile mostra valori a zero per la Lombardia.
2. Non riesci ad accedere al database di test.
3. Il job notturno è lento da una settimana.

??? success "Soluzioni possibili"
    1. Monthly report shows zero values for Lombardy
    2. Unable to access test database – permission denied
    3. Nightly job running slowly since last week

### Esercizio D – Il tuo turno

Scrivi un ticket vero su un problema che hai avuto al lavoro (anche inventato): titolo, priorità, descrizione, passi per riprodurlo, risultato atteso e ottenuto.
