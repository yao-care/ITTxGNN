---
layout: default
title: Lincomycin
parent: Solo previsione del modello (L5)
nav_order: 271
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "lincomycin"
predicted_indications: ["hyperamylasemia", "polyclonal hyperviscosity syndrome", "congenital analbuminemia"]
description: "Lincomycin: nuova indicazione prevista, Iperamilasemia (hyperamylasemia) (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Lincomycin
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

## Lincomycin: Iperamilasemia (hyperamylasemia)
{: .text-alpha }

## Sintesi in una frase

La lincomicina è un antibiotico lincosamidico, originariamente usato per le infezioni da pneumococco, stafilococco e streptococco.
Il modello TxGNN predice una possibile efficacia per l'**iperamilasemia**, ma questa indicazione si basa solo sulla previsione del modello: ci sono **0 studi clinici** e **0 pubblicazioni** a supporto.

---

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Iperamilasemia (hyperamylasemia) |
| Punteggio di previsione TxGNN | 0.9914 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

---

## Perché questa previsione potrebbe (o non potrebbe) essere ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Lincomycin (traduzione non ufficiale): «Lincomicina inibisce la sintesi proteica batterica legandosi all'RNA 23S della subunità 50S del ribosoma batterico. Lincomicina è prevalentemente batteriostatica in vitro.» Testo originale in inglese: "Lincomycin inhibits bacterial protein synthesis by binding to the 23S RNA of the 50S subunit of the bacterial ribosome. Lincomycin is predominantly bacteriostatic in vitro." ([DailyMed: Lincocin (lincomycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c01906fa-2c73-4c13-9765-2fd06628d263), versione del 2025-03-10; consultato il 2026-11-19). In base alle conoscenze generali, la lincomicina è un antibiotico lincosamidico che inibisce la sintesi proteica batterica legandosi alla subunità ribosomiale 50S. Questo meccanismo è coerente con l'uso nelle infezioni batteriche.

L'iperamilasemia, invece, è un reperto di laboratorio associato a danno pancreatico o delle ghiandole salivari e ad altre cause. Nessun meccanismo antibatterico spiega plausibilmente un suo trattamento. Non emerge quindi alcun legame meccanicistico tra l'indicazione originale e quella prevista.

Va inoltre considerato che alcuni antibiotici sono stati associati a pancreatite come evento avverso, per cui l'associazione potrebbe addirittura avere direzione opposta.

Anche per queste non esiste un legame meccanicistico plausibile né alcuno studio.

---

## Evidenze da studi clinici

Attualmente nessuno studio clinico correlato risulta registrato.

---

## Evidenze dalla letteratura

Attualmente nessuna pubblicazione correlata risulta disponibile.

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 020601098 | LINCOCIN\*1 flaconcino iniett 600 mg 2 ml | PFIZER ITALIA Srl | Autorizzata |
| 020601023 | LINCOCIN\*12 cps 500 mg | PFIZER ITALIA Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

- **Controindicazioni (da grafo di conoscenza, non da scheda tecnica)**: insufficienza epatica, colite da *Clostridium difficile*, enterocolite necrotizzante perinatale, colite, malattie dell'apparato digerente e malattie intestinali.
- **Interazioni farmacologiche**: individuate 21 interazioni.
  - Livello moderato: balsalazide, acido picosolfurico, attapulgite, caolino, eritromicina, etinilestradiolo.
  - Livello non classificato: clotrimazolo, cimetidina, morfina, metformina, omeprazolo, lattulosio, triamcinolone, simvastatina, ranitidina, warfarin, lidocaina, cetirizina, montelukast, salmeterolo.

Per avvertenze e controindicazioni ufficiali, fare riferimento al foglio illustrativo.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione è basata esclusivamente sul modello (livello L5), senza studi clinici né pubblicazioni, e non esiste un legame meccanicistico plausibile con l'iperamilasemia.

<!-- review:begin it-lic-20261106-lincomycin-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione è basata esclusivamente sul modello (livello L5), senza studi clinici né pubblicazioni, e non esiste un legame meccanicistico plausibile con l'iperamilasemia. Inoltre, tutte le autorizzazioni italiane sono cancellate e le controindicazioni a carico dell'apparato digerente suggeriscono cautela.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lincomycin-1 -->

**Per procedere sarebbero necessari:**
- Scheda tecnica AIFA con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- Dati sul meccanismo d'azione da DrugBank
- Studi preclinici o clinici che supportino un legame con l'iperamilasemia
- Valutazione del rischio che la lincomicina causi o peggiori danno pancreatico
- Chiarimento sulla possibilità di rimettere in commercio il prodotto in Italia, data la cancellazione delle autorizzazioni

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Inoltre, tutte le autorizzazioni italiane sono cancellate e le controindicazioni a carico dell'apparato digerente suggeriscono cautela» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Lincocin (lincomycin hydrochloride) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=c01906fa-2c73-4c13-9765-2fd06628d263) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

