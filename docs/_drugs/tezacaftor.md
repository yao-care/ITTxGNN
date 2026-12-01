---
layout: default
title: Tezacaftor
parent: Solo previsione del modello (L5)
nav_order: 433
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
description: "Tezacaftor: nuova indicazione prevista, Infezione da HIV (livello di evidenza L5). Indicazione originale: Fibrosi cistica"
monitor_inn: "tezacaftor"
predicted_indications: ["HIV infectious disease", "leprosy", "multiple endocrine neoplasia"]
---

# Tezacaftor
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **3** 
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

## Tezacaftor: Dalla fibrosi cistica all'infezione da HIV
{: .text-alpha }

## Sintesi in una frase

Tezacaftor è un correttore della proteina CFTR, originariamente utilizzato per il trattamento della fibrosi cistica. Il modello TxGNN ne prevede una possibile efficacia per l'**infezione da HIV**, ma attualmente non risultano **né studi clinici né pubblicazioni** a supporto di questa indicazione: si tratta di una previsione puramente computazionale.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Fibrosi cistica |
| Nuova indicazione prevista | Infezione da HIV |
| Punteggio di predizione TxGNN | 0,9924 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 5 su 5) |
| Numero di autorizzazioni | 5 (valide: 5) |
| Decisione raccomandata | Hold |

## Perché questa previsione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per vanzacaftor, tezacaftor, and deutivacaftor (associazione che contiene Tezacaftor) (traduzione non ufficiale): «Vanzacaftor e tezacaftor si legano a siti diversi della proteina CFTR e hanno un effetto additivo nel facilitare il processamento cellulare e il trasporto di forme mutanti selezionate di CFTR (inclusa F508del- CFTR), aumentando la quantità di proteina CFTR portata sulla superficie cellulare rispetto a ciascuna molecola da sola. L'effetto combinato di vanzacaftor, tezacaftor e deutivacaftor consiste in un aumento della quantità e della funzione della CFTR sulla superficie cellulare, con conseguente aumento dell'attività della CFTR, come misurato sia dal trasporto del cloruro mediato da CFTR in vitro sia dal cloruro nel sudore nei pazienti con FC.» Testo originale in inglese: "Vanzacaftor and tezacaftor bind to different sites on the CFTR protein and have an additive effect in facilitating the cellular processing and trafficking of select mutant forms of CFTR (including F508del- CFTR) to increase the amount of CFTR protein delivered to the cell surface compared to either molecule alone. The combined effect of vanzacaftor, tezacaftor and deutivacaftor is increased quantity and function of CFTR at the cell surface, resulting in increased CFTR activity as measured both by CFTR-mediated chloride transport in vitro and by sweat chloride in patients with CF." ([DailyMed: Alyftrek (vanzacaftor, tezacaftor, and deutivacaftor) prescribing information, Vertex Pharmaceuticals Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7e635909-c6fd-4f0d-ae77-cdff03653a20), versione del 2026-08-26; consultato il 2026-11-19). Sulla base delle conoscenze generali, tezacaftor agisce come correttore di CFTR, migliorando il ripiegamento e il trasporto della proteina alla membrana cellulare. Viene utilizzato in associazione con altri modulatori di CFTR (ivacaftor, elexacaftor) nella fibrosi cistica.

Nei dati disponibili non è stato identificato alcun legame meccanicistico tra la correzione di CFTR e la patogenesi o il trattamento dell'HIV. Il punteggio TxGNN (0,9924) è solo una previsione del modello e qualsiasi collegamento biologico resta, allo stato attuale, speculativo.

Il modello ha prodotto anche altre previsioni, anch'esse prive di evidenze di supporto:
- **Lebbra** (punteggio 0,9914)
- **Neoplasia endocrina multipla** (punteggio 0,9906)

## Evidenze da studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

Attualmente non risulta alcuna letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 047307018 | SYMKEVI\*28 cpr rivestite 100 mg + 150 mg | VERTEX PHARMACEUT.IRELAND LTD | Autorizzata |
| 048984037 | KAFTRIO\*28 orale grat 60 mg + 40 mg + 80 mg | VERTEX PHARMACEUT.IRELAND LTD | Autorizzata |
| 048984025 | KAFTRIO\*56 cpr rivestite 37,5 mg + 25 mg + 50 mg | VERTEX PHARMACEUT.IRELAND LTD | Autorizzata |
| 048984013 | KAFTRIO\*56 cpr rivestite 100 mg + 50 mg + 75 mg | VERTEX PHARMACEUT.IRELAND LTD | Autorizzata |
| 048984049 | KAFTRIO\*28 orale grat 75 mg + 50 mg + 100 mg | VERTEX PHARMACEUT.IRELAND LTD | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

Titolare: Vertex Pharmaceuticals (Ireland) Ltd.

<!-- review:begin it-lic-20261106-tezacaftor-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Tutte le autorizzazioni sono attualmente cancellate. Titolare: Vertex Pharmaceuticals (Ireland) Ltd.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-tezacaftor-1 -->

## Considerazioni sulla sicurezza

**Interazioni farmacologiche**: nei dati compilati compare solo l'interazione farmacologica con il bersaglio CFTR, coerente con il meccanismo d'azione noto del farmaco. Non sono state identificate interazioni con altri farmaci.

Per le avvertenze e le controindicazioni si rimanda al foglio illustrativo.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per l'HIV si basa esclusivamente sul punteggio del modello (livello di evidenza L5), senza studi clinici, senza letteratura e senza un razionale meccanicistico dimostrato.

<!-- review:begin it-lic-20261106-tezacaftor-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione per l'HIV si basa esclusivamente sul punteggio del modello (livello di evidenza L5), senza studi clinici, senza letteratura e senza un razionale meccanicistico dimostrato. Inoltre, tutte le autorizzazioni italiane risultano cancellate e mancano i dati di sicurezza del foglio illustrativo.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-tezacaftor-2 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (MOA) e analisi di un possibile legame tra la correzione di CFTR e l'HIV
- Scarico e analisi del foglio illustrativo AIFA (avvertenze e controindicazioni)
- Studi preclinici (in vitro) che valutino l'attività del farmaco contro l'HIV
- Chiarimento dello stato regolatorio e della disponibilità del prodotto in Italia

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Tutte le autorizzazioni sono attualmente cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Inoltre, tutte le autorizzazioni italiane risultano cancellate e mancano i dati di sicurezza del foglio illustrativo» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Alyftrek (vanzacaftor, tezacaftor, and deutivacaftor) prescribing information, Vertex Pharmaceuticals Incorporated](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7e635909-c6fd-4f0d-ae77-cdff03653a20) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

