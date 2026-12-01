---
layout: default
title: Entacapone
parent: Solo previsione del modello (L5)
nav_order: 173
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
description: "Entacapone: nuova indicazione prevista, Neurodegenerazione associata a PLA2G6 (livello di evidenza L5). Indicazione originale: Morbo di Parkinson e sindromi parkinsoniane correlate (forme giovanil…"
monitor_inn: "ENTACAPONE"
predicted_indications: ["PLA2G6-associated neurodegeneration", "Rasmussen subacute encephalitis", "myelitis", "paralysis agitans, juvenile, of Hunt", "transaldolase deficiency", "lethal infantile mitochondrial myopathy", "Lewy body dementia", "fructose-1,6-bisphosphatase deficiency", "polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "progressive supranuclear palsy-corticobasal syndrome"]
---

# Entacapone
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

## Entacapone: Dal morbo di Parkinson alla neurodegenerazione associata a PLA2G6
{: .text-alpha }

## Sintesi in una frase

Entacapone è un inibitore della COMT, originariamente impiegato come terapia aggiuntiva alla levodopa nel morbo di Parkinson e nelle sindromi parkinsoniane correlate. Il modello TxGNN ne prevede una possibile efficacia nella **neurodegenerazione associata a PLA2G6** (punteggio molto alto), ma per questa indicazione **non risulta alcuno studio clinico né alcuna pubblicazione** nei dati compilati per questo report. La previsione si basa quindi solo sul modello.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Morbo di Parkinson e sindromi parkinsoniane correlate (forme giovanili ed ereditarie) |
| Nuova indicazione prevista | Neurodegenerazione associata a PLA2G6 |
| Punteggio di predizione TxGNN | 0,9976 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

## Perché questa previsione può essere ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Entacapone (traduzione non ufficiale): «Entacapone è un inibitore selettivo e reversibile della COMT. Nei mammiferi, la COMT è distribuita in vari organi, con le attività più elevate nel fegato e nel rene. La COMT è presente anche nel cuore, nel polmone, nella muscolatura liscia e scheletrica, nel tratto intestinale, negli organi riproduttivi, in varie ghiandole, nel tessuto adiposo, nella cute, nelle cellule ematiche e nei tessuti neuronali, in particolare nelle cellule gliali.» Testo originale in inglese: "Entacapone is a selective and reversible inhibitor of COMT. In mammals, COMT is distributed throughout various organs with the highest activities in the liver and kidney. COMT also occurs in the heart, lung, smooth and skeletal muscles, intestinal tract, reproductive organs, various glands, adipose tissue, skin, blood cells, and neuronal tissues, especially in glial cells." ([DailyMed: entacapone prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ee02a04a-4b42-4cfa-8d9d-b1459c0ee9fd), versione del 2026-02-16; consultato il 2026-11-19). Per conoscenza generale, entacapone inibisce la COMT (catecol-O-metiltransferasi) e viene usato per prolungare l'effetto della levodopa nel Parkinson.

La neurodegenerazione associata a PLA2G6 comprende la distrofia neuroassonale infantile e la distonia-parkinsonismo correlata a PLA2G6. Un possibile punto di contatto è il deficit dopaminergico, che si sovrappone a quello delle sindromi parkinsoniane. Tuttavia, nessun dato dimostra un beneficio sulla malattia di base: l'inibizione della COMT potrebbe al massimo avere un ruolo sintomatico nella componente parkinsoniana, non modificare il decorso neurodegenerativo.

Va inoltre notato che tra le altre previsioni del modello compaiono diverse patologie senza alcun legame meccanicistico evidente (ad esempio mielite, deficit di transaldolasi, deficit di fruttosio-1,6-bisfosfatasi). Ciò suggerisce che i punteggi elevati, che provengono dal modello TxGNN (deep learning), possano riflettere somiglianze apprese dal modello tra patologie correlate e non una reale plausibilità biologica.

## Evidenza clinica

Attualmente non risultano studi clinici registrati correlati a questa indicazione.

## Evidenza dalla letteratura

Attualmente non risulta alcuna letteratura correlata a questa indicazione.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 034231062 | COMTAN\*100 cpr rivestite 200 mg flacone | ORION CORPORATION | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

- **Controindicazioni secondo il grafo di conoscenza** (relazioni farmaco-malattia del grafo PrimeKG, non testo del foglietto illustrativo): sono segnalate numerose condizioni, tra cui atrofia multisistemica, ipotensione ortostatica, discinesia indotta da farmaci, epilessia, patologie renali ed epatiche, ulcera peptica, glaucoma (ad angolo aperto e chiuso), disturbi psicotici e dell'umore, diabete e chetoacidosi diabetica, melanoma, infarto miocardico, arresto cardiaco improvviso e malattie del sistema di conduzione cardiaco.
- **Interazioni farmacologiche**: sono state individuate 82 interazioni; tra quelle di livello moderato figurano epinefrina (anche oftalmica e topica), morfina (anche liposomiale), dronabinolo, oppio, nabilone, metoclopramide e ferro. Sono presenti anche interazioni di livello non classificato, ad esempio con pantoprazolo, omeprazolo, lansoprazolo, doxiciclina, metformina, atropina, lattulosio, prednisone, simvastatina e cloruro di potassio.

Per avvertenze e controindicazioni ufficiali consultare il foglietto illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per la neurodegenerazione associata a PLA2G6 si fonda esclusivamente sul modello (livello L5), senza studi clinici né pubblicazioni di supporto. Mancano i dati di sicurezza ufficiali.

<!-- review:begin it-lic-20261106-entacapone-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Inoltre l'unica autorizzazione italiana è annullata e mancano i dati di sicurezza ufficiali.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-entacapone-1 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione e analisi del legame meccanicistico con la patologia PLA2G6
- Acquisizione e analisi del foglietto illustrativo AIFA (avvertenze e controindicazioni)
- Evidenze precliniche o cliniche specifiche per questa indicazione
- Verifica dello stato regolatorio e della disponibilità del prodotto in Italia
- Valutazione dell'effettivo valore aggiunto rispetto alle indicazioni parkinsoniane già note

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Inoltre l'unica autorizzazione italiana è annullata e m» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: entacapone prescribing information, Rising Pharma Holdings, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=ee02a04a-4b42-4cfa-8d9d-b1459c0ee9fd) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

