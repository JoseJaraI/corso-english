# English by Claude

Sito del corso di inglese con tre percorsi: **Data & IT**, **Segreteria & Ufficio**, **British English**.
È fatto con [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) e viene pubblicato su GitHub Pages.

## Vederlo sul tuo PC

```bash
python -m venv .venv
.venv\Scripts\activate          # su Windows
pip install -r requirements.txt
mkdocs serve
```

Poi apri http://127.0.0.1:8000

## Aggiungere una lezione

1. Copia `docs/risorse/modello-lezione.md` nella cartella del percorso giusto
2. Scrivi la lezione
3. Aggiungila alla sezione `nav` di `mkdocs.yml`
4. `git add . && git commit -m "Nuova lezione" && git push`

A ogni push su `main`, GitHub ricostruisce e pubblica il sito da solo.
