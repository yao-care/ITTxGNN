---
layout: default
title: Cianocobalamina
parent: Solo previsione del modello (L5)
nav_order: 121
evidence_level: L5
indication_count: 1
drugbank_id: DB00115
monitor_inn: "Cyanocobalamin"
predicted_indications: ["biotin metabolic disease"]
last_modified_at: 2026-12-22
description: "Cianocobalamina: nuova indicazione prevista, Malattia del metabolismo della biotina (biotin metabolic disease) (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Cianocobalamina
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **1** 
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

## Cianocobalamina: Malattia del metabolismo della biotina (biotin metabolic disease)
{: .text-alpha }

## Sintesi in una frase

La cianocobalamina è una forma di vitamina B12, e il modello TxGNN la propone per la **malattia del metabolismo della biotina (biotin metabolic disease)**. Tra i dati raccolti per questo report non risultano studi clinici, e l'unica pubblicazione disponibile non studia direttamente questa malattia. La previsione resta quindi un'ipotesi non verificata.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Malattia del metabolismo della biotina (biotin metabolic disease) |
| Punteggio di previsione TxGNN | 0.9960 |
| Livello di evidenza | L5 (solo previsione del modello) |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold (sospendere) |

## Perché questa previsione è plausibile?

Secondo la sezione «Clinical Pharmacology» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Cianocobalamina (traduzione non ufficiale): «FARMACOLOGIA CLINICA La vitamina B12 è essenziale per la crescita, la riproduzione cellulare, l'ematopoiesi e la sintesi delle nucleoproteine e della mielina.» Testo originale in inglese: "CLINICAL PHAMRACOLOGY Vitamin B12 is essential to growth, cell reproduction, hematopoiesis, and nucleoprotein and myelin synthesis." ([DailyMed: cyanocobalamin prescribing information, SOLA Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e559c6c8-2973-77fb-e053-2995a90af43d), versione del 2025-12-08; consultato il 2026-12-22). In base alle conoscenze biochimiche generali, la cianocobalamina viene convertita nei cofattori di due enzimi, la metionina sintasi e la metilmalonil-CoA mutasi.

La biotina è invece il cofattore delle carbossilasi, tra cui la propionil-CoA carbossilasi. Questo enzima agisce subito a monte della metilmalonil-CoA mutasi nel metabolismo del propionato. Il collegamento tra cianocobalamina e biotina è quindi debole e indiretto.

Condividere una via metabolica non significa che la vitamina B12 possa correggere un difetto legato alla biotina, come il deficit di biotinidasi o di olocarbossilasi sintetasi. Per questi difetti il trattamento consolidato è la supplementazione di biotina. Il punteggio elevato potrebbe riflettere la vicinanza tra le vitamine del gruppo B e il metabolismo dei cofattori, più che un effetto terapeutico. Questa è un'interpretazione che i dati disponibili non permettono di verificare.

## Evidenze da studi clinici

Al momento non risultano studi clinici registrati correlati.

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [1368195](https://pubmed.ncbi.nlm.nih.gov/1368195/) | 1992 | Revisione | Journal of Chemical Technology and Biotechnology | Tratta la produzione di vitamine, coenzimi e sostanze correlate mediante sintesi chimica, fermentazione o bioconversione. È un lavoro di biotecnologia e non valuta la cianocobalamina nella malattia del metabolismo della biotina. |

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 003785033 | DOBETIN\*5 fiale SC IM 1.000 mcg 1 ml | ANGELINI SpA | Autorizzata |
| 003785058 | DOBETIN\*orale gtt 15 ml 20 mcg/ml | ANGELINI SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

Il farmaco è in commercio in Italia. I prodotti registrati nei dati raccolti (DOBETIN, ANGELINI SpA) comprendono fiale per uso sottocutaneo o intramuscolare e gocce orali.

## Considerazioni sulla sicurezza

Per le informazioni sulla sicurezza, consultare il foglio illustrativo.

## Conclusioni e prossimi passi

**Decisione: Hold (sospendere)**

**Motivazione:**
La previsione si basa solo sul modello: non ci sono studi clinici né pubblicazioni che studino direttamente la malattia. Il razionale meccanicistico è debole e il trattamento consolidato dei difetti del metabolismo della biotina è la biotina stessa.

**Per procedere sono necessari:**
- Scaricare e analizzare il foglio illustrativo AIFA per avvertenze e controindicazioni. Senza questi dati non si può avviare la valutazione di sicurezza.
- Recuperare i dati sul meccanismo d'azione, per esempio da DrugBank.
- Condurre una ricerca bibliografica mirata sulla cianocobalamina nei disturbi del metabolismo della biotina.
- Individuare un razionale biologico o dati preclinici che mostrino un possibile beneficio, prima di considerare qualsiasi studio nei pazienti.
- Non considerare la cianocobalamina un sostituto della biotina in questi pazienti.

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale); le predizioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-12-22 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: cyanocobalamin prescribing information, SOLA Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e559c6c8-2973-77fb-e053-2995a90af43d) |
| 2026-12-22 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: cyanocobalamin prescribing information, SOLA Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e559c6c8-2973-77fb-e053-2995a90af43d) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

