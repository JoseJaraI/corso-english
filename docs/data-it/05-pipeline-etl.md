# Lezione 5 – Spiegare una pipeline ETL

!!! abstract "Obiettivo"
    Alla fine di questa lezione saprai spiegare in inglese come funziona una pipeline di dati, passo dopo passo, sia a un collega tecnico sia a una persona non tecnica.

## 1. Vocabolario

| Inglese | Italiano |
|---|---|
| to extract | estrarre |
| to transform | trasformare |
| to load | caricare |
| source system | sistema sorgente |
| target table | tabella di destinazione |
| staging area | area di appoggio intermedia |
| to clean (data) | pulire (i dati) |
| to map (fields) | mappare (i campi) |
| to join | unire (tabelle) |
| to schedule | pianificare (un job) |
| upstream / downstream | a monte / a valle |
| data lineage | tracciabilità del dato |

## 2. Dialogo

> **Sophie (Business):** Jose, can you explain how the customer data gets into the report? I'm not technical, so keep it simple.
>
> **Jose:** Sure. Think of it as three steps. First, we **extract** the data from the source system, in this case SAP. Every night at 2 am, a job takes a copy of the customer table.
>
> **Sophie:** OK, and then?
>
> **Jose:** Then we **transform** it. The data goes into a staging area, where we clean it: we remove duplicates, fix the date formats and map the SAP codes to our internal codes.
>
> **Sophie:** And the last step is loading, right?
>
> **Jose:** Exactly. Finally, we **load** the clean data into the target table, and the report reads from there. So if something is wrong in the report, we can trace it back step by step.
>
> **Sophie:** That's really clear, thanks. And what happens if SAP is late?
>
> **Jose:** Then everything downstream is late too. That's why we have an alert: if the extract isn't ready by 3 am, we get an email.

## 3. Frasi utili

=== "Struttura"
    - *It works in three steps.*
    - *First, … Then, … After that, … Finally, …*
    - *The data comes from… and goes to…*
    - *This step depends on…*

=== "Per tecnici"
    - *We join the two tables on the customer ID.*
    - *The job runs every night at 2 am.*
    - *The data is loaded incrementally / in full.*
    - *We keep a history of changes.*

=== "Per non tecnici"
    - *Think of it as…*
    - *In simple terms, …*
    - *Basically, we take the data from A, clean it and put it in B.*
    - *It's like… (a factory line, a filter)*

=== "Problemi"
    - *If the source is late, everything downstream is late.*
    - *The bottleneck is the transformation step.*
    - *We can trace the issue back to…*

## 4. Grammatica minima

**Passivo** per descrivere processi (conta cosa succede ai dati, non chi lo fa):
*We load the data.* → *The data **is loaded** into the target table.*
*Someone cleans the data.* → *The data **is cleaned** in the staging area.*

Forma: **is / are + participio passato**.

**Connettivi di sequenza**: *first, then, after that, next, finally*.

!!! warning "Errore tipico"
    ❌ *The datas are loaded.*
    ✅ *The **data is** loaded.* (o *the data are*, più formale)
    *Data* non prende mai la *-s*. Nel linguaggio di tutti i giorni si usa quasi sempre al singolare.

## 5. Esercizi

### Esercizio A – Metti in ordine i passi

- a) The clean data is loaded into the target table.
- b) The data is extracted from SAP.
- c) The report reads from the target table.
- d) Duplicates are removed in the staging area.

??? success "Soluzione"
    b → d → a → c

### Esercizio B – Trasforma al passivo

1. We schedule the job every night.
2. The system sends an alert.
3. We map the codes to internal values.

??? success "Soluzioni"
    1. The job **is scheduled** every night.
    2. An alert **is sent** (by the system).
    3. The codes **are mapped** to internal values.

### Esercizio C – Completa

*upstream · downstream · staging · join · schedule*

1. We ______ the orders and customers tables on the customer ID.
2. If the source is late, all ______ processes are late.
3. The raw data goes into the ______ area first.
4. The problem is ______: it comes from the source system.
5. Can you ______ the job for 2 am?

??? success "Soluzioni"
    1. join · 2. downstream · 3. staging · 4. upstream · 5. schedule

### Esercizio D – Il tuo turno

Spiega una pipeline su cui lavori (o una inventata) in due versioni: 
1. per un collega tecnico (5 frasi);
2. per un manager non tecnico (3 frasi, con un paragone).
