---
layout: default
title: Tolcapone
parent: Solo previsione del modello (L5)
nav_order: 440
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Tolcapone: nuova indicazione prevista, Encefalite subacuta di Rasmussen (livello di evidenza L5). Indicazione originale: Morbo di Parkinson e sindromi parkinsoniane correlate (il testo dell'…"
monitor_inn: "TOLCAPONE"
predicted_indications: ["Rasmussen subacute encephalitis", "myelitis", "PLA2G6-associated neurodegeneration", "transaldolase deficiency", "fructose-1,6-bisphosphatase deficiency", "Lewy body dementia", "X-linked intellectual disability-ataxia-apraxia syndrome", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "X-linked intellectual disability-cerebellar hypoplasia syndrome", "paralysis agitans, juvenile, of Hunt"]
---

# Tolcapone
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

## Tolcapone: Dal morbo di Parkinson alla encefalite subacuta di Rasmussen
{: .text-alpha }

## Sintesi in una frase

Tolcapone è un inibitore della COMT, originariamente impiegato nel trattamento del morbo di Parkinson e delle sindromi parkinsoniane correlate. Il modello TxGNN ne prevede una possibile efficacia nell'**encefalite subacuta di Rasmussen**, ma per questa direzione non risultano **né studi clinici né pubblicazioni** a supporto: la previsione si basa solo sul modello.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Morbo di Parkinson e sindromi parkinsoniane correlate (il testo dell'indicazione autorizzata in Italia non è disponibile) |
| Nuova indicazione prevista | Encefalite subacuta di Rasmussen |
| Punteggio di previsione TxGNN | 0,9993 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

## Perché questa previsione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Tolcapone (traduzione non ufficiale): «Tolcapone è un inibitore selettivo e reversibile della catecol- O -metiltransferasi (COMT). Nei mammiferi, la COMT è distribuita in vari organi. Le attività più elevate si riscontrano nel fegato e nel rene. La COMT è presente anche nel cuore, nei polmoni, nella muscolatura liscia e scheletrica, nel tratto intestinale, negli organi riproduttivi, in varie ghiandole, nel tessuto adiposo, nella cute, nelle cellule del sangue e nei tessuti neuronali, in particolare nelle cellule gliali.» Testo originale in inglese: "Tolcapone is a selective and reversible inhibitor of catechol- O -methyltransferase (COMT). In mammals, COMT is distributed throughout various organs. The highest activities are in the liver and kidney. COMT also occurs in the heart, lung, smooth and skeletal muscles, intestinal tract, reproductive organs, various glands, adipose tissue, skin, blood cells and neuronal tissues, especially in glial cells." ([DailyMed: Tasmar (tolcapone) prescribing information, Bausch Health US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0e47a9d-78e7-4523-983a-aa259f221736), versione del 2020-10-02; consultato il 2026-11-19). In base alle informazioni note, tolcapone è un inibitore della catecol-O-metiltransferasi (COMT), enzima che degrada le catecolamine, ed è utilizzato nel morbo di Parkinson per prolungare l'effetto della levodopa.

Tra l'indicazione originale e quella prevista **non emerge un legame meccanicistico plausibile**. L'encefalite di Rasmussen è una encefalite cronica immuno-mediata, con neuroinfiammazione sostenuta dai linfociti T, mentre l'inibizione della COMT agisce sul metabolismo delle catecolamine. L'elevato punteggio (0,9993) proviene dal modello TxGNN (deep learning) e può riflettere similarità apprese dal modello tra malattie correlate, non evidenza biologica.

Altre previsioni nella stessa lista sono più coerenti dal punto di vista biologico:
- **Demenza a corpi di Lewy** (punteggio 0,9964): condivide con il Parkinson la patologia da alfa-sinucleina e la disfunzione dopaminergica. L'unica pubblicazione trovata è però un modello preclinico, non uno studio su tolcapone.
- **Neurodegenerazione associata a PLA2G6**: i fenotipi di distonia-parkinsonismo si sovrappongono a quelli dell'indicazione originale, ma non esistono evidenze dirette.
- **Paralisi agitante giovanile di Hunt**: è un termine storico per il parkinsonismo a esordio giovanile, quindi molto vicino alle indicazioni originali. Si tratta più di un'indicazione affine che di un vero riposizionamento.

## Evidenze da studi clinici

Al momento non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

Per l'encefalite subacuta di Rasmussen al momento non è disponibile letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 033280049 | TASMAR\*100 cpr rivestite 100 mg flacone | VIATRIS HEALTHCARE LIMITED | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

- **Controindicazioni derivate dal grafo di conoscenza** (non dal foglio illustrativo): malattia epatica, malattia della colecisti, melanoma, disturbi ipotensivi, rabdomiolisi, fascite nodulare, discinesia tardiva, discinesia linguo-facciale-buccale.
- **Interazioni farmacologiche**: sono state identificate 65 interazioni. Quelle di gravità **maggiore** includono il **blu di metilene**. Tra quelle di gravità moderata figurano epinefrina, morfina, codeina, dronabinolo, nabilone, naltrexone, metoclopramide, prometazina, clorfenamina, cetirizina, destrometorfano ed etanolo. Per warfarin e dicumarolo la gravità è minore. L'interazione con omeprazolo ha livello non classificato.
- **Epatotossicità**: segnalata nell'analisi delle singole previsioni come rischio rilevante, in particolare in malattie epatiche o metaboliche e in pazienti pediatrici.

Per avvertenze e controindicazioni ufficiali si rimanda al foglio illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per l'encefalite di Rasmussen è priva di studi clinici, di letteratura e di un legame meccanicistico plausibile (livello L5). Il prodotto è inoltre senza autorizzazioni valide in Italia e presenta un noto rischio di epatotossicità.

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione e un'analisi della plausibilità biologica rispetto alla patogenesi immuno-mediata.
- Avvertenze e controindicazioni del foglio illustrativo AIFA.
- Evidenze precliniche o cliniche specifiche per tolcapone.
- Una valutazione del rapporto rischio-beneficio epatico e della fattibilità regolatoria.
- Come alternativa, dare priorità alle previsioni più coerenti con l'indicazione originale (demenza a corpi di Lewy, parkinsonismo giovanile) come quesiti di ricerca.

<!-- review:begin it-lic-20261106-tolcapone-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Una valutazione del rapporto rischio-beneficio epatico e della fattibilità regolatoria, dato lo stato di autorizzazione revocata.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-tolcapone-1 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «dato lo stato di autorizzazione revocata» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Tasmar (tolcapone) prescribing information, Bausch Health US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a0e47a9d-78e7-4523-983a-aa259f221736) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

