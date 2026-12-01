---
layout: default
title: Biperiden
parent: Solo previsione del modello (L5)
nav_order: 72
evidence_level: L5
indication_count: 10
monitor_inn: "biperiden"
predicted_indications: ["Rasmussen subacute encephalitis", "myelitis", "PLA2G6-associated neurodegeneration", "transaldolase deficiency", "fructose-1,6-bisphosphatase deficiency", "progressive supranuclear palsy-corticobasal syndrome", "paralysis agitans, juvenile, of Hunt", "Lewy body dementia", "attention deficit-hyperactivity disorder", "X-linked intellectual disability-ataxia-apraxia syndrome"]
last_modified_at: 2026-11-24
description: "Biperiden: nuova indicazione prevista, Encefalite subacuta di Rasmussen (Rasmussen subacute encephalitis) (livello di evidenza L5). In Italia, confezioni AIFA: 3 (autorizzate: 3)"
---

# Biperiden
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

## Biperidene: anticolinergico muscarinico M1-selettivo → Encefalite subacuta di Rasmussen (Rasmussen subacute encephalitis)
{: .text-alpha }

## Riepilogo in breve

Il biperidene è un anticolinergico ad azione centrale, utilizzato nei disturbi del movimento di tipo parkinsoniano. Il modello TxGNN ne predice una possibile utilità per l'**encefalite subacuta di Rasmussen (Rasmussen subacute encephalitis)**, ma per questa indicazione non risultano né sperimentazioni cliniche né pubblicazioni: la predizione si basa unicamente sul modello.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione predetta | Encefalite subacuta di Rasmussen (Rasmussen subacute encephalitis) |
| Punteggio di predizione TxGNN | 0,9994 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 3 su 3) |
| Numero di autorizzazioni | 3 (valide: 3) |
| Decisione raccomandata | Hold |

## Perché questa predizione è plausibile?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Biperiden è (traduzione non ufficiale): «Antagonista del recettore muscarinico dell'acetilcolina M1». Testo originale in inglese: "Muscarinic acetylcholine receptor M1 antagonist" ([ChEMBL CHEMBL1201035 (biperiden hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201035), CC BY-SA 3.0; consultato il 2026-12-01). Il biperidene è un anticolinergico muscarinico con selettività per il recettore M1, che agisce a livello centrale.

L'encefalite di Rasmussen è una encefalite focale cronica, immuno-mediata e guidata dai linfociti T, associata a epilessia. Non è noto un legame stabilito tra l'antagonismo muscarinico e la patologia di questa malattia: il punteggio elevato riflette probabilmente la vicinanza nella rete di relazioni del modello più che una base biologica dimostrata. Un eventuale ruolo del farmaco sarebbe, al massimo, sintomatico e non modificante la malattia, e andrebbe verificato con studi specifici.

## Evidenza dagli studi clinici

Al momento non risultano sperimentazioni cliniche correlate registrate.

## Evidenza dalla letteratura

Al momento non è disponibile letteratura correlata per l'encefalite subacuta di Rasmussen.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 028330037 | AKINETON\*50 cpr 4 mg rilascio prolungato | SIT LABORATORIO FARMAC. Srl | Autorizzata |
| 028330013 | AKINETON\*60 cpr 2 mg | SIT LABORATORIO FARMAC. Srl | Autorizzata |
| 016479040 | AKINETON\*5 fiale IM EV 5 mg 1 ml | SIT LABORATORIO FARMAC. Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

- **Interazioni farmacologiche**: sono state identificate 75 interazioni. Quelle di gravità **maggiore** riguardano il **cloruro di potassio** e il **citrato di potassio**. Tra quelle di gravità moderata figurano altri anticolinergici (atropina, iosciamina, diciclomina, glicopirronio, propantelina, clidinio, mepenzolato, metscopolamina), oppioidi (morfina, oppio), loperamide, metoclopramide, dronabinolo, nabilone, eluxadolina e pramlintide.
- **Condizioni a rischio da valutare con cautela** (dati di relazione farmaco-malattia, non testo di scheda tecnica): glaucoma (ad angolo aperto e chiuso), ipertrofia prostatica benigna, miastenia gravis, ileo paralitico, acalasia/megaesofago, colite ulcerosa e malattie infiammatorie intestinali, colite da *Clostridium difficile*, malattia coronarica e disturbi della conduzione cardiaca, ipertensione e ipotensione, BPCO, epatopatie e nefropatie, ulcera gastrica.

Per avvertenze e controindicazioni ufficiali fare riferimento al foglio illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La predizione si fonda solo sul punteggio del modello, senza studi clinici né letteratura sull'encefalite di Rasmussen e senza un meccanismo biologico plausibile che colleghi l'antagonismo muscarinico alla patologia immuno-mediata.

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione e una valutazione del razionale biologico specifico per l'encefalite di Rasmussen
- Evidenze precliniche o cliniche dirette sulla malattia
- Avvertenze e controindicazioni dal foglio illustrativo AIFA, per completare la valutazione di sicurezza
- Verifica della compatibilità delle vie di somministrazione e delle forme farmaceutiche

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale); le predizioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-12-01 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [ChEMBL CHEMBL1201035 (biperiden hydrochloride): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1201035) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

