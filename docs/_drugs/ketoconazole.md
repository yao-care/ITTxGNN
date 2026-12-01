---
layout: default
title: Ketoconazole
parent: Prove moderate (L3-L4)
nav_order: 248
evidence_level: L4
indication_count: 1
last_modified_at: 2026-11-24
description: "Ketoconazole: nuova indicazione prevista, Acne (livello di evidenza L4). Indicazione originale: Micosi cutanee e sistemiche (tinea pedis, tinea corporis…"
monitor_inn: "ketoconazole"
predicted_indications: ["acne (disease)"]
---

# Ketoconazole
{: .fs-9 }

Livello di evidenza: **L4** | Indicazioni previste: **1** 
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

## Ketoconazolo: Da infezioni fungine cutanee e sistemiche ad Acne
{: .text-alpha }

## Riepilogo in breve

Il ketoconazolo è un antimicotico imidazolico, originariamente impiegato per micosi cutanee e sistemiche (tinea, dermatite seborroica, candidosi, istoplasmosi, ecc.).
Il modello TxGNN prevede che possa essere efficace per l'**acne**, ma il supporto è limitato: **1 studio clinico** (piccolo, fase NA, ancora in corso) e solo letteratura indiretta, in gran parte non specifica per l'acne.

---

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Micosi cutanee e sistemiche (tinea pedis, tinea corporis, dermatite seborroica, pitiriasi versicolor, candidosi, istoplasmosi, aspergillosi, ecc.); il testo dell'indicazione autorizzata non è disponibile nei dati compilati |
| Nuova indicazione prevista | Acne |
| Punteggio di predizione TxGNN | 0,9980 |
| Livello di evidenza | L4 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

---

## Perché questa predizione è plausibile?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Ketoconazole (traduzione non ufficiale): «Ketoconazolo blocca la sintesi dell'ergosterolo, un componente chiave della membrana cellulare fungina, attraverso l'inibizione dell'enzima lanosterolo 14α-demetilasi dipendente dal citocromo P-450, responsabile della conversione del lanosterolo in ergosterolo nella membrana cellulare fungina. Ciò determina un accumulo di precursori sterolici metilati e una deplezione di ergosterolo all'interno della membrana cellulare, indebolendo così la struttura e la funzione della membrana cellulare fungina.» Testo originale in inglese: "Ketoconazole blocks the synthesis of ergosterol, a key component of the fungal cell membrane, through the inhibition of cytochrome P-450 dependent enzyme lanosterol 14α-demethylase responsible for the conversion of lanosterol to ergosterol in the fungal cell membrane. This results in an accumulation of methylated sterol precursors and a depletion of ergosterol within the cell membrane thus weakening the structure and function of the fungal cell membrane." ([DailyMed: ketoconazole prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4baebcab-a237-42c0-9183-6f447a44e371), versione del 2025-11-18; consultato il 2026-11-19). In base alle conoscenze note, il ketoconazolo inibisce il CYP51 fungino (lanosterolo 14-alfa-demetilasi). Ad esposizione sistemica elevata inibisce anche enzimi umani della steroidogenesi (CYP17A1, CYP11A1), riducendo la sintesi di androgeni. In teoria ciò potrebbe ridurre la produzione di sebo nell'acne androgeno-dipendente.

Per via topica, l'attività contro i lieviti *Malassezia* (*Pityrosporum*) potrebbe essere utile nel sottogruppo di eruzioni acneiformi o follicolari in cui *Malassezia* ha un ruolo, come la follicolite da *Malassezia* e la pustolosi cefalica neonatale. Studi di laboratorio indicano inoltre attività contro *Cutibacterium (Propionibacterium) acnes* e inibizione della sua lipasi; si può ipotizzare anche un modesto effetto antinfiammatorio.

Il punteggio TxGNN molto alto è solo una predizione computazionale. L'uso sistemico per l'acne è limitato da epatotossicità e soppressione surrenalica. Il supporto riguarda quindi soprattutto l'uso topico in presentazioni correlate a *Malassezia*, più che l'acne volgare comune.

---

## Evidenze da studi clinici

