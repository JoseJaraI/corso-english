# Lezione 7 – Lessico SQL, dati e reporting

!!! abstract "Obiettivo"
    Alla fine di questa lezione saprai leggere ad alta voce e spiegare in inglese una query SQL e parlare di tabelle, colonne, filtri e aggregazioni come fanno i colleghi madrelingua.

## 1. Vocabolario

| Inglese | Italiano |
|---|---|
| query | interrogazione |
| row / record | riga / record |
| column / field | colonna / campo |
| primary key | chiave primaria |
| to filter | filtrare |
| to group by | raggruppare per |
| to aggregate | aggregare |
| null value | valore nullo |
| duplicate | duplicato |
| left join / inner join | join esterno sinistro / join interno |
| view | vista |
| KPI (key performance indicator) | indicatore chiave |

## 2. Come si legge una query

```sql
SELECT region, SUM(amount) AS total_sales
FROM sales
WHERE year = 2026
GROUP BY region
HAVING SUM(amount) > 10000
ORDER BY total_sales DESC;
```

> *"This query **selects** the region and the **sum of** the amount, **as** total sales, **from** the sales table. It **filters** the rows **where** the year is 2026, **groups** them **by** region, **keeps only** the regions with total sales **over** ten thousand, and **sorts** the result **in descending order**."*

## 3. Dialogo

> **Priya (Analyst):** Jose, the dashboard shows fewer customers than last month. Any idea why?
>
> **Jose:** Let me check the query. … OK, I think I see it. We're using an **inner join** between customers and orders.
>
> **Priya:** And what does that mean in practice?
>
> **Jose:** It means we only count customers who have **at least one order**. Customers with no orders this month are dropped.
>
> **Priya:** Ah, so we should use a left join?
>
> **Jose:** Exactly. With a **left join** we keep all customers, and the order columns are just **null** for the ones without orders.
>
> **Priya:** Makes sense. Can you also check for duplicates?
>
> **Jose:** Sure. I'll run a quick **count by customer ID** to see if any ID appears more than once.

## 4. Frasi utili

=== "Tabelle e colonne"
    - *The table has about two million rows.*
    - *The primary key is the customer ID.*
    - *This column contains a lot of nulls.*
    - *Which table does this field come from?*

=== "Leggere SQL"
    - *We select … from …*
    - *We filter on the year.*
    - *We group by region.*
    - *The result is sorted by date, descending.*

=== "Controlli sui dati"
    - *Let me run a quick count.*
    - *There are 150 duplicates on the ID.*
    - *The totals don't match.*
    - *The numbers add up now.*

=== "Reporting"
    - *Sales went up by 5% compared to last month.*
    - *The KPI is below target.*
    - *This is a year-on-year comparison.*
    - *The data is refreshed every morning.*

## 5. Grammatica minima

**Numeri grandi** (si legge senza "and" nel mezzo, tranne prima delle decine nell'inglese britannico):

- 2,500 → *two thousand five hundred*
- 1,200,000 → *one point two million* / *one million two hundred thousand*
- 0.5% → *zero point five percent* (in inglese si usa il **punto**, non la virgola)

**Comparativi** per i report:
*Sales are **higher than** last month.* · *Costs went **down by** 3%.* · *This is the **best** result of the year.*

!!! warning "Errore tipico"
    ❌ *2,5 millions*
    ✅ *2.5 **million*** (punto decimale, e *million* senza *-s* dopo un numero)

## 6. Esercizi

### Esercizio A – Completa

*null · primary key · filter · group by · duplicates*

1. Each customer has a unique ID: it's the ______.
2. Let's ______ on the year 2026 only.
3. We need to ______ region to see the totals.
4. This field is empty, so the value is ______.
5. The same order appears twice: we have ______.

??? success "Soluzioni"
    1. primary key · 2. filter · 3. group by · 4. null · 5. duplicates

### Esercizio B – Leggi la query ad alta voce

```sql
SELECT customer_id, COUNT(*) AS orders
FROM orders
WHERE status = 'OPEN'
GROUP BY customer_id;
```

??? success "Soluzione possibile"
    This query selects the customer ID and the count of orders from the orders table. It filters the rows where the status is open and groups them by customer ID.

### Esercizio C – Scrivi i numeri in inglese

1. 3.000 clienti
2. 1,5 milioni di righe
3. 12,7%

??? success "Soluzioni"
    1. 3,000 customers – *three thousand customers*
    2. 1.5 million rows – *one point five million rows*
    3. 12.7% – *twelve point seven percent*

### Esercizio D – Il tuo turno

Prendi una query che usi al lavoro e spiegala in inglese, ad alta voce, come se la stessi mostrando a un collega in una call.
