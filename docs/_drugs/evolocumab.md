---
layout: default
title: Evolocumab
parent: Solo previsione del modello (L5)
nav_order: 186
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
monitor_inn: "EVOLOCUMAB"
predicted_indications: ["symptomatic form of hemophilia in female carriers", "familial apolipoprotein C-II deficiency", "thrombocytopenic purpura", "factor XI deficiency", "hemophilia A with vascular abnormality", "disease of catalytic activity"]
description: "Evolocumab: nuova indicazione prevista, Forma sintomatica di emofilia nelle portatrici (symptomatic form of hemophilia in female carriers) (livello di evidenza L5). Indicazione originale: Non riporta…"
---

# Evolocumab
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

## Evolocumab: Forma sintomatica di emofilia nelle portatrici (symptomatic form of hemophilia in female carriers)
{: .text-alpha }

## Sintesi in una frase

Evolocumab è un anticorpo monoclonale che inibisce PCSK9, originariamente utilizzato per l'ipercolesterolemia familiare omozigote e per la dislipidemia sindromica.
Il modello TxGNN predice una possibile efficacia per la **forma sintomatica di emofilia nelle portatrici**, ma al momento **non risultano né studi clinici né pubblicazioni** a supporto di questa direzione: si tratta di una previsione esclusivamente computazionale.

---

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Forma sintomatica di emofilia nelle portatrici (symptomatic form of hemophilia in female carriers) |
| Punteggio di predizione TxGNN | 0.9982 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

---

## Perché questa previsione potrebbe (o non potrebbe) essere ragionevole?

Evolocumab inibisce PCSK9 (proproteina convertasi subtilisina/kexina di tipo 9), aumentando la disponibilità dei recettori delle LDL sugli epatociti e riducendo il colesterolo LDL. Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Evolocumab (traduzione non ufficiale): «Evolocumab è un anticorpo monoclonale umano IgG2 diretto contro la proproteina convertasi subtilisina/kexina di tipo 9 (PCSK9) umana. La PCSK9 si lega al recettore delle lipoproteine a bassa densità (LDLR) sulla superficie degli epatociti, promuovendo la degradazione dell'LDLR all'interno del fegato.» Testo originale in inglese: "Evolocumab is a human monoclonal IgG2 directed against human proprotein convertase subtilisin kexin type 9 (PCSK9). PCSK9 binds to the low-density lipoprotein receptor (LDLR) on the surface of hepatocytes to promote LDLR degradation within the liver." ([DailyMed: Repatha (evolocumab) prescribing information, Amgen USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cd61e902-166d-4aa6-9f3c-a18c1008d07e), versione del 2026-10-12; consultato il 2026-11-19).

Il legame con la nuova indicazione non è però supportato. I sintomi emorragici nelle portatrici di emofilia derivano da una ridotta attività del fattore VIII o IX (malattia legata all'X), una via della coagulazione non correlata a PCSK9 o al metabolismo lipidico. L'elevato punteggio TxGNN (0,9982) è una previsione del modello TxGNN (apprendimento profondo), non sostenuta da razionale biologico, studi o pubblicazioni.

Altre previsioni nella lista (fattore XI, porpora trombocitopenica, emofilia A con anomalia vascolare, deficit di apoC-II, "malattia dell'attività catalitica") presentano anch'esse evidenza di livello L5. Tra queste, il deficit familiare di apolipoproteina C-II è la più plausibile dal punto di vista biologico, essendo nell'ambito del metabolismo lipidico. Tuttavia evolocumab riduce il colesterolo LDL e ha effetti solo modesti sui trigliceridi, quindi non affronta il difetto primario. Approcci mirati ai trigliceridi (ad es. inibitori di APOC3 o ANGPTL3) sono più appropriati.

---

## Evidenza dagli studi clinici

Al momento non risultano studi clinici correlati registrati.

---

## Evidenza dalla letteratura

Al momento non è disponibile letteratura correlata.

<!-- review:begin it-lic-20261106-evolocumab-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Entrambe le autorizzazioni risultano cancellate; non vi sono autorizzazioni valide.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-evolocumab-1 -->

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 044317028 | REPATHA\*1 penna SC 140 mg 1 ml sureclick | AMGEN EUROPE B.V. | Autorizzata |
| 044317030 | REPATHA\*2 penne SC 140 mg 1 ml sureclick | AMGEN EUROPE B.V. | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

- **Interazioni farmacologiche**: nei dati compilati compare solo l'interazione farmacologica con il bersaglio PCSK9 (relazione ligando-bersaglio, non un'interazione clinica tra farmaci). Non sono riportati livelli di gravità.

Per avvertenze e controindicazioni si rimanda al foglio illustrativo.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione ha un punteggio elevato ma evidenza solo di livello L5: nessuno studio clinico, nessuna pubblicazione e nessun legame meccanicistico plausibile tra l'inibizione di PCSK9 e la coagulazione legata ai fattori VIII/IX.

<!-- review:begin it-lic-20261106-evolocumab-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione ha un punteggio elevato ma evidenza solo di livello L5: nessuno studio clinico, nessuna pubblicazione e nessun legame meccanicistico plausibile tra l'inibizione di PCSK9 e la coagulazione legata ai fattori VIII/IX. Inoltre, le autorizzazioni italiane risultano tutte cancellate e mancano i dati di sicurezza dal foglio illustrativo, un gap bloccante per lo screening di sicurezza.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-evolocumab-2 -->

**Per procedere sono necessari:**
- Scaricare e analizzare il foglio illustrativo AIFA per avvertenze e controindicazioni (gap bloccante)
- Completare i dati sul meccanismo d'azione (DrugBank)
- Una rivalutazione biologica che chiarisca se esista un qualsiasi razionale per l'emofilia nelle portatrici
- Valutare candidati alternativi con maggiore plausibilità (in particolare il deficit di apoC-II), tenendo presente che servirebbero comunque dati clinici
- Chiarire la situazione regolatoria in Italia (motivo e data della cancellazione, eventuali altre confezioni di Repatha in commercio)

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Entrambe le autorizzazioni risultano cancellate; non vi sono autorizzazioni valide» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Inoltre, le autorizzazioni italiane risultano tutte cancellate e mancano i dati di sicurezza dal foglio illustrativo, un gap bloccante per l» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Repatha (evolocumab) prescribing information, Amgen USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cd61e902-166d-4aa6-9f3c-a18c1008d07e) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

