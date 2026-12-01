---
layout: default
title: Finasteride
parent: Solo previsione del modello (L5)
nav_order: 198
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "FINASTERIDE"
predicted_indications: ["Ambras type hypertrichosis universalis congenita", "hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "familial isolated trichomegaly"]
description: "Finasteride: nuova indicazione prevista, Ipertricosi universale congenita di tipo Ambras (Ambras type hypertrichosis universalis congenita) (livello di evidenza L5). Indicazione originale: Non riport…"
---

# Finasteride
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **6** 
{: .fs-6 .fw-300 }

---

## Indice
{: .no_toc .text-delta }

1. TOC
{:toc}

---

<div id="pharmacist" markdown="1">

## Relazione di valutazione farmaceutica

</div>

## Finasteride: Ipertricosi universale congenita di tipo Ambras (Ambras type hypertrichosis universalis congenita)
{: .text-alpha }

## Sintesi in una frase

Finasteride è un inibitore della 5-alfa-reduttasi di tipo II, originariamente utilizzato per il trattamento dell'iperplasia prostatica benigna.
Il modello TxGNN ne prevede una possibile efficacia per l'**ipertricosi** (e, con punteggio leggermente più alto, per la sindrome di Ambras), ma al momento non risultano **studi clinici** registrati e sono disponibili solo **4 pubblicazioni** di tipo generale, senza evidenza diretta di efficacia.

---

## Panoramica rapida

Nota: la predizione con rango 1 (sindrome di Ambras) è priva di qualsiasi evidenza e di un razionale meccanicistico plausibile. Per questo la tabella riporta la predizione di rango 1 come indicato nel modello di report, mentre l'analisi delle evidenze si concentra sull'ipertricosi (rango 2), l'unica con letteratura associata.

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista (rango 1) | Ipertricosi universale congenita di tipo Ambras (Ambras type hypertrichosis universalis congenita) |
| Punteggio di predizione TxGNN | 0.9999 |
| Livello di evidenza | L5 (L4 per l'ipertricosi, rango 2) |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: almeno 20) |
| Numero di autorizzazioni | almeno 20 |
| Decisione raccomandata | Hold |

---

## Perché questa predizione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Finasteride (traduzione non ufficiale): «Lo sviluppo e l'ingrossamento della ghiandola prostatica dipendono dal potente androgeno 5α-diidrotestosterone (DHT). La 5α-reduttasi di tipo II metabolizza il testosterone in DHT nella ghiandola prostatica, nel fegato e nella cute. […] Finasteride è un inibitore competitivo e specifico della 5α-reduttasi di tipo II, con la quale forma lentamente un complesso enzimatico stabile.» Testo originale in inglese: "The development and enlargement of the prostate gland is dependent on the potent androgen, 5α-dihydrotestosterone (DHT). Type II 5α-reductase metabolizes testosterone to DHT in the prostate gland, liver and skin. […] Finasteride is a competitive and specific inhibitor of Type II 5α-reductase with which it slowly forms a stable enzyme complex." ([DailyMed: Proscar (finasteride) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f988153-fc74-4ca4-b29a-111f750c4a4b), versione del 2026-03-18; consultato il 2026-11-19). In base alle conoscenze generali, finasteride inibisce la 5-alfa-reduttasi di tipo II e riduce i livelli di diidrotestosterone (DHT). Questo meccanismo è alla base della sua efficacia nell'iperplasia prostatica benigna e nell'alopecia androgenetica.

Per la **sindrome di Ambras** (rango 1) il legame meccanicistico è debole: si tratta di una condizione congenita legata a riarrangiamenti cromosomici che alterano la regolazione di TRPS1, non primariamente guidata dagli androgeni. L'alto punteggio (0,9999) deriva dal modello TxGNN (deep learning) e può riflettere somiglianze apprese dal modello tra malattie correlate, non evidenza biologica.

Per l'**ipertricosi** (rango 2) il collegamento è anch'esso limitato. L'ipertricosi riguarda aree non androgeno-dipendenti, mentre finasteride agisce su condizioni androgeno-dipendenti come l'alopecia androgenetica e, in parte, l'irsutismo. L'unico punto di contatto è la sovrapposizione con l'irsutismo. Le altre predizioni (malformazioni odontali/parodontali, sindrome di Dandy-Walker, anomalie genetiche isolate del fusto del capello, tricomegalia familiare isolata) non mostrano un meccanismo plausibile e i loro punteggi possono riflettere somiglianze apprese dal modello TxGNN (deep learning) tra malattie correlate, non evidenza biologica. Per la sindrome di Dandy-Walker si aggiungono possibili preoccupazioni di sicurezza, poiché gli antiandrogeni influenzano lo sviluppo.

---

## Evidenze da studi clinici

Al momento non risultano studi clinici correlati registrati.

---

## Evidenze dalla letteratura

Pubblicazioni associate all'ipertricosi (rango 2):

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [12223963](https://pubmed.ncbi.nlm.nih.gov/12223963/) | 2002 | Revisione | Ann Dermatol Venereol | Distingue ipertricosi (aree non androgeno-dipendenti, spesso iatrogena o metabolica) da irsutismo; non richiede monitoraggio ormonale |
| [10330884](https://pubmed.ncbi.nlm.nih.gov/10330884/) | 1999 | Revisione | Ther Umsch | Panoramica dei trattamenti per alopecia androgenetica e irsutismo |
| [12942187](https://pubmed.ncbi.nlm.nih.gov/12942187/) | 2003 | Revisione | Hautarzt | Finasteride per la calvizie maschile; laser per ipertricosi e irsutismo |
| [12444520](https://pubmed.ncbi.nlm.nih.gov/12444520/) | 2002 | Altro (strumento diagnostico) | Hautarzt | Descrizione di TrichoScan per l'analisi digitale dei capelli |

Si tratta di articoli narrativi di contesto: nessuno fornisce evidenza diretta dell'efficacia di finasteride nell'ipertricosi.

---

## Informazioni sul mercato italiano

Il testo delle indicazioni approvate e la forma farmaceutica non sono disponibili.

<!-- review:begin it-lic-20261106-finasteride-1 -->

> **Correzione di verifica (2026-11-06)**: Testo originale: «Tutte le 20 autorizzazioni risultano cancellate; non ve ne sono di valide. Il testo delle indicazioni approvate e la forma farmaceutica non sono disponibili.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-finasteride-1 -->

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 038791024 | FINASTERIDE\*15 cpr rivestite 5 mg | TEVA ITALIA Srl | Autorizzata |
| 028308017 | PROSCAR\*15 cpr rivestite 5 mg | ORGANON ITALIA Srl | Autorizzata |
| 038413011 | FINESTAR\*15 cpr rivestite 5 mg | EBERLIFE FARMACEUTICI SpA | Autorizzata |
| 038412021 | FINASTERIDE\*30 cpr rivestite 5 mg | IPSO PHARMA Srl | Autorizzata |
| 051542013 | PROSCAR\*15 cpr rivestite 5 mg | BB FARMA Srl | Autorizzata |
| 038415028 | FINASTERIDE\*30 cpr rivestite 5 mg | DOC GENERICI Srl | Autorizzata |
| 039905029 | FINASTERIDE\*30 cpr rivestite 5 mg | AUROBINDO PHARMA ITALIA Srl | Autorizzata |
| 043495124 | FINASTERIDE\*30 cpr rivestite 5 mg | TOWA PHARMACEUTICAL SpA | Autorizzata |
| 039905017 | FINASTERIDE\*15 cpr rivestite 5 mg | AUROBINDO PHARMA ITALIA Srl | Autorizzata |
| 038443014 | STECUR\*15 cpr rivestite 5 mg | GENETIC SpA | Autorizzata |
| 039485026 | FINASTERIDE\*30 cpr rivestite 5 mg | MYLAN SpA | Autorizzata |
| 039680018 | FINASTERIDE\*15 cpr rivestite 5 mg | ALMUS Srl | Autorizzata |
| 037837022 | FINASTERIDE\*15 cpr rivestite 5 mg | EG SpA | Autorizzata |
| 051165013 | PROSCAR\*15 cpr rivestite 5 mg | GMM FARMA Srl | Autorizzata |
| 039485014 | FINASTERIDE\*15 cpr rivestite 5 mg | MYLAN SpA | Autorizzata |
| 038414013 | FINASTERIDE\*15 cpr rivestite 5 mg | ABC FARMACEUTICI SpA | Autorizzata |
| 043495098 | FINASTERIDE\*15 cpr rivestite 5 mg | TOWA PHARMACEUTICAL SpA | Autorizzata |
| 050528013 | PROSCAR\*15 cpr rivestite 5 mg | FARMED Srl | Autorizzata |
| 038791051 | FINASTERIDE\*30 cpr rivestite 5 mg | TEVA ITALIA Srl | Autorizzata |
| 039681010 | TERIP\*15 cpr rivestite 5 mg | PHARMACARE Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.
I dati contengono solo una parte delle autorizzazioni; l'elenco può essere incompleto.

<!-- licenses:end -->

---

## Considerazioni di sicurezza

- **Controindicazioni (dal grafo di conoscenza, non dal foglietto illustrativo)**: malattia epatica, malattia della colecisti.
- **Interazioni farmacologiche**: sono state identificate 100 possibili interazioni, ma per quelle esaminate il livello di gravità è sconosciuto. Tra i farmaci coinvolti: calcitriolo, doxiciclina, clotrimazolo, dolasetron, dicicloverina, clorexidina, famotidina, acido acetilsalicilico, amoxicillina, bupropione, pantoprazolo, glimepiride, mesalazina, acarbosio, morfina, metformina, omeprazolo, sucralfato, palonosetrone, rosiglitazone.

Per avvertenze e controindicazioni ufficiali, consultare il foglietto illustrativo.

---

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
Le predizioni hanno punteggi TxGNN molto alti, ma derivano dal modello TxGNN (deep learning) e possono riflettere somiglianze apprese tra malattie correlate, non evidenza biologica: nessuno studio clinico, letteratura solo di contesto, meccanismo poco plausibile (ipertricosi non androgeno-dipendente). Il farmaco è commercializzato in Italia (numero e stato aggiornati delle autorizzazioni nella panoramica rapida e nella tabella delle informazioni sul mercato). Per l'ipertricosi (rango 2) può essere considerata al più una domanda di ricerca (L4).

<!-- review:begin it-lic-20261201p-finasteride-1 -->

> **Correzione di verifica (2026-12-01)**: Testo originale: «Il farmaco è commercializzato in Italia, con 20 autorizzazioni valide.» Rimossi i numeri e gli stati fissi delle autorizzazioni (verifica del 2026-12-01), perché cambiano con i dati AIFA aggiornati ogni settimana; i numeri e lo stato aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261201p-finasteride-1 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione da DrugBank
- Avvertenze e controindicazioni dal foglietto illustrativo AIFA (lacuna bloccante per lo screening di sicurezza)
- Evidenza preclinica o clinica diretta sull'efficacia di finasteride nell'ipertricosi, o nella sottopopolazione con componente androgeno-dipendente (irsutismo)
- Valutazione del livello di gravità delle interazioni farmacologiche
- Verifica della situazione regolatoria in Italia

<!-- review:begin it-lic-20261106-finasteride-2 -->

> **Correzione di verifica (2026-11-06)**: Testo originale: «Verifica della situazione regolatoria in Italia, dato che tutte le autorizzazioni sono cancellate» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-finasteride-2 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-06 | Rimosso: «Tutte le 20 autorizzazioni risultano cancellate; non ve ne sono di valide» | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-06 | Rimosso: «dato che tutte le autorizzazioni sono cancellate» | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Proscar (finasteride) prescribing information, Organon LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6f988153-fc74-4ca4-b29a-111f750c4a4b) |
| 2026-12-01 | „Il farmaco è commercializzato in Italia, con 20 autorizzazioni valide.“ → „Il farmaco è commercializzato in Italia (numero e stato aggiornati delle autorizzazioni ne…“ | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

