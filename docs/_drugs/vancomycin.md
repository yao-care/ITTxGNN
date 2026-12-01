---
layout: default
title: Vancomycin
parent: Solo previsione del modello (L5)
nav_order: 460
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Vancomycin: nuova indicazione prevista, Sclerodermia diffusa (livello di evidenza L5). Indicazione originale: Colite da Clostridium difficile, infezioni stafilococciche…"
monitor_inn: "Vancomycin"
predicted_indications: ["diffuse scleroderma", "paratyphoid fever", "salmonellosis", "congenital analbuminemia", "hyperamylasemia", "polyclonal hyperviscosity syndrome", "typhoid fever", "blood group incompatibility", "streptococcal pneumonia", "premalignant hematological system disease"]
---

# Vancomycin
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

## Vancomicina: dall'infezione da Clostridium difficile alla sclerodermia diffusa
{: .text-alpha }

## Sintesi in una frase

La vancomicina è un antibiotico glicopeptidico, usato in origine per la colite da *Clostridium difficile*, le infezioni stafilococciche e l'endocardite.
Il modello TxGNN la associa alla **sclerodermia diffusa** con un punteggio molto alto, ma **non risultano studi clinici** e l'unica pubblicazione trovata è un caso clinico non pertinente.
Il punteggio deriva dal modello TxGNN (deep learning) e può riflettere similarità apprese dal modello tra malattie correlate, non evidenza biologica; non è una reale indicazione di efficacia.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Colite da *Clostridium difficile*, infezioni stafilococciche, endocardite (testo autorizzato AIFA non disponibile) |
| Nuova indicazione prevista | Sclerodermia diffusa |
| Punteggio di previsione TxGNN | 0,9992 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

## Perché questa previsione è (o non è) ragionevole?

I dati compilati per questo report non contengono informazioni dettagliate sul meccanismo d'azione. È noto che la vancomicina è un antibiotico glicopeptidico che inibisce la sintesi della parete cellulare batterica, agendo sulla sintesi del peptidoglicano nei batteri Gram-positivi.

La sclerodermia diffusa è una malattia autoimmune e fibrotica, senza relazione con un'infezione batterica. **Non esiste un collegamento meccanicistico plausibile** tra l'azione antibatterica della vancomicina e la fisiopatologia della sclerodermia. L'elevato punteggio TxGNN deriva dal modello TxGNN (deep learning) e può riflettere similarità apprese dal modello tra malattie correlate, non evidenza biologica.

L'unica pubblicazione recuperata riguarda un caso di eritrodermia con sepsi ed eosinofilia, che non sostiene alcuna efficacia nella sclerodermia.

**Altre previsioni del modello.** Tra le prime dieci, solo la **polmonite streptococcica** (punteggio 0,9960, livello L4) è biologicamente plausibile: *Streptococcus pneumoniae* è Gram-positivo e sensibile alla vancomicina, che si usa come terapia empirica o di salvataggio per i ceppi resistenti alla penicillina. Tuttavia si tratta di un uso già compreso nello spettro antibatterico, non di un vero riposizionamento, e si sovrappone all'indicazione esistente per la polmonite stafilococcica. Se i ceppi sono sensibili, si preferiscono alternative meglio tollerate (beta-lattamici, fluorochinoloni respiratori). Le altre previsioni (febbre paratifoide, salmonellosi, febbre tifoide) riguardano batteri Gram-negativi, verso i quali la vancomicina è poco attiva; le restanti non hanno alcun razionale meccanicistico.

## Evidenze da studi clinici

Attualmente non risultano studi clinici correlati registrati.

<!-- review:begin it-lic-20261106-vancomycin-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Entrambe le autorizzazioni, intestate a GENETIC SpA, risultano revocate: non vi sono prodotti attualmente validi in Italia con questo principio attivo nei dati compilati.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-vancomycin-1 -->

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [31541072](https://pubmed.ncbi.nlm.nih.gov/31541072/) | 2019 | Caso clinico | The American Journal of Case Reports | Eritrodermia con sepsi ed eosinofilia in un uomo di 56 anni; non pertinente alla sclerodermia e priva di evidenze di efficacia |

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 034984031 | MAXIVANIL\*4 cps 250 mg | GENETIC SpA | Autorizzata |
| 035003033 | LEVOVANOX\*4 cps 250 mg | GENETIC SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni di sicurezza

- **Controindicazioni (da relazioni del grafo di conoscenza, non dal foglietto illustrativo)**: malattia renale, piouretere, neutropenia, agranulocitosi, disturbi dell'udito e malattie del sistema uditivo.
- **Interazioni farmacologiche**: sono state identificate 100 interazioni; tra quelle mostrate:
  - **Maggiori**: immunoglobulina umana G (endovenosa), immunoglobulina umana anti-neurotossina botulinica A/B, antigene vivo di *Vibrio cholerae* CVD 103-HgR (vaccino vivo).
  - **Moderate** (esempi): ketorolac, ibuprofene, diclofenac, celecoxib, amfotericina B, amikacina, bacitracina, capreomicina, carboplatino, colestiramina, metformina, mesalazina, estradiolo, etinilestradiolo, ibandronato, balsalazide.

Per avvertenze e controindicazioni ufficiali si rimanda al foglietto illustrativo, non disponibile nei dati compilati.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
- Per la sclerodermia diffusa non esistono studi clinici né letteratura di supporto, e il meccanismo antibatterico della vancomicina non offre alcun razionale; il punteggio TxGNN, pur elevato, deriva dal modello (deep learning) e può riflettere similarità apprese tra malattie correlate, non evidenza biologica. Lo stato di mercato in Italia è riportato nella panoramica rapida.

<!-- review:begin it-lic-20261201s-vancomycin-1 -->

> **Correzione di verifica (2026-12-01)**: Testo originale: «In Italia il farmaco è in commercio, con 2 autorizzazioni valide su 2.» Rimossi i numeri e gli stati fissi delle autorizzazioni (verifica del 2026-12-01), perché cambiano con i dati AIFA aggiornati ogni settimana; i numeri e lo stato aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261201s-vancomycin-1 -->

**Per procedere sarebbe necessario:**
- Un razionale biologico credibile per un effetto antifibrotico o immunomodulante, assente allo stato attuale.
- I dati del foglietto illustrativo AIFA su avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza).
- I dati sul meccanismo d'azione da DrugBank.
- Se si volesse approfondire la polmonite streptococcica, un confronto con le alternative standard e la verifica del reale valore aggiunto rispetto all'indicazione stafilococcica già esistente.

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Entrambe le autorizzazioni, intestate a GENETIC SpA, risultano revocate: non vi sono prodotti attualmente validi in Italia con questo princi» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-12-01 | „In Italia il farmaco è in commercio, con 2 autorizzazioni valide su 2.“ → „Lo stato di mercato in Italia è riportato nella panoramica rapida.“ | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

