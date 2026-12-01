---
layout: default
title: Mebendazole
parent: Solo previsione del modello (L5)
nav_order: 282
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "mebendazole"
predicted_indications: ["acne (disease)"]
description: "Mebendazole: nuova indicazione prevista, Acne (acne (disease)) (livello di evidenza L5). In Italia, confezioni AIFA: 3 (autorizzate: 3)"
---

# Mebendazole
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

## Mebendazole: Acne (acne (disease))
{: .text-alpha }

## Sintesi in una frase

Il mebendazolo è un antielmintico benzimidazolico, originariamente usato per enterobiasi, ascaridiasi e tricuriasi. Il modello TxGNN predice che possa essere efficace per l'**acne**, ma al momento non esistono **studi clinici** registrati e l'unica pubblicazione individuata è un caso clinico non pertinente (sparganosi), quindi il supporto è solo computazionale.

---

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione predetta | Acne (acne (disease)) |
| Punteggio di predizione TxGNN | 0.9920 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 3 su 3) |
| Numero di autorizzazioni | 3 (valide: 3) |
| Decisione raccomandata | Hold |

---

## Perché questa predizione potrebbe essere ragionevole?

Il mebendazolo è un antielmintico benzimidazolico che si lega alla beta-tubulina del parassita e inibisce la polimerizzazione dei microtubuli. I dati compilati per questo report non contengono una descrizione dettagliata del meccanismo d'azione ufficiale, quindi quanto sopra deriva dalla conoscenza generale della classe.

In ambito oncologico sono stati descritti effetti antiproliferativi e antiangiogenici del mebendazolo. Tuttavia, nulla nei dati disponibili collega questi effetti alla fisiopatologia dell'acne (produzione di sebo, colonizzazione da *Cutibacterium acnes*, ipercheratinizzazione follicolare, infiammazione).

Non è stato quindi identificato un legame meccanicistico credibile tra le indicazioni originali (infezioni da elminti intestinali) e l'acne. Il punteggio TxGNN è molto elevato, ma resta una predizione computazionale da considerare come semplice ipotesi, priva di evidenze a supporto.

---

## Evidenze da studi clinici

Al momento non sono registrati studi clinici correlati.

---

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [7072899](https://pubmed.ncbi.nlm.nih.gov/7072899/) | 1982 | Caso clinico | Am J Trop Med Hyg | Caso di sparganosi proliferativa in Venezuela con lesioni cutanee simil-acneiche; non riguarda il trattamento dell'acne con mebendazolo e non è pertinente |

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 023821022 | VERMOX\*orale sosp 30 ml 20 mg/ml | JANSSEN CILAG SpA | Autorizzata |
| 023821010 | VERMOX\*6 cpr 100 mg | JANSSEN CILAG SpA | Autorizzata |
| 023821034 | VERMOX\*30 cpr 500 mg | JANSSEN CILAG SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

Lo stato aggiornato di ciascuna autorizzazione è nella tabella qui sopra e lo stato di mercato nella panoramica rapida.

<!-- review:begin it-lic-20261201s-mebendazole-1 -->

> **Correzione di verifica (2026-12-01)**: Testo originale: «Tutte e 3 le autorizzazioni risultano valide: i prodotti a base di mebendazolo in forma singola o in associazione sono attualmente in commercio.» Rimossi i numeri e gli stati fissi delle autorizzazioni (verifica del 2026-12-01), perché cambiano con i dati AIFA aggiornati ogni settimana; i numeri e lo stato aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261201s-mebendazole-1 -->

---

## Considerazioni sulla sicurezza

- **Controindicazioni (da grafo di conoscenza TxGNN, non da testo di scheda tecnica)**: malattia epatica, malattia della colecisti.
- **Interazioni farmacologiche**: sono state identificate 10 interazioni.
  - Moderate: metronidazolo, iodio I-131, iodio I-123, fenobarbital, carbamazepina, ritonavir, fosfenitoina, fenitoina, primidone.
  - Minore: cimetidina.

Per le avvertenze e le controindicazioni formali si rimanda al foglio illustrativo, non disponibile tra i dati compilati.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La predizione si basa unicamente sul modello (livello L5), senza studi clinici, senza letteratura pertinente e senza un legame meccanicistico plausibile con l'acne. In Italia il mebendazolo è in commercio, con 3 autorizzazioni valide su 3.

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (MOA) da DrugBank e analisi di un'eventuale ipotesi biologica specifica per l'acne
- Foglio illustrativo AIFA con avvertenze e controindicazioni, indispensabile per lo screening di sicurezza
- Studi preclinici (es. modelli in vitro/animali di acne) o una ricerca bibliografica mirata su mebendazolo e dermatosi infiammatorie
- Valutazione della compatibilità della via di somministrazione (per l'acne sarebbe verosimilmente rilevante una formulazione topica, non presente nei dati)
- Chiarimento della situazione regolatoria

<!-- review:begin it-lic-20261106-mebendazole-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Chiarimento della situazione regolatoria, dato che non esistono autorizzazioni valide in Italia» Rimosso: il numero o lo stato delle autorizzazioni indicato non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-mebendazole-1 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «dato che non esistono autorizzazioni valide in Italia» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-12-01 | „Tutte e 3 le autorizzazioni risultano valide: i prodotti a base di mebendazolo in forma si…“ → „Lo stato aggiornato di ciascuna autorizzazione è nella tabella qui sopra e lo stato di mer…“ | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

