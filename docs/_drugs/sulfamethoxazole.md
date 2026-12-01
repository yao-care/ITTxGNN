---
layout: default
title: Sulfamethoxazole
parent: Solo previsione del modello (L5)
nav_order: 414
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "sulfamethoxazole"
predicted_indications: ["acute contagious conjunctivitis"]
description: "Sulfamethoxazole: nuova indicazione prevista, Congiuntivite contagiosa acuta (acute contagious conjunctivitis) (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Sulfamethoxazole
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

## Sulfamethoxazole: Congiuntivite contagiosa acuta (acute contagious conjunctivitis)
{: .text-alpha }

## Riepilogo in breve

Il sulfametossazolo è un antibatterico sulfamidico, usato in associazione fissa con il trimetoprim (cotrimossazolo, ad esempio Bactrim). Nei dati compilati compare tra le indicazioni originali per otite media infettiva, nocardiosi, toxoplasmosi, pneumocistosi, shigellosi e altre.
Il modello TxGNN lo prevede come potenzialmente efficace per la **congiuntivite contagiosa acuta**, con un punteggio molto alto. Le prove a sostegno sono però limitate: **nessuno studio clinico registrato** e **1 pubblicazione** di tipo osservazionale. Inoltre la "congiuntivite" è già tra le indicazioni originali, quindi non si tratta di un vero riposizionamento.

## Quadro d'insieme

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Congiuntivite contagiosa acuta (acute contagious conjunctivitis) |
| Punteggio di predizione TxGNN | 0.9963 |
| Livello di evidenza | L5 (come assegnato nei dati compilati; nessuno studio clinico registrato, solo 1 studio di coorte retrospettivo) |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

## Perché questa previsione è plausibile?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Sulfamethoxazole è (traduzione non ufficiale): «Inibitore della diidropteroato sintasi batterica». Testo originale in inglese: "Bacterial dihydropteroate synthase inhibitor" ([ChEMBL CHEMBL443 (sulfamethoxazole): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL443), CC BY-SA 3.0; consultato il 2026-11-19). In base alle conoscenze generali, il sulfametossazolo inibisce la diidropteroato sintasi batterica, bloccando la sintesi dei folati. È un meccanismo antibatterico compatibile con le congiuntiviti di origine batterica.

Va però chiarito un punto importante: il punteggio elevato (0,9963) proviene dal modello TxGNN (deep learning) e può riflettere somiglianze apprese dal modello tra malattie correlate, non evidenza biologica. Inoltre il farmaco si usa in associazione fissa con il trimetoprim, quindi un'eventuale attività non può essere attribuita al solo sulfametossazolo.

## Evidenze da studi clinici

Al momento non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [31788487](https://pubmed.ncbi.nlm.nih.gov/31788487/) | 2019 | Studio di coorte (retrospettivo) | Medical Hypothesis, Discovery & Innovation Ophthalmology Journal | Analisi retrospettiva della batteriologia e della sensibilità agli antibiotici nella congiuntivite batterica acuta pediatrica in Grecia occidentale; descrive i profili di sensibilità, non l'efficacia del sulfametossazolo |

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 028313029 | BACTRIM PERFUSIONE\*5 fiale EV 80 mg/5 ml + 400 mg/5 ml | EUMEDICA PHARMACEUTICALS GmbH | Autorizzata |
| 021978046 | BACTRIM\*16 cpr 160 mg + 800 mg | EUMEDICA PHARMACEUTICALS GmbH | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

Le informazioni del foglio illustrativo AIFA (avvertenze e controindicazioni) non sono disponibili: per la sicurezza si rimanda al foglio illustrativo.

- **Controindicazioni/condizioni a rischio (dal grafo di conoscenza, non dal testo del foglio illustrativo)**: porfiria (inclusa porfiria ereditaria e disturbi del metabolismo delle porfirine), malattie renali (insufficienza renale, uremia, glomerulonefrite, piureterere), malattie epatiche e della colecisti, discrasie ematiche (trombocitopenia, neutropenia, agranulocitosi, anemia da carenza di acido folico), deficit di G6PD, colite da *Clostridium difficile*, enterocolite necrotizzante perinatale, malattia da accumulo di glicogeno, cistinuria e galattosemia.
- **Interazioni farmacologiche**: sono state rilevate 151 interazioni; tra quelle elencate, di livello moderato, figurano:
  - antidiabetici sulfonilureici (clorpropamide, glimepiride, acetoesamide, glipizide, gliburide) e diverse insuline (umana, aspart, degludec, detemir, glargine, glulisina), con possibile effetto ipoglicemizzante;
  - balsalazide e acido picosolfurico.

  Sono di livello lieve famotidina, claritromicina, dolasetron, palonosetron, cisapride e granisetron.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La congiuntivite è già tra le indicazioni originali, quindi la previsione non rappresenta un vero riposizionamento. Le prove sono scarse (nessuno studio clinico, una sola coorte retrospettiva), il che limita la rilevanza pratica.

<!-- review:begin it-lic-20261106-sulfamethoxazole-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Le prove sono scarse (nessuno studio clinico, una sola coorte retrospettiva) e tutte le autorizzazioni italiane sono cancellate, il che limita la rilevanza pratica.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-sulfamethoxazole-1 -->

**Per procedere sono necessari:**
- Foglio illustrativo AIFA con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- Dati sul meccanismo d'azione (da DrugBank)
- Chiarimento se la congiuntivite contagiosa acuta si distingue effettivamente dall'indicazione già nota
- Dati di efficacia specifici per la congiuntivite, con valutazione del contributo del trimetoprim nell'associazione
- Verifica della fattibilità della via di somministrazione (es. formulazione oftalmica), attualmente non valutata

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «e tutte le autorizzazioni italiane sono cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL443 (sulfamethoxazole): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL443) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

