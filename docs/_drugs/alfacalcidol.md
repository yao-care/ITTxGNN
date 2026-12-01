---
layout: default
title: Alfacalcidol
parent: Solo previsione del modello (L5)
nav_order: 26
evidence_level: L5
indication_count: 3
monitor_inn: "alfacalcidol"
predicted_indications: ["craniofacial conodysplasia", "acromesomelic dysplasia, Campailla Martinelli type", "renal tubular acidosis"]
last_modified_at: 2026-11-24
description: "Alfacalcidolo: nuova indicazione prevista, craniofacial conodysplasia (livello di evidenza L5). Indicazione originale: Iperparatiroidismo, osteite fibrosa, ipoparatiroidismo…"
---

# Alfacalcidol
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

## Alfacalcidolo: dall'iperparatiroidismo alla craniofacial conodysplasia
{: .text-alpha }

## Riepilogo in breve

L'alfacalcidolo è un analogo della vitamina D già idrossilato in posizione 1-alfa. Il modello TxGNN (deep learning) predice una possibile efficacia per la **craniofacial conodysplasia** (punteggio 0.9955); il punteggio proviene dal modello e può riflettere somiglianze apprese tra malattie correlate, non evidenze biologiche. Per questa malattia non risulta **alcuno studio clinico né pubblicazione** nei dati compilati per questo report: si tratta di una previsione puramente computazionale.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Iperparatiroidismo, osteite fibrosa, ipoparatiroidismo, osteodistrofia renale (relazioni registrate nel grafo di conoscenza; i testi delle autorizzazioni AIFA non riportano l'indicazione) |
| Nuova indicazione prevista | Conodisplasia craniofacciale |
| Punteggio di predizione TxGNN | 0,9955 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 10 su 10) |
| Numero di autorizzazioni | 10 (valide: 10) |
| Decisione raccomandata | Hold (sospendere) |

## Perché questa predizione potrebbe essere ragionevole?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Alfacalcidol è (traduzione non ufficiale): «Agonista del recettore della vitamina D». Testo originale in inglese: "Vitamin D receptor agonist" ([ChEMBL CHEMBL1601669 (alfacalcidol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1601669), CC BY-SA 3.0; consultato il 2026-11-19). In base alle conoscenze generali, l'alfacalcidolo agisce sul metabolismo di calcio e fosfato e sulla mineralizzazione ossea tramite la via della vitamina D. Un'associazione con una displasia scheletrica è quindi concepibile a livello di fenotipo, ma resta speculativa.

La conodisplasia craniofacciale è una condizione molto rara e il coinvolgimento della via della vitamina D non è stato stabilito. Senza dati di meccanismo o studi di supporto, la previsione rimane un'ipotesi non verificabile.

Per completezza, le altre due malattie predette dal modello sono: la displasia acromesomelica tipo Campailla-Martinelli (punteggio 0,9953, nessuna evidenza, livello L5, Hold) e l'acidosi tubulare renale (punteggio 0,9927). Per quest'ultima esistono solo case report, nei quali l'alfacalcidolo faceva parte di terapie combinate per l'osteomalacia associata (spesso in sindrome di Sjögren). Il contributo specifico del farmaco non è isolabile e il trattamento principale resta quello alcalinizzante. Queste due malattie non sono l'oggetto principale di questo report.

## Evidenza dagli studi clinici

Attualmente non risultano studi clinici registrati correlati alla conodisplasia craniofacciale.

## Evidenza dalla letteratura

Attualmente non è disponibile letteratura correlata alla conodisplasia craniofacciale.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 025487036 | DEDIOL\*orale gtt 10 ml 2 mcg/ml | CHEPLAPHARM ARZNEIMITTEL GMBH | Autorizzata |
| 032333027 | DISERINAL\*30 cps molli 1 mcg | S.F. GROUP Srl | Autorizzata |
| 032936027 | OSTIDIL D3\*30 cps molli 1 mcg | SIT LABORATORIO FARMAC. Srl | Autorizzata |
| 025487024 | DEDIOL\*30 cps molli 0,25 mcg | CHEPLAPHARM ARZNEIMITTEL GMBH | Autorizzata |
| 029008024 | ALPHA D3\*30 cps molli 1 mcg | THERAMEX IRELAND LIMITED | Autorizzata |
| 034112033 | GENIAD\*orale gtt 10 ml 2 mcg/ml | DYMALIFE PHARMACEUTICAL Srl | Autorizzata |
| 032832026 | DERIL\*30 cps 1 mcg | LANOVA FARMACEUTICI Srl | Autorizzata |
| 033819020 | SEFAL\*30 cps molli 1 mcg | FARMA GROUP Srl | Autorizzata |
| 025447020 | DISEON\*30 cps molli 1 mcg | THERAMEX IRELAND LIMITED | Autorizzata |
| 025447018 | DISEON\*30 cps molli 0,25 mcg | THERAMEX IRELAND LIMITED | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

Per le informazioni di sicurezza si rimanda al foglio illustrativo. Nei dati compilati non risultano interazioni farmacologiche né controindicazioni dal grafo di conoscenza.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione si basa solo sul punteggio del modello, senza studi clinici o pubblicazioni sulla conodisplasia craniofacciale (livello L5). Il meccanismo non è verificabile e la malattia è estremamente rara.

**Per procedere è necessario:**
- Reperire i dati di meccanismo d'azione (ad esempio da DrugBank)
- Scaricare e analizzare il foglio illustrativo AIFA per avvertenze e controindicazioni, dato che la valutazione di sicurezza non può procedere senza
- Effettuare una ricerca bibliografica mirata sul legame tra via della vitamina D e conodisplasia craniofacciale
- Valutare la compatibilità della via di somministrazione con la patologia

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale); le predizioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL1601669 (alfacalcidol): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1601669) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

