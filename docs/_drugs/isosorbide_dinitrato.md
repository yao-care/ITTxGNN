---
layout: default
title: Isosorbide Dinitrato
parent: Solo previsione del modello (L5)
nav_order: 288
evidence_level: L5
indication_count: 10
drugbank_id: DB00883
monitor_inn: "Isosorbide dinitrate"
predicted_indications: ["alopecia", "congenital hypotrichosis milia", "hypotrichosis simplex of the scalp", "pulmonary hypertension", "diffuse alopecia areata", "vascular disease", "hypertrichosis (disease)", "kyphoscoliotic heart disease", "visceral calciphylaxis", "arterial thoracic outlet syndrome"]
last_modified_at: 2026-12-22
description: "Isosorbide Dinitrato: nuova indicazione prevista, Alopecia (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Isosorbide Dinitrato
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

## Isosorbide Dinitrato: Alopecia
{: .text-alpha }

## Sintesi in una frase

Isosorbide dinitrato è un nitroderivato organico che agisce come donatore di ossido nitrico e provoca vasodilatazione.
Il modello TxGNN prevede che possa essere efficace per **alopecia (alopecia)**,
ma per questa previsione **non sono disponibili studi clinici né pubblicazioni** nei dati compilati per questo report: il supporto è esclusivamente di tipo computazionale.

---

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Alopecia |
| Punteggio di previsione TxGNN | 0.9999 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold (sospendere) |

---

## Perché questa previsione è plausibile?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per hydralazine hydrochloride and isosorbide dinitrate (associazione che contiene Isosorbide Dinitrato) (traduzione non ufficiale): «Isosorbide dinitrato è un vasodilatatore che agisce sia sulle arterie sia sulle vene.» Testo originale in inglese: "Isosorbide dinitrate is a vasodilator affecting both arteries and veins." ([DailyMed: Bidil (hydralazine hydrochloride and isosorbide dinitrate) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e1e63cd5-d1e4-4af5-bad5-1ad41ea46b00), versione del 2025-11-30; consultato il 2026-12-21). In base alle conoscenze generali, isosorbide dinitrato è un donatore di ossido nitrico (NO): attiva la guanilato ciclasi solubile, aumenta il GMP ciclico e rilassa la muscolatura liscia vascolare.

L'ipotesi meccanicistica è che la vasodilatazione possa migliorare la perfusione del cuoio capelluto, in modo analogo (per effetto vascolare) a quanto avviene con il minoxidil, che agisce come apritore dei canali del potassio ATP-dipendenti. Si tratta però di un'ipotesi puramente teorica: il punteggio TxGNN non costituisce di per sé un'evidenza clinica e non sono stati forniti studi che la verifichino.

Va inoltre notato che il modello assegna punteggi molto alti anche a condizioni di natura opposta o non correlata (per esempio l'ipertricosi e varie forme genetiche di ipotricosi). Questo suggerisce che il segnale possa riflettere un'associazione generica con il follicolo pilifero o con la vasodilatazione, e invita alla cautela nell'interpretazione.

---

## Evidenze dagli studi clinici

Al momento non risulta alcuno studio clinico registrato correlato all'alopecia per questo farmaco.

---

## Evidenze dalla letteratura

Al momento non è disponibile alcuna letteratura correlata all'alopecia per questo farmaco.

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 018269050 | CARVASIN\*50 cpr sublinguali 5 mg | TEOFARMA Srl | Autorizzata |
| 018269035 | CARVASIN\*50 cpr 40 mg | TEOFARMA Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

Per le informazioni di sicurezza, consultare il foglio illustrativo.

---

## Conclusione e prossimi passi

**Decisione: Hold (sospendere)**

**Motivazione:**
La previsione per l'alopecia si basa solo sul punteggio del modello (0,9999), senza studi clinici né pubblicazioni a supporto. Il collegamento meccanicistico è speculativo e l'alopecia è una condizione eterogenea, con componenti genetiche e autoimmuni su cui la vasodilatazione ha un effetto improbabile.

**Per procedere sarebbe necessario:**
- Studi preclinici o clinici che valutino direttamente l'effetto dei donatori di NO sulla crescita dei capelli
- Dati sul meccanismo d'azione e sul legame con la fisiopatologia dell'alopecia
- Valutazione della fattibilità di una via di somministrazione adatta (ad esempio topica), non prevista dai prodotti attualmente autorizzati in Italia
- Informazioni complete di sicurezza dal foglio illustrativo, comprese tolleranza ai nitrati e ipotensione

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale); le predizioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-12-21 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Bidil (hydralazine hydrochloride and isosorbide dinitrate) prescribing information, Azurity Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e1e63cd5-d1e4-4af5-bad5-1ad41ea46b00) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

