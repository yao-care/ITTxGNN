---
layout: default
title: Lanreotide
parent: Solo previsione del modello (L5)
nav_order: 256
evidence_level: L5
indication_count: 5
last_modified_at: 2026-11-24
monitor_inn: "LANREOTIDE"
predicted_indications: ["hypertrichosis (disease)", "malformation syndrome with odontal and/or periodontal component", "syndrome with a Dandy-Walker malformation as major feature", "isolated genetic hair shaft abnormality", "Ambras type hypertrichosis universalis congenita"]
description: "Lanreotide: nuova indicazione prevista, Ipertricosi (hypertrichosis (disease)) (livello di evidenza L5). In Italia, confezioni AIFA: 6 (autorizzate: 6)"
---

# Lanreotide
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **5** 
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

## Lanreotide: Ipertricosi (hypertrichosis (disease))
{: .text-alpha }

## Sintesi in una frase

Lanreotide è un analogo della somatostatina, originariamente utilizzato per il trattamento di acromegalia, iperpituitarismo e gigantismo ipofisario.
Il modello TxGNN ne prevede una possibile efficacia nell'**ipertricosi**, ma al momento **non risulta alcuna sperimentazione clinica né alcuna pubblicazione** a sostegno di questa ipotesi: la previsione si basa unicamente sul modello.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Ipertricosi (hypertrichosis (disease)) |
| Punteggio di predizione TxGNN | 0.9997 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 6 su 6) |
| Numero di autorizzazioni | 6 (valide: 6) |
| Decisione raccomandata | Hold |

## Perché questa previsione è plausibile?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Lanreotide (traduzione non ufficiale): «Lanreotide, il componente attivo di SOMATULINE DEPOT, è un analogo octapeptidico della somatostatina naturale. Si ritiene che il meccanismo d'azione di lanreotide sia simile a quello della somatostatina naturale.» Testo originale in inglese: "Lanreotide, the active component of SOMATULINE DEPOT is an octapeptide analog of natural somatostatin. The mechanism of action of lanreotide is believed to be similar to that of natural somatostatin." ([DailyMed: Somatuline Depot (lanreotide acetate) prescribing information, Ipsen Biopharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e4a41fd-a753-4362-87ee-8cc56ed3660d), versione del 2024-10-11; consultato il 2026-11-19). Sulla base delle conoscenze generali, lanreotide è un analogo della somatostatina che agisce sui recettori SSTR2 e SSTR5, riducendo la secrezione dell'ormone della crescita (GH) e dell'IGF-1. Questa efficacia è nota nell'acromegalia.

Un legame ipotetico con l'ipertricosi potrebbe essere che una ridotta segnalazione GH/IGF-1 influenzi la crescita del follicolo pilifero. L'ipertricosi è inoltre un noto effetto avverso di alcuni agenti che aumentano l'attività dell'IGF-1. Si tratta tuttavia di un'ipotesi speculativa, che non dimostra un beneficio terapeutico.

Le altre indicazioni previste di rango più basso (sindrome con componente dentale/parodontale, sindromi con malformazione di Dandy-Walker, anomalie genetiche isolate del fusto del pelo, ipertricosi universale congenita tipo Ambras) mostrano un legame ancora più debole: si tratta per lo più di disturbi genetici dello sviluppo, per i quali non è dimostrato alcun meccanismo con cui lanreotide possa agire. I punteggi elevati riflettono verosimilmente la vicinanza nella rete di conoscenza (fenotipi o geni condivisi) più che una reale base farmacologica.

## Evidenza dagli studi clinici

Attualmente non risultano studi clinici registrati correlati.

## Evidenza dalla letteratura

Attualmente non è disponibile letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 048001022 | MYRELEZ\*1 siringa SC 90 mg + ago con dispositivo di sicurezza | AMDIPHARM LTD | Autorizzata |
| 029399122 | IPSTYL\*1 siringa SC 90 mg | IPSEN SpA | Autorizzata |
| 029399110 | IPSTYL\*1 siringa SC 60 mg | IPSEN SpA | Autorizzata |
| 048001010 | MYRELEZ\*1 siringa SC 60 mg + ago con dispositivo di sicurezza | AMDIPHARM LTD | Autorizzata |
| 048001034 | MYRELEZ\*1 siringa SC 120 mg + ago con dispositivo di sicurezza | AMDIPHARM LTD | Autorizzata |
| 029399134 | IPSTYL\*1 siringa SC 120 mg | IPSEN SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

Le forme farmaceutiche e il testo delle indicazioni approvate non sono disponibili nei dati compilati.

<!-- review:begin it-lic-20261106-lanreotide-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «È presente una sesta autorizzazione cancellata (MYRELEZ 120 mg, n. 048001034, Amdipharm Ltd). Le forme farmaceutiche e il testo delle indicazioni approvate non sono disponibili nei dati compilati.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lanreotide-1 -->

## Considerazioni sulla sicurezza

- **Condizioni associate a controindicazione nel grafo di conoscenza** (non si tratta del testo del foglio illustrativo): ipertensione, malattie epatiche, malattie della colecisti, colelitiasi/colecistolitiasi/coledocolitiasi, iperglicemia, ipoglicemia, ipotiroidismo (incluso mixedema e ipotiroidismo congenito) e compromissione della funzione renale.
- **Interazioni farmacologiche**: nei dati compilati risultano 100 interazioni, tra cui quelle di livello moderato mostrate con antidiabetici: acarbosio, albiglutide, alogliptin, metformina, pioglitazone, canagliflozin, clorpropamide, dapagliflozin, dulaglutide, empagliflozin, linagliptin, glimepiride, semaglutide e diverse insuline (aspart, degludec, detemir, glargine, glulisina, umana isofano e regolare). È quindi necessario un attento monitoraggio della glicemia in caso di uso concomitante.

Per le avvertenze e le controindicazioni ufficiali si rimanda al foglio illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per l'ipertricosi (punteggio 0,9997) si basa solo sul modello, senza studi clinici né pubblicazioni (livello L5).

<!-- review:begin it-lic-20261106-lanreotide-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione per l'ipertricosi (punteggio 0,9997) si basa solo sul modello, senza studi clinici né pubblicazioni (livello L5). Inoltre, tutte le autorizzazioni italiane sono cancellate e le informazioni di sicurezza ufficiali non sono state acquisite.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-lanreotide-2 -->

**Per procedere sono necessari:**
- Acquisizione del foglio illustrativo AIFA (avvertenze e controindicazioni), necessaria per lo screening di sicurezza
- Dati sul meccanismo d'azione da DrugBank
- Revisione sistematica della letteratura sul ruolo di GH/IGF-1 nella crescita del follicolo pilifero e sull'ipertricosi
- Dati preclinici o un piccolo studio esplorativo che ne verifichino la plausibilità biologica

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «È presente una sesta autorizzazione cancellata (MYRELEZ 120 mg, n. 048001034, Amdipharm Ltd)» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Inoltre, tutte le autorizzazioni italiane sono cancellate e le informazioni di sicurezza ufficiali non sono state acquisite» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Somatuline Depot (lanreotide acetate) prescribing information, Ipsen Biopharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=6e4a41fd-a753-4362-87ee-8cc56ed3660d) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

