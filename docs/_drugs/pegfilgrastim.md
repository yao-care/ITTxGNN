---
layout: default
title: Pegfilgrastim
parent: Solo previsione del modello (L5)
nav_order: 343
evidence_level: L5
indication_count: 2
last_modified_at: 2026-11-24
description: "Pegfilgrastim: nuova indicazione prevista, Retinopatia diabetica non proliferante grave (livello di evidenza L5). Indicazione originale: Non disponibile nei dati compilati (i testi delle indicazioni …"
monitor_inn: "PEGFILGRASTIM"
predicted_indications: ["severe nonproliferative diabetic retinopathy", "diabetic retinopathy"]
---

# Pegfilgrastim
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **2** 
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

## Pegfilgrastim: dalla neutropenia da chemioterapia alla retinopatia diabetica non proliferante grave
{: .text-alpha }

## Riepilogo in una frase

Pegfilgrastim è un analogo PEGilato del G-CSF, che stimola la produzione di neutrofili; nei dati compilati per questo report non risulta un'indicazione approvata in forma testuale. Il modello TxGNN prevede un possibile effetto nella **retinopatia diabetica non proliferante grave**, ma al momento non ci sono **né studi clinici né pubblicazioni** a supporto: la previsione resta puramente computazionale.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non disponibile nei dati compilati (i testi delle indicazioni delle autorizzazioni AIFA sono vuoti) |
| Nuova indicazione prevista | Retinopatia diabetica non proliferante grave |
| Punteggio di predizione TxGNN | 0,9989 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 5 su 5) |
| Numero di autorizzazioni | 5 (valide: 5) |
| Decisione raccomandata | Hold |

## Perché questa previsione potrebbe essere ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Pegfilgrastim (traduzione non ufficiale): «I medicinali a base di pegfilgrastim sono fattori stimolanti le colonie che agiscono sulle cellule ematopoietiche legandosi a specifici recettori della superficie cellulare, stimolando in tal modo la proliferazione, il differenziamento, l'orientamento differenziativo e l'attivazione funzionale delle cellule mature.» Testo originale in inglese: "Pegfilgrastim products are colony-stimulating factor that acts on hematopoietic cells by binding to specific cell surface receptors, thereby stimulating proliferation, differentiation, commitment, and end cell functional activation." ([DailyMed: Armlupeg (pegfilgrastim-unne) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c48fe1a7-63d7-4dce-bb53-a913cb0ade83), versione del 2026-10-29; consultato il 2026-11-19). Sulla base delle conoscenze generali, pegfilgrastim appartiene alla classe dei fattori di crescita granulocitari (G-CSF) a lunga durata d'azione e stimola la produzione di neutrofili. Il legame meccanicistico con la retinopatia diabetica non è verificabile con i dati disponibili.

In via puramente ipotetica, il G-CSF può mobilizzare dal midollo osseo le cellule progenitrici endoteliali, con un possibile ruolo nella riparazione del microcircolo retinico. Tuttavia, gli effetti pro-infiammatori e pro-angiogenici del G-CSF potrebbero al contrario peggiorare una malattia retinica neovascolare. Nessuna delle due ipotesi è supportata da evidenze nei dati compilati.

La seconda indicazione prevista, la **retinopatia diabetica** (punteggio 0,9973), è una categoria più ampia che include la prima e non fornisce evidenze indipendenti.

## Evidenza dagli studi clinici

Al momento non risultano studi clinici correlati registrati.

## Evidenza dalla letteratura

Al momento non è disponibile letteratura correlata.

<!-- review:begin it-lic-20261106-pegfilgrastim-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Tutte le autorizzazioni elencate risultano cancellate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-pegfilgrastim-1 -->

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 047090016 | PELGRAZ\*1 siringa SC 6 mg 0,6 ml con copriago + 1 tampone alcol | ACCORD HEALTHCARE SLU | Autorizzata |
| 047364017 | ZIEXTENZO\*1 siringa SC 6 mg 0,6 ml | SANDOZ GMBH | Autorizzata |
| 047401029 | FULPHILA\*1 siringa SC 6 mg 0,6 ml con cappuccio dell'ago | BIOSIMILAR COLLABORAT.IREL.LTD | Autorizzata |
| 047090028 | PELGRAZ\*1 iniettore preriemp SC 6 mg 0,6 ml + 1 tampone imbevuto di alcol | ACCORD HEALTHCARE SLU | Autorizzata |
| 035716036 | NEULASTA\*1 siringa SC 6 mg 0,6 ml con protezione ago | AMGEN EUROPE B.V. | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

- **Interazioni farmacologiche**: sono state identificate 100 interazioni (fonte DDInter). Quelle elencate di seguito sono di livello moderato:
  - Chemioterapici e antineoplastici: paclitaxel, mercaptopurina, trimetrexato, azacitidina, altretamina, triossido di arsenico, asparaginasi (E. coli)
  - Inibitori di chinasi e altri target: abemaciclib, acalabrutinib, avapritinib
  - Anticorpi e immunomodulatori: alemtuzumab, aldesleukina, belantamab mafodotin, levamisolo, pegvaliasi
  - Radiofarmaci e anticorpi radiomarcati: iobenguano (I-131), fludesossiglucosio (18F), ibritumomab tiuxetan, tositumomab, tositumomab (I-131)

Per avvertenze e controindicazioni si rimanda al foglio illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione si basa unicamente su un punteggio computazionale elevato, senza studi clinici, letteratura o dati meccanicistici a supporto. Esiste inoltre un rischio biologico plausibile (effetti pro-angiogenici e pro-infiammatori in una patologia retinica neovascolare).

<!-- review:begin it-lic-20261106-pegfilgrastim-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Esiste inoltre un rischio biologico plausibile (effetti pro-angiogenici e pro-infiammatori in una patologia retinica neovascolare) e tutte le autorizzazioni italiane risultano cancellate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-pegfilgrastim-2 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (MOA), ad esempio tramite DrugBank
- Avvertenze e controindicazioni dal foglio illustrativo AIFA (lacuna bloccante per lo screening di sicurezza)
- Revisione sistematica della letteratura su G-CSF/pegfilgrastim e retinopatia diabetica, inclusi dati preclinici
- Valutazione della compatibilità delle vie di somministrazione (la somministrazione sistemica sottocutanea rispetto alla somministrazione oculare)
- Chiarimento dell'attuale disponibilità commerciale in Italia (prodotti oggi cancellati)

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Tutte le autorizzazioni elencate risultano cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «e tutte le autorizzazioni italiane risultano cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Armlupeg (pegfilgrastim-unne) prescribing information, Lupin Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c48fe1a7-63d7-4dce-bb53-a913cb0ade83) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

