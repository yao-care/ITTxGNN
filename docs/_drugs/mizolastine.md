---
layout: default
title: Mizolastine
parent: Solo previsione del modello (L5)
nav_order: 306
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Mizolastine"
predicted_indications: ["acute intermittent porphyria", "psychogenic movement disorders", "lingual-facial-buccal dyskinesia", "chronic tic disorder", "benign shuddering attacks", "extrapyramidal and movement disease", "primary orthostatic tremor", "tremor-nystagmus-duodenal ulcer syndrome", "benign paroxysmal tonic upgaze of childhood with ataxia", "carbamoyl phosphate synthetase I deficiency disease"]
description: "Mizolastine: nuova indicazione prevista, Porfiria acuta intermittente (acute intermittent porphyria) (livello di evidenza L5). In Italia, confezioni AIFA: 1 (autorizzate: 1)"
---

# Mizolastine
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **10** 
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

## Mizolastine: Porfiria acuta intermittente (acute intermittent porphyria)
{: .text-alpha }

## Sintesi

La mizolastina è un antistaminico H1 di seconda generazione, originariamente impiegato nel trattamento della rinite allergica e della rinite vasomotoria.
Il modello TxGNN prevede che possa essere efficace per la **porfiria acuta intermittente**, ma si tratta di una previsione esclusivamente computazionale: ad oggi **non risultano studi clinici né pubblicazioni** a supporto.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Porfiria acuta intermittente (acute intermittent porphyria) |
| Punteggio di predizione TxGNN | 0.9976 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

## Perché questa previsione potrebbe (o non potrebbe) essere ragionevole?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Mizolastine è (traduzione non ufficiale): «Antagonista del recettore H1 dell'istamina». Testo originale in inglese: "Histamine H1 receptor antagonist" ([ChEMBL CHEMBL94454 (mizolastine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL94454), CC BY-SA 3.0; consultato il 2026-11-19). Dai dati compilati per questo report, la mizolastina è un antagonista del recettore H1 dell'istamina (gene bersaglio HRH1), con efficacia nelle riniti allergiche e vasomotorie.

Sulla base dei dati forniti, **non emerge alcun legame meccanicistico** tra l'antagonismo H1 e la porfiria acuta intermittente, che è un disturbo della biosintesi dell'eme. Il punteggio TxGNN (0,9976) proviene dal modello TxGNN (deep learning) e può riflettere somiglianze apprese dal modello tra malattie correlate, non evidenza biologica. Inoltre, la sicurezza degli antistaminici nei pazienti con porfiria è di per sé un aspetto che richiederebbe una valutazione separata.

Anche le altre indicazioni previste con punteggi simili (disturbi del movimento psicogeni, discinesia linguo-facio-buccale, disturbo da tic cronico, tremore ortostatico primario, deficit di carbamoilfosfato sintetasi I, ecc.) sono tutte di livello L5, senza studi né pubblicazioni, e con ipotesi meccanicistiche deboli o assenti. Per i disturbi del movimento, ad esempio, la scarsa penetrazione cerebrale della mizolastina, antistaminico non sedativo, indebolisce ulteriormente il razionale.

## Evidenza da studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenza dalla letteratura

Attualmente non è disponibile letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 032311211 | ZOLISTAM\*20 cpr 10 mg rilascio modificato | OPELLA HEALTHCARE ITALY Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

- **Interazioni / farmacologia**: l'unica voce riportata è di tipo farmacologico, non una vera interazione farmacologica: la mizolastina si lega al recettore H1 dell'istamina (HRH1, umano). Non sono indicati livelli di gravità.

Per le avvertenze, le controindicazioni e le altre informazioni di sicurezza si rimanda al foglio illustrativo. Va inoltre ricordato che l'uso di antistaminici nella porfiria richiede una valutazione di sicurezza dedicata.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per la porfiria acuta intermittente si basa solo sul punteggio TxGNN (livello di evidenza L5), senza studi clinici, letteratura o un meccanismo plausibile.

<!-- review:begin it-lic-20261106-mizolastine-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione per la porfiria acuta intermittente si basa solo sul punteggio TxGNN (livello di evidenza L5), senza studi clinici, letteratura o un meccanismo plausibile. Inoltre, il farmaco non ha autorizzazioni valide in Italia (l'unica è cancellata) e mancano i dati di sicurezza del foglio illustrativo.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-mizolastine-1 -->

**Per procedere sono necessari:**
- Recupero del foglio illustrativo AIFA (avvertenze e controindicazioni), attualmente una lacuna bloccante per lo screening di sicurezza
- Dati sul meccanismo d'azione (ad es. da DrugBank) per analizzare un possibile legame meccanicistico
- Revisione della sicurezza degli antistaminici nei pazienti con porfiria
- Studi preclinici o revisione della letteratura che giustifichino un legame con la porfiria acuta intermittente
- Valutazione della fattibilità regolatoria e commerciale

<!-- review:begin it-lic-20261106-mizolastine-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Valutazione della fattibilità regolatoria e commerciale, dato che l'autorizzazione italiana è cancellata» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-mizolastine-2 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Inoltre, il farmaco non ha autorizzazioni valide in Italia (l'unica è cancellata) e mancano i dati di sicurezza del foglio illustrativo» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «dato che l'autorizzazione italiana è cancellata» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL94454 (mizolastine): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL94454) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

