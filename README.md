# Tesi magistrale — Amadio Ronchini

**Amadio Ronchini e le carte farnesiane dell'Archivio di Stato di Parma.**
*Ordinamento, schedatura e valorizzazione dei documenti nell'Ottocento (1836--1890).*

Progetto per l'Università degli Studi della Tuscia, Dipartimento di Studi Umanistici. Lingue Lettere Beni culturali (DISTU). Si tratta di una **bozza di lavoro**: completare le parti indicate come «Da sviluppare» e verificare le citazioni prima della consegna.

## Caricare il progetto su Overleaf

1. Accedere a Overleaf e scegliere **New Project → Upload Project**.
2. Caricare direttamente il file ZIP, senza decomprimerlo.
3. Verificare che il documento principale sia `main.tex`.
4. Nelle impostazioni del progetto selezionare il compilatore **pdfLaTeX**. La bibliografia usa **Biber**, già impostato in `main.tex`; Overleaf esegue automaticamente le compilazioni necessarie.
5. Premere **Recompile**.

## Modificare i dati del frontespizio

Tutti i dati si modificano in `dati_tesi.tex`: titolo, sottotitolo, candidato, matricola, relatore, correlatore e anno accademico. Il frontespizio e i metadati del PDF si aggiornano automaticamente.

- La classe predefinita è **LM-89**. Per **LM-2**, commentare con `%` le due righe attive e decommentare le due righe relative a LM-2.
- Per omettere il correlatore, lasciare vuoto il contenuto di `\nomecorrelatore{}`.
- L'anno accademico è impostato su 2026--2027; per il 2025--2026 modificare il valore di `\annoaccademico`.
- Adattare, se necessario, le etichette Candidato/Candidata, Relatore/Relatrice e Correlatore/Correlatrice.

## Struttura del progetto

| File o cartella | Contenuto |
|---|---|
| `main.tex` | Impostazioni generali e ordine delle parti |
| `dati_tesi.tex`, `frontespizio.tex` | Dati della tesi e frontespizio |
| `sezioni/` | Riassunto e abstract, introduzione, conclusioni, catalogo, appendici, ringraziamenti |
| `capitoli/` | Quattro capitoli |
| `bibliografia.bib` | Fonti archivistiche, normativa, opere di Ronchini e studi |
| `immagini/` | Logo UNITUS e tavole tratte dall'inventario del 1989 |

## Scrivere e citare

Usare `\footnote{\cite[p.~13]{ghini1989}.}` oppure `\footcite[p.~13]{ghini1989}`. Per le segnature è disponibile `\aspr{1}{14}`, che produce: ASPr, *Raccolta Ronchini*, b. 1, fasc. 14.

In LaTeX i caratteri speciali usati come testo vanno preceduti da una barra rovesciata: `\&`, `\%`, `\#`, `\_`. Il simbolo `%` non preceduto dalla barra introduce un commento.

Le indicazioni di lavoro sono racchiuse nel comando `\dalavorare{...}`. Per nasconderle tutte, sostituire `\lavorotrue` con `\lavorofalse` in `main.tex`. Rimuovere manualmente le diciture di bozza nel riassunto, nell'abstract, nelle conclusioni e nei ringraziamenti.

Per aggiungere una scheda documentaria, copiare un ambiente `schedaArchivistica` in `sezioni/catalogo_tavole.tex`, cambiando numero ed etichetta. Prima di riprodurre nella tesi definitiva le immagini dell'inventario, verificare le condizioni di pubblicazione richieste dall'Archivio di Stato di Parma.

## Gestire la bibliografia

La bibliografia finale è suddivisa in quattro parti secondo il campo `keywords`: `archivi`, `normativa`, `opere`, `studi`. Ogni nuova voce deve avere una di queste categorie, altrimenti non comparirà nella bibliografia suddivisa.

- **Stampare tutte le voci:** è l'impostazione attuale, grazie a `\AtBeginDocument{\nocite{*}}` in `main.tex`.
- **Stampare soltanto le opere citate:** commentare quella riga.
- **Aggiungere solo alcune opere non citate:** commentare la stessa riga e inserire, per esempio, `\nocite{lasagni1999,cassetti2008}` prima di `\end{document}`.
- **Stampare una bibliografia unica:** in `main.tex`, commentare le sei righe da `\printbibheading` all'ultimo `\printbibliography` e decommentare la riga alternativa `\printbibliography[heading=bibintoc,title={Bibliografia}]`.

## Voci da verificare

Cercare in `bibliografia.bib` il commento **`% DA VERIFICARE`**. Le stesse voci hanno `note = {Voce da verificare. ...}` e la parola chiave `daverificare`. La nota viene stampata anche nel PDF, così da rendere visibile l'incertezza.

Dopo aver controllato la fonte:

1. correggere o completare i campi della voce;
2. eliminare il commento `% DA VERIFICARE`;
3. eliminare dal campo `note` l'avvertenza, conservando le eventuali informazioni utili;
4. togliere `daverificare` dal campo `keywords`.

Per stampare un elenco di controllo delle sole voci dubbie si può aggiungere temporaneamente in `main.tex`:

    \printbibliography[title={Voci da verificare},keyword=daverificare]

La bibliografia riunisce le fonti del testo biografico, la bibliografia e le note dell'inventario del 1989 e i tre precedenti documenti bibliografici. Le opere semplicemente descritte come documenti all'interno dei singoli fascicoli dell'inventario non sono state tutte trasformate in voci bibliografiche. I dati mancanti non sono stati ricostruiti per supposizione. Il campo `annote` registra la provenienza delle voci dal censimento e gli identificativi SBN; normalmente non viene stampato.

Il testo OCR dell'inventario del 1989 contiene errori: ricontrollare sulle immagini le citazioni e le segnature prima della consegna.
