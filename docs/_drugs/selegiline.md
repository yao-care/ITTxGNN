---
layout: default
title: Selegiline
parent: Solo previsione del modello (L5)
nav_order: 401
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Selegiline"
predicted_indications: ["polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis", "schizophrenia", "congenital disorder of glycosylation with defective fucosylation", "retinal dystrophy with or without extraocular anomalies"]
description: "Selegiline: nuova indicazione prevista, Polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis (livello di evidenza L5). In Italia, confezioni AIFA: 3 (autorizzate: 3)"
---

# Selegiline
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **4** 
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

## Selegiline: Polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis
{: .text-alpha }

## Sintesi in una frase

La selegilina è un inibitore della monoamino ossidasi B (MAO-B), originariamente impiegato nel trattamento della malattia di Parkinson e della depressione.
Il modello TxGNN la indica come potenzialmente efficace per la **schizofrenia** (in particolare per i sintomi negativi), con **1 studio clinico registrato** e **20 pubblicazioni** recuperate, quasi tutte di livello preliminare o di revisione.

Nota: la prima previsione in graduatoria (polimicrogiria perisilviana con ipoplasia cerebellare e artrogriposi) non ha alcuna evidenza a supporto. Il report si concentra sulla seconda, la schizofrenia, perché è l'unica con evidenza clinica diretta.

---

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Polymicrogyria, perisylvian, with cerebellar hypoplasia and arthrogryposis |
| Punteggio di predizione TxGNN | 0.9915 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 3 su 3) |
| Numero di autorizzazioni | 3 (valide: 3) |
| Decisione raccomandata | Proceed with Guardrails (come ipotesi di ricerca) |

Altre previsioni del modello, tutte con evidenza debole o assente:

| Indicazione prevista | Punteggio TxGNN | Livello di evidenza | Decisione |
|------|------|------|------|
| Polimicrogiria perisilviana con ipoplasia cerebellare e artrogriposi | 0,9915 | L5 | Hold |
| Disturbo congenito della glicosilazione con fucosilazione difettosa | 0,9902 | L5 | Hold |
| Distrofia retinica con o senza anomalie extraoculari | 0,9901 | L5 | Hold |

---

## Perché questa previsione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Selegiline (traduzione non ufficiale): «Selegilina è un inibitore irreversibile della monoamino ossidasi (MAO), che regola la degradazione metabolica delle catecolamine e della serotonina nel sistema nervoso centrale e nei tessuti periferici. Alle dosi raccomandate, selegilina è selettiva per la MAO di tipo B (MAO-B), la forma principale nel cervello.» Testo originale in inglese: "Selegiline is an irreversible inhibitor of monoamine oxidase (MAO), which regulates the metabolic degradation of catecholamines and serotonin in the central nervous system and peripheral tissues. At recommended doses, selegiline is selective for MAO type B (MAO-B), the major form in the brain." ([DailyMed: Zelapar (selegiline hydrochloride) prescribing information, Bausch Health US, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=380d7717-2a79-42f3-a712-efe5e7696ba0), versione del 2021-06-01; consultato il 2026-11-19). Sulla base delle conoscenze note, la selegilina è un inibitore irreversibile e selettivo della MAO-B (a dosi orali ≥20 mg/die l'inibizione diventa non selettiva e coinvolge anche la MAO-A). Aumentando la disponibilità di dopamina, ha dimostrato efficacia nel Parkinson e ha proprietà antiossidanti.

I sintomi negativi e cognitivi della schizofrenia sono associati a una ridotta attività dopaminergica prefrontale, e lo stress ossidativo è coinvolto nella progressione della malattia. Per questo la selegilina è stata studiata come terapia aggiuntiva agli antipsicotici per i sintomi negativi. Il legame meccanicistico è quindi plausibile, ma resta ipotetico: la letteratura recuperata offre un segnale che genera ipotesi, non un beneficio confermato.

Per le altre tre previsioni non si individua un legame meccanicistico credibile: si tratta di malformazioni o difetti metabolici/strutturali su cui l'inibizione della MAO-B non ha un effetto noto.

---

## Evidenza dagli studi clinici