| Numero studio | Fase | Stato | Arruolamento | Risultati principali |
|---------|------|------|------|---------|
| [NCT07237763](https://clinicaltrials.gov/study/NCT07237763) | NA | Attivo, non in reclutamento | 52 | Crema di ketoconazolo 2% vs crema di adapalene 2% in acne lieve comedonica e papulo-pustolosa (RCT, 12 settimane); valuta se il ketoconazolo possa essere alternativa al retinoide topico con meno effetti collaterali. Nessun risultato disponibile |

---

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [28111792](https://pubmed.ncbi.nlm.nih.gov/28111792/) | 2017 | Studio di laboratorio | Microbiol Immunol | Il ketoconazolo inibisce l'attività lipasica e la crescita di *P. acnes*; possibile alternativa agli antibiotici |
| [20045949](https://pubmed.ncbi.nlm.nih.gov/20045949/) | 2010 | Studio in vitro | Biol Pharm Bull | Attività in vitro degli azoli contro *P. acnes* isolato da pazienti con acne volgare |
| [8593718](https://pubmed.ncbi.nlm.nih.gov/8593718/) | 1995 | Serie di casi/prove terapeutiche | Clin Exp Dermatol | La follicolite da *Pityrosporum* è spesso scambiata per acne volgare; 62 pazienti valutati |
| [8629828](https://pubmed.ncbi.nlm.nih.gov/8629828/) | 1996 | Caso clinico | Arch Dermatol | Associazione tra pustolosi neonatale e infezione da *Malassezia furfur* |
| [8255067](https://pubmed.ncbi.nlm.nih.gov/8255067/) | 1993 | Revisione | Keio J Med | *P. ovale* e malattie cutanee, tra cui follicolite e dermatite seborroica |
| [12566804](https://pubmed.ncbi.nlm.nih.gov/12566804/) | 2003 | Revisione | Dermatology | Aggiornamento sul trattamento sistemico dell'acne (antibiotici, ecc.) |
| [23600337](https://pubmed.ncbi.nlm.nih.gov/23600337/) | 2013 | Revisione | FP Essentials | Eruzioni cutanee comuni nei neonati, inclusa l'acne neonatale |

Nota: le altre pubblicazioni recuperate (ad es. PCOS, sindrome di Cushing, adapalene) hanno rilevanza indiretta o nulla per il ketoconazolo nell'acne e non sono riportate.

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 043781018 | KETOCONAZOLE\*60 cpr 200 mg | ESTEVE PHARMACEUTICALS SA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni di sicurezza

- **Controindicazioni (non da scheda tecnica)**: sindrome del QT lungo (anche familiare), torsione di punta, malattie epatiche, malattie della colecisti, insufficienza corticosurrenalica/morbo di Addison, atrofia cutanea, teleangectasie, malattie capillari, teleangectasia emorragica ereditaria, malattia vascolare periferica, claudicatio intermittente, arteriopatia periferica, acloridria.
- **Interazioni farmacologiche**: 658 interazioni registrate. Quelle di livello **maggiore** includono loperamide, triamcinolone e budesonide. Tra quelle di livello moderato: famotidina, ranitidina, rabeprazolo, omeprazolo, idrocortisone, desametasone, betametasone, pioglitazone, alosetron, aprepitant, atropina, ioscina/iosciamina, bisacodile e metscopolamina. Amfotericina B è di livello minore.
- **Rischi noti dell'uso sistemico** (dal razionale di riposizionamento): epatotossicità e soppressione surrenalica.

Per avvertenze e controindicazioni ufficiali fare riferimento alla scheda tecnica, non ancora acquisita.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La predizione si basa su un punteggio computazionale elevato e su un solo piccolo studio di fase NA ancora in corso, senza risultati; il livello di evidenza è L4. Le informazioni di sicurezza ufficiali mancano, perciò non si può procedere oltre la fase di domanda di ricerca.

<!-- review:begin it-lic-20261106-ketoconazole-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «L'unica autorizzazione italiana è cancellata e le informazioni di sicurezza ufficiali mancano, perciò non si può procedere oltre la fase di domanda di ricerca.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-ketoconazole-1 -->

**Per procedere sono necessari:**
- Risultati dello studio NCT07237763 e, idealmente, RCT di fase 2/3 con formulazione topica nell'acne
- Scheda tecnica AIFA con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- Dati sul meccanismo d'azione da DrugBank
- Definizione del sottogruppo target (ad es. acne/follicolite correlata a *Malassezia*) e della via di somministrazione, con disponibilità di una formulazione topica in Italia
- Piano di monitoraggio epatico e surrenalico se si considera l'uso sistemico

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «'unica autorizzazione italiana è cancellata e l» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: ketoconazole prescribing information, Bryant Ranch Prepack](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=4baebcab-a237-42c0-9183-6f447a44e371) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

