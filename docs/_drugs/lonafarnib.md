---
layout: default
title: Lonafarnib
parent: Solo previsione del modello (L5)
nav_order: 276
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "LONAFARNIB"
predicted_indications: ["leprosy"]
description: "Lonafarnib: nuova indicazione prevista, Lebbra (livello di evidenza L5)."
---

# Lonafarnib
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

## Lonafarnib: Dalla indicazione originaria alla lebbra (indicazione prevista)
{: .text-alpha }

## Riepilogo in una frase

Lonafarnib è un inibitore della farnesiltransferasi, commercializzato in Italia con il nome Zokinvy e non sono disponibili indicazioni approvate nei dati compilati.
Il modello TxGNN prevede che possa essere efficace per la **lebbra**, con un punteggio molto alto (0,9914).
Al momento **non risultano studi clinici né pubblicazioni** a sostegno di questa direzione: la previsione si basa solo sul modello.

<!-- review:begin it-lic-20261106-lonafarnib-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Lonafarnib è un inibitore della farnesiltransferasi, commercializzato in Italia con il nome Zokinvy, ma le autorizzazioni risultano attualmente tutte annullate e non sono disponibili indicazioni approvate nei dati compilati.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lonafarnib-1 -->

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originaria | Non disponibile nei dati compilati (il testo dell'indicazione nelle autorizzazioni AIFA è vuoto) |
| Nuova indicazione prevista | Lebbra |
| Punteggio di predizione TxGNN | 0,9914 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

## Perché questa previsione è plausibile?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Lonafarnib (traduzione non ufficiale): «Il lonafarnib inibisce la farnesiltransferasi per prevenire la farnesilazione e il conseguente accumulo di progerina e di proteine simili alla progerina nella membrana nucleare interna.» Testo originale in inglese: "Lonafarnib inhibits farnesyltransferase to prevent farnesylation and subsequent accumulation of progerin and progerin-like proteins in the inner nuclear membrane." ([DailyMed: Zokinvy (lonafarnib) prescribing information, Sentynl Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=97391d0c-943e-4c5a-8423-68e163aa7f50), versione del 2025-07-02; consultato il 2026-11-19). Lonafarnib appartiene alla classe degli inibitori della farnesiltransferasi (FTI), che bloccano la prenilazione di proteine come HRAS e la progerina.

Tra l'indicazione originaria e la lebbra non emerge un legame diretto. Un'ipotesi plausibile, ma non verificata, è che l'interferenza con la prenilazione delle proteine dell'ospite possa modulare la segnalazione cellulare o la risposta immunitaria a *Mycobacterium leprae*. La prenilazione dipende inoltre dalla via del mevalonato, che alcuni patogeni intracellulari sfruttano.

Questo collegamento è **speculativo** e non è supportato da alcuna evidenza clinica o bibliografica recuperata. Il punteggio elevato del modello va quindi interpretato come un segnale da esplorare, non come una prova di efficacia.

## Evidenza clinica

Al momento non risultano studi clinici correlati registrati.

## Evidenza bibliografica

Al momento non risulta alcuna letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 050224017 | ZOKINVY\*30 cps 50 mg flacone | TMC PHARMA (EU) LIMITED | Autorizzata |
| 050224029 | ZOKINVY\*30 cps 75 mg flacone | TMC PHARMA (EU) LIMITED | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

Titolare: TMC Pharma (EU) Limited.

## Citotossicità

Lonafarnib non rientra con certezza tra i farmaci antineoplastici convenzionali sulla base dei dati disponibili, quindi la sezione non viene sviluppata.

## Considerazioni di sicurezza

**Interazioni farmacologiche**: dai dati compilati risultano 100 interazioni segnalate (fonte DDInter). Tra quelle di livello **maggiore** figurano:

- Loperamide
- Aprepitant
- Triamcinolone
- Desametasone
- Budesonide
- Cimetidina
- Claritromicina
- Eliglustat
- Naloxegol

Tra quelle di livello **moderato** figurano idrocortisone, omeprazolo, betametasone, clorpropamide, saxagliptin, empagliflozin, ossandrolone e naldemedina. Molte interazioni riguardano corticosteroidi e farmaci metabolizzati o modulati dal CYP3A, quindi è necessaria particolare cautela nella co-somministrazione.

Per avvertenze e controindicazioni si rimanda al foglio illustrativo.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per la lebbra si basa esclusivamente sul modello (livello L5), senza studi clinici né letteratura. Mancano dati su indicazioni, avvertenze e controindicazioni, per cui non è possibile procedere alla valutazione di sicurezza.

<!-- review:begin it-lic-20261106-lonafarnib-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Inoltre le autorizzazioni italiane sono tutte annullate e mancano dati su indicazioni, avvertenze e controindicazioni, per cui non è possibile procedere alla valutazione di sicurezza.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lonafarnib-2 -->

**Per procedere sono necessari:**
- Recupero e analisi del foglio illustrativo AIFA (avvertenze, controindicazioni, indicazioni approvate)
- Dati dettagliati sul meccanismo d'azione (ad esempio da DrugBank)
- Una ricerca bibliografica e di studi preclinici sul ruolo della prenilazione nella patogenesi della lebbra
- Verifica del motivo dell'annullamento delle autorizzazioni e della disponibilità del farmaco in Italia
- Un piano di gestione delle interazioni farmacologiche maggiori

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «ma le autorizzazioni risultano attualmente tutte annullate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Inoltre le autorizzazioni italiane sono tutte annullate e m» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Zokinvy (lonafarnib) prescribing information, Sentynl Therapeutics, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=97391d0c-943e-4c5a-8423-68e163aa7f50) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

