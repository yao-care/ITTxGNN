---
layout: default
title: Lipegfilgrastim
parent: Solo previsione del modello (L5)
nav_order: 273
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
description: "Lipegfilgrastim: nuova indicazione prevista, Disturbo primario di rilascio piastrinico (livello di evidenza L5). Indicazione originale: Non disponibile nei dati compilati (il testo dell'indicazione A…"
monitor_inn: "LIPEGFILGRASTIM"
predicted_indications: ["primary release disorder of platelets", "severe nonproliferative diabetic retinopathy", "pseudo-von Willebrand disease", "Glanzmann thrombasthenia", "diabetic retinopathy"]
---

# Lipegfilgrastim
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **5** 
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

## Lipegfilgrastim: dall'uso nella neutropenia al disturbo primario di rilascio piastrinico
{: .text-alpha }

## Sintesi in una frase

Lipegfilgrastim è un analogo pegilato del fattore stimolante le colonie di granulociti (G-CSF), che stimola la proliferazione e la differenziazione della linea neutrofila. Il modello TxGNN lo indica come possibile candidato per il **disturbo primario di rilascio piastrinico**, ma attualmente **non risultano studi clinici né pubblicazioni** a sostegno di questa ipotesi: si tratta di una previsione puramente computazionale.

Nota: i dati compilati per questo report non riportano il testo dell'indicazione approvata in Italia; la descrizione dell'uso originario deriva dalla classe farmacologica del prodotto.

---

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non disponibile nei dati compilati (il testo dell'indicazione AIFA è vuoto) |
| Nuova indicazione prevista | Disturbo primario di rilascio piastrinico |
| Punteggio di previsione TxGNN | 0,9993 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

---

## Perché questa previsione potrebbe essere plausibile?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Lipegfilgrastim è (traduzione non ufficiale): «Agonista del recettore del fattore stimolante le colonie granulocitarie». Testo originale in inglese: "Granulocyte colony stimulating factor receptor agonist" ([ChEMBL CHEMBL4594230 (lipegfilgrastim): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4594230), CC BY-SA 3.0; consultato il 2026-11-19). Lipegfilgrastim appartiene alla classe dei G-CSF pegilati, che agiscono sul recettore del G-CSF delle cellule mieloidi stimolando la proliferazione e la differenziazione dei neutrofili.

Il disturbo primario di rilascio piastrinico è invece un difetto qualitativo della funzione piastrinica (alterata secrezione dei granuli e della segnalazione). **Non esiste un legame meccanicistico noto** tra la segnalazione del recettore del G-CSF e le vie di secrezione piastrinica. L'elevato punteggio TxGNN (0,9993) proviene dal modello TxGNN (deep learning) e può riflettere somiglianze apprese dal modello tra malattie correlate, non evidenza biologica, senza conferma clinica.

### Altre previsioni del modello (tutte di livello L5, decisione Hold)

| Rango | Indicazione prevista | Punteggio TxGNN | Considerazione |
|------|------|------|------|
| 2 | Retinopatia diabetica non proliferante grave | 0,9991 | Possibile ruolo teorico della mobilizzazione di cellule progenitrici nella riparazione vascolare, ma il G-CSF potrebbe favorire neovascolarizzazione o infiammazione retinica; ipotesi speculativa |
| 3 | Pseudo-malattia di von Willebrand | 0,9991 | Difetto di gain-of-function della GPIbα piastrinica; il lipegfilgrastim non ha effetti noti sull'asse GPIb-VWF |
| 4 | Trombastenia di Glanzmann | 0,9991 | Deficit dell'integrina αIIbβ3; l'agonismo sul recettore del G-CSF non corregge il difetto |
| 5 | Retinopatia diabetica | 0,9975 | Come per la forma non proliferante grave, solo ipotesi speculativa |

---

## Evidenze da studi clinici

Attualmente non risultano studi clinici correlati registrati.

---

## Evidenze dalla letteratura

Attualmente non risulta alcuna letteratura correlata.

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 042919011 | LONQUEX\*1 siringa 6 mg 0,6 ml | TEVA B.V. | Autorizzata |
| 042919047 | LONQUEX\*6 flaconcini SC 6 mg 0,6 ml | TEVA B.V. | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

Per le informazioni di sicurezza si rimanda al foglio illustrativo. Nei dati compilati non sono presenti avvertenze, controindicazioni o interazioni farmacologiche documentate.

---

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
Tutte le previsioni poggiano esclusivamente sul punteggio del modello TxGNN, senza studi clinici, pubblicazioni né un razionale meccanicistico plausibile.

<!-- review:begin it-lic-20261106-lipegfilgrastim-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Tutte le previsioni poggiano esclusivamente sul punteggio del modello TxGNN, senza studi clinici, pubblicazioni né un razionale meccanicistico plausibile. Inoltre, in Italia le autorizzazioni disponibili sono entrambe cancellate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lipegfilgrastim-1 -->

**Per procedere sono necessari:**
- Recupero e analisi del foglio illustrativo AIFA (indicazioni, avvertenze e controindicazioni), attualmente mancante e bloccante per la valutazione di sicurezza
- Dati sul meccanismo d'azione da DrugBank per analizzare un eventuale legame meccanicistico
- Studi preclinici o revisioni della letteratura che colleghino la segnalazione del G-CSF alla funzione piastrinica
- Verifica della compatibilità delle vie di somministrazione e chiarimento dello stato regolatorio

<!-- review:begin it-lic-20261106-lipegfilgrastim-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Verifica della compatibilità delle vie di somministrazione e chiarimento dello stato regolatorio (autorizzazioni cancellate)» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lipegfilgrastim-2 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Inoltre, in Italia le autorizzazioni disponibili sono entrambe cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «(autorizzazioni cancellate)» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL4594230 (lipegfilgrastim): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL4594230) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