| Numero studio | Fase | Stato | Arruolamento | Risultati principali |
|---------|------|------|------|---------|
| [NCT00456976](https://clinicaltrials.gov/study/NCT00456976) | Early Phase 1 | Completato | 70 | Selegilina in aggiunta agli antipsicotici vs placebo per i sintomi negativi in pazienti ricoverati con schizofrenia cronica (randomizzato). I risultati non sono disponibili nei dati compilati |

---

## Evidenza dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [37087864](https://pubmed.ncbi.nlm.nih.gov/37087864/) | 2023 | Revisione sistematica/meta-analisi | Eur Neuropsychopharmacol | Efficacia e sicurezza della selegilina (orale e transdermica) in diversi disturbi psichiatrici |
| [15677608](https://pubmed.ncbi.nlm.nih.gov/15677608/) | 2005 | RCT | Am J Psychiatry | Studio multicentrico in doppio cieco controllato con placebo: selegilina aggiuntiva agli antipsicotici per i sintomi negativi in pazienti ambulatoriali |
| [17972359](https://pubmed.ncbi.nlm.nih.gov/17972359/) | 2008 | RCT | Hum Psychopharmacol | Selegilina aggiunta a risperidone per i sintomi negativi, 8 settimane, doppio cieco |
| [10587287](https://pubmed.ncbi.nlm.nih.gov/10587287/) | 1999 | RCT | J Clin Psychopharmacol | Deprenyl aggiuntivo per i sintomi negativi in 16 pazienti clinicamente stabili, doppio cieco |
| [8102552](https://pubmed.ncbi.nlm.nih.gov/8102552/) | 1993 | RCT | Biol Psychiatry | Selegilina 10 mg/die vs placebo per la discinesia tardiva (33 pazienti, 6 settimane) |
| [8627275](https://pubmed.ncbi.nlm.nih.gov/8627275/) | 1996 | Studio pilota in aperto | J Nerv Ment Dis | Selegilina a basso dose (5 mg due volte al giorno) aggiuntiva per sintomi negativi in schizofrenia/disturbo schizoaffettivo |
| [17405823](https://pubmed.ncbi.nlm.nih.gov/17405823/) | 2007 | Revisione | Ann Pharmacother | Ruolo della selegilina nei sintomi negativi della schizofrenia |
| [16930948](https://pubmed.ncbi.nlm.nih.gov/16930948/) | 2006 | Revisione sistematica | Schizophr Res | Trattamento farmacologico dei sintomi negativi primari della schizofrenia |
| [26848926](https://pubmed.ncbi.nlm.nih.gov/26848926/) | 2016 | Revisione sistematica (Cochrane) | Cochrane Database Syst Rev | Trattamenti antiossidanti per la schizofrenia |
| [7901857](https://pubmed.ncbi.nlm.nih.gov/7901857/) | 1993 | Studio clinico | Pharmacopsychiatry | Selegilina per il parkinsonismo indotto da neurolettici |

Gli altri documenti recuperati riguardano temi adiacenti (disfunzione sessuale da antipsicotici, storia degli inibitori delle MAO, dipendenza da nicotina) e sono solo indirettamente rilevanti. Per la distrofia retinica esiste un'unica revisione del 2005 (PMID 16392036) sull'aggregazione proteica nelle cellule retiniche, che non testa la selegilina.

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 025462021 | JUMEX\*25 cpr 10 mg | CHIESI ITALIA SpA | Autorizzata |
| 032010011 | SELECOM\*50 cpr 5 mg | FULTON MEDICINALI SpA | Autorizzata |
| 025462019 | JUMEX\*50 cpr 5 mg | CHIESI ITALIA SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

Il testo del foglio illustrativo AIFA con avvertenze e controindicazioni non è disponibile: si rimanda al foglio illustrativo per le informazioni di sicurezza complete.

- **Controindicazioni suggerite dal grafo di conoscenza** (non derivate dal testo del foglio illustrativo): atrofia multisistemica, ipotensione ortostatica, sindrome da tachicardia posturale ortostatica, malattia renale, malattia epatica, malattia della colecisti, disturbo bipolare e disturbi affettivi maggiori, disturbi psicotici (inclusi disturbi schizofreniformi e schizoaffettivi), feocromocitoma e paraganglioma simpatico, arresto cardiaco improvviso, malattie della conduzione cardiaca, melanoma, tumori (duodeno, intestino tenue, cuore, surrene), discinesia tardiva e discinesia linguo-facio-buccale. È rilevante che l'elenco comprenda i disturbi psicotici, cioè proprio l'area della nuova indicazione prevista: questo punto richiede una valutazione attenta.
- **Interazioni**: la selegilina agisce su MAO-A e MAO-B. Per le possibili interazioni da inibizione delle MAO si raccomandano cautele con farmaci serotoninergici e simpaticomimetici, oltre che con gli antipsicotici in associazione.

---

## Conclusione e prossimi passi

**Decisione: Proceed with Guardrails** (solo come domanda di ricerca; per le altre tre previsioni: Hold)

**Motivazione:**
- Per la schizofrenia esistono un piccolo studio randomizzato completato (early Phase 1, n=70) e diversi RCT più datati sui sintomi negativi, oltre a una meta-analisi recente, ma i risultati non sono forniti nei dati compilati e non c'è conferma da studi di fase 2/3. L'evidenza è di livello L3: un segnale che genera ipotesi, non un beneficio dimostrato.

**Per procedere sono necessari:**
- Recupero e analisi dei risultati di NCT00456976 e degli RCT già pubblicati (PMID 15677608, 17972359, 10587287), con una sintesi quantitativa dell'effetto sui sintomi negativi
- Testo del foglio illustrativo AIFA (avvertenze e controindicazioni), attualmente mancante e che blocca la valutazione di sicurezza
- Dati sul meccanismo d'azione da DrugBank
- Piano di monitoraggio della sicurezza per le interazioni da inibizione delle MAO e per l'uso con antipsicotici, tenendo conto della controindicazione segnalata nel grafo per i disturbi psicotici
- Chiarimento dello stato regolatorio

<!-- review:begin it-lic-20261106-selegiline-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Chiarimento dello stato regolatorio, dato che tutte le autorizzazioni italiane risultano cancellate» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-selegiline-1 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «dato che tutte le autorizzazioni italiane risultano cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Zelapar (selegiline hydrochloride) prescribing information, Bausch Health US, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=380d7717-2a79-42f3-a712-efe5e7696ba0) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

