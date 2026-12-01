---
layout: default
title: Primidone
parent: Solo previsione del modello (L5)
nav_order: 362
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "PRIMIDONE"
predicted_indications: ["trigeminal nerve neoplasm", "trigeminal neuralgia", "beta-ketothiolase deficiency"]
description: "Primidone: nuova indicazione prevista, Neoplasma del nervo trigemino (trigeminal nerve neoplasm) (livello di evidenza L5). In Italia, confezioni AIFA: 1 (autorizzate: 1)"
---

# Primidone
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

## Primidone: Neoplasma del nervo trigemino (trigeminal nerve neoplasm)
{: .text-alpha }

## Sintesi in una frase

Primidone è un anticonvulsivante utilizzato originariamente nel trattamento dell'epilessia (crisi tonico-cloniche generalizzate, epilessia parziale, sindrome di Lennox-Gastaut). Il modello TxGNN prevede una possibile efficacia nel **neoplasma del nervo trigemino**, ma per questa indicazione **non risulta alcuno studio clinico né alcuna pubblicazione**: la previsione resta puramente computazionale.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Neoplasma del nervo trigemino (trigeminal nerve neoplasm) |
| Punteggio di previsione TxGNN | 0.9999 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

## Perché questa previsione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Primidone (traduzione non ufficiale): «MYSOLINE aumenta le soglie convulsive da elettroshock o da shock chimico o altera i pattern delle crisi negli animali da esperimento. Il meccanismo o i meccanismi dell'azione antiepilettica del primidone non sono noti. Il primidone di per sé possiede attività anticonvulsivante, così come i suoi due metaboliti, il fenobarbital e la feniletilmalonamide (PEMA).» Testo originale in inglese: "MYSOLINE raises electro- or chemoshock seizure thresholds or alters seizure patterns in experimental animals. The mechanism(s) of primidone’s antiepileptic action is not known. Primidone per se has anticonvulsant activity as do its two metabolites, phenobarbital and phenylethylmalonamide (PEMA)." ([DailyMed: Mysoline (primidone) prescribing information, Bausch Health US, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af593171-dabb-4ea3-b44c-89ed457b2c46), versione del 2026-09-10; consultato il 2026-11-19). Primidone è un antiepilettico il cui effetto è legato anche ai metaboliti attivi (fenobarbital e PEMA), e la sua efficacia nell'epilessia è consolidata.

Per il neoplasma del nervo trigemino, tuttavia, i dati compilati **non sostengono un meccanismo biologicamente plausibile**: primidone non ha alcuna nota azione antineoplastica. Il punteggio molto elevato è probabilmente dovuto alla prossimità nella rete di conoscenza con nodi legati al nervo trigemino o alle crisi epilettiche, e non a un'evidenza biologica o clinica.

Tra le altre previsioni di alto rango, quella più coerente con l'indicazione originale è la nevralgia del trigemino (plausibile per estensione di classe degli anticonvulsivanti, ma senza evidenze specifiche per primidone). Va valutata separatamente e non modifica la valutazione del candidato principale.

## Evidenze dagli studi clinici

Attualmente non risultano studi clinici registrati correlati.

## Evidenze dalla letteratura

Attualmente non è disponibile letteratura correlata per il neoplasma del nervo trigemino.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 009340011 | MYSOLINE\*30 cpr 250 mg | SIT LABORATORIO FARMAC. Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

- **Controindicazioni (dal grafo di conoscenza, non dal foglietto illustrativo):** ansia e disturbi nevrotici, disturbo distimico, porfiria (ereditaria e del metabolismo delle porfirine), malattia renale, malattia epatica, malattia della colecisti, trombocitopenia, neutropenia (incluse le forme congenite), agranulocitosi, leucopenia, pancitopenia, anemia (anche macrocitica), abuso/dipendenza da sostanze, sindromi da apnea notturna e ipoventilazione centrale congenita.
- **Interazioni farmacologiche:** sono state rilevate 100 interazioni. Tra quelle di gravità **maggiore** figurano **morfina** ed **eliglustat**. Interazioni di gravità moderata comprendono, tra le altre, doxiciclina, idrocortisone, desametasone, betametasone, triamcinolone, colecalciferolo, calcitriolo, pioglitazone, bupropione, aprepitant, metronidazolo, canagliflozin e saxagliptin; l'interazione con cimetidina è di gravità minore.

Per avvertenze e controindicazioni ufficiali, consultare il foglietto illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per il neoplasma del nervo trigemino si basa solo sul punteggio del modello (livello L5), senza studi clinici, senza letteratura e senza un meccanismo plausibile.

<!-- review:begin it-lic-20261106-primidone-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione per il neoplasma del nervo trigemino si basa solo sul punteggio del modello (livello L5), senza studi clinici, senza letteratura e senza un meccanismo plausibile. Inoltre il prodotto in Italia risulta soltanto con autorizzazione cancellata.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-primidone-1 -->

**Per procedere, è necessario:**
- Acquisire dati sul meccanismo d'azione e verificare se esista un razionale biologico per i tumori del nervo trigemino
- Reperire dal sito AIFA il foglietto illustrativo con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- Valutare in via prioritaria le indicazioni alternative più plausibili (epilessie riflesse, nevralgia del trigemino) con evidenze specifiche per primidone
- Chiarire la disponibilità commerciale attuale del farmaco in Italia

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Inoltre il prodotto in Italia risulta soltanto con autorizzazione cancellata» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Mysoline (primidone) prescribing information, Bausch Health US, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=af593171-dabb-4ea3-b44c-89ed457b2c46) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

