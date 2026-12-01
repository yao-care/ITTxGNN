---
layout: default
title: Lenograstim
parent: Solo previsione del modello (L5)
nav_order: 260
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Lenograstim: nuova indicazione prevista, Disturbo primario del rilascio piastrinico (livello di evidenza L5). Indicazione originale: Non disponibile nei dati compilati (testo dell'indicazione assente…"
monitor_inn: "LENOGRASTIM"
predicted_indications: ["primary release disorder of platelets", "Glanzmann thrombasthenia", "pseudo-von Willebrand disease", "severe nonproliferative diabetic retinopathy"]
---

# Lenograstim
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **4** 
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

## Lenograstim: Dal trattamento della neutropenia al disturbo primario del rilascio piastrinico
{: .text-alpha }

## Sintesi in una frase

Lenograstim è un fattore di crescita ricombinante umano dei granulociti (G-CSF) che agisce sulla linea granulocitaria; i dati compilati per questo report non riportano un'indicazione approvata, perché il testo dell'indicazione è vuoto nell'unica autorizzazione AIFA, ormai cancellata.
Il modello TxGNN lo associa al **disturbo primario del rilascio piastrinico** con un punteggio molto alto, ma **non esistono studi clinici né pubblicazioni** a supporto di questa previsione.

<!-- review:begin it-lic-20261106-lenograstim-1 -->

> **Nota di verifica (2026-11-17)**: Una correzione precedente (2026-11-06) aveva rimosso questa frase perché in quel momento l'elenco AIFA delle confezioni autorizzate riportava l'autorizzazione come valida. Al 2026-11-17 la confezione non figura più nell'elenco AIFA delle confezioni autorizzate (né in altri elenchi AIFA consultati): la frase è quindi corretta ed è stata ripristinata. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lenograstim-1 -->

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non disponibile nei dati compilati (testo dell'indicazione assente nell'autorizzazione AIFA) |
| Nuova indicazione prevista | Disturbo primario del rilascio piastrinico |
| Punteggio di previsione TxGNN | 0,9991 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | Non in commercio (autorizzazioni non più valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 0) |
| Decisione raccomandata | Hold |

## Perché questa previsione potrebbe essere ragionevole?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Lenograstim è (traduzione non ufficiale): «Agonista del recettore del fattore stimolante le colonie granulocitarie». Testo originale in inglese: "Granulocyte colony stimulating factor receptor agonist" ([ChEMBL CHEMBL2109128 (lenograstim): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2109128), CC BY-SA 3.0; consultato il 2026-11-19). Lenograstim è un G-CSF ricombinante umano che agisce sulla linea granulocitaria tramite il recettore del G-CSF.

I disturbi del rilascio piastrinico (difetti dei granuli di deposito o della secrezione) sono difetti qualitativi della funzione piastrinica. Non è stabilito alcun legame meccanicistico diretto con la via di segnalazione del G-CSF. L'alto punteggio TxGNN (0,9991) deriva dal modello TxGNN (deep learning) e può riflettere somiglianze apprese dal modello tra malattie correlate, non evidenze biologiche o cliniche.

Altre previsioni del modello, tutte con livello di evidenza L5 e raccomandazione Hold:

| Indicazione prevista | Punteggio TxGNN | Considerazione meccanicistica |
|------|------|------|
| Trombastenia di Glanzmann | 0,9989 | Il difetto riguarda il recettore integrinico αIIbβ3 (GPIIb/IIIa); il G-CSF non agisce su questa via. Un ruolo di supporto nel trapianto di cellule staminali è solo speculativo. |
| Pseudo-malattia di von Willebrand | 0,9988 | Dovuta a una mutazione con guadagno di funzione di GPIbα; nessuna azione nota del G-CSF su GPIb-IX-V o sul VWF. |
| Retinopatia diabetica non proliferativa grave | 0,9961 | Link teorico tramite la mobilizzazione di progenitori endoteliali dal midollo osseo, ma il G-CSF potrebbe favorire infiammazione e neovascolarizzazione retinica, con possibili problemi di sicurezza. |

## Evidenze dagli studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

Attualmente non è disponibile letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 029059096 | MYELOSTIM 34\*1 flaconcino polv EV SC 34 milioni UI/ml + 1 siringa solv preriempita + 2 ag… | ITALFARMACO SpA | Non più autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.
«Non più autorizzata»: la confezione non figura più nell'elenco AIFA delle confezioni autorizzate.

<!-- licenses:end -->

Titolare: ITALFARMACO SpA. Lo stato dell'autorizzazione è **cancellato**: non risultano autorizzazioni valide in Italia.

<!-- review:begin it-lic-20261106-lenograstim-2 -->

> **Nota di verifica (2026-11-17)**: Una correzione precedente (2026-11-06) aveva rimosso questa frase perché in quel momento l'elenco AIFA delle confezioni autorizzate riportava l'autorizzazione come valida. Al 2026-11-17 la confezione non figura più nell'elenco AIFA delle confezioni autorizzate (né in altri elenchi AIFA consultati): la frase è quindi corretta ed è stata ripristinata. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lenograstim-2 -->

## Considerazioni sulla sicurezza

Per le informazioni di sicurezza si rimanda al foglio illustrativo. Non sono state trovate interazioni farmacologiche nei dati compilati.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione si basa solo sul modello (L5), senza studi clinici né letteratura. Il meccanismo del G-CSF non è collegato in modo plausibile ai difetti qualitativi delle piastrine. L'unica autorizzazione italiana è cancellata e mancano i dati di sicurezza.

<!-- review:begin it-lic-20261106-lenograstim-3 -->

> **Nota di verifica (2026-11-17)**: Una correzione precedente (2026-11-06) aveva rimosso questa frase perché in quel momento l'elenco AIFA delle confezioni autorizzate riportava l'autorizzazione come valida. Al 2026-11-17 la confezione non figura più nell'elenco AIFA delle confezioni autorizzate (né in altri elenchi AIFA consultati): la frase è quindi corretta ed è stata ripristinata. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lenograstim-3 -->

**Per procedere sono necessari:**
- Foglio illustrativo AIFA con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- Dati sul meccanismo d'azione (ad esempio da DrugBank)
- Indicazione originale approvata
- Ricerca sistematica di studi clinici e letteratura sulle indicazioni previste
- Valutazione di compatibilità delle vie di somministrazione
- Per la retinopatia diabetica, una valutazione specifica del rischio di neovascolarizzazione e infiammazione retinica

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-17 | Frase ripristinata: l'autorizzazione non è più presente nell'elenco AIFA (2026-11-17) | Nota aggiunta (rivisto il 2026-11-17; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-17 | Frase ripristinata: l'autorizzazione non è più presente nell'elenco AIFA (2026-11-17) | Nota aggiunta (rivisto il 2026-11-17; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-17 | Frase ripristinata: l'autorizzazione non è più presente nell'elenco AIFA (2026-11-17) | Nota aggiunta (rivisto il 2026-11-17; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL2109128 (lenograstim): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL2109128) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

