---
layout: default
title: Vildagliptin
parent: Solo previsione del modello (L5)
nav_order: 464
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Vildagliptin: nuova indicazione prevista, Sindrome della persona rigida classica (livello di evidenza L5). Indicazione originale: Diabete mellito di tipo 2"
monitor_inn: "VILDAGLIPTIN"
predicted_indications: ["classic stiff person syndrome", "focal stiff limb syndrome", "thiamine-responsive dysfunction syndrome", "opsismodysplasia", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
---

# Vildagliptin
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **9** 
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

## Vildagliptin: dal diabete mellito di tipo 2 alla sindrome della persona rigida classica
{: .text-alpha }

## Sintesi

Vildagliptin è un inibitore della dipeptidil peptidasi-4 (DPP-4), utilizzato originariamente nel trattamento del diabete mellito di tipo 2.
Il modello TxGNN (deep learning) lo indica come possibile candidato per la **sindrome della persona rigida classica** (*classic stiff person syndrome*, punteggio 0.9988), ma per questa indicazione non esistono **sperimentazioni cliniche né pubblicazioni** a supporto: la previsione proviene solo dal modello.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Diabete mellito di tipo 2 |
| Nuova indicazione prevista | Sindrome della persona rigida classica |
| Punteggio di previsione TxGNN | 0,9988 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 11 su 11) |
| Numero di autorizzazioni | 11 (valide: 11) |
| Decisione raccomandata | Hold |

## Perché questa previsione è (poco) plausibile?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Vildagliptin è (traduzione non ufficiale): «Inibitore della dipeptidil peptidasi IV». Testo originale in inglese: "Dipeptidyl peptidase IV inhibitor" ([ChEMBL CHEMBL142703 (vildagliptin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL142703), CC BY-SA 3.0; consultato il 2026-11-19). Sulla base delle informazioni note, vildagliptin appartiene alla classe degli inibitori della DPP-4, la sua efficacia nel diabete di tipo 2 è consolidata e agisce aumentando i livelli di GLP-1 e GIP attivi.

La sindrome della persona rigida è un disturbo neurologico autoimmune, tipicamente associato agli anticorpi anti-GAD65. Non è stato stabilito alcun meccanismo plausibile che colleghi l'inibizione della DPP-4 a questa malattia. Eventuali effetti immunomodulatori di vildagliptin in questo contesto sono puramente speculativi.

Il punteggio elevato (0.9988) proviene dal modello TxGNN (deep learning) e può riflettere somiglianze apprese dal modello tra malattie correlate (la sindrome è spesso associata al diabete autoimmune), non un'evidenza biologica o clinica indipendente. Va notato che anche la forma focale (*focal stiff limb syndrome*) riceve esattamente lo stesso punteggio (0.9988).

## Evidenza dalle sperimentazioni cliniche

Attualmente non risultano sperimentazioni cliniche registrate correlate.

## Evidenza dalla letteratura

Attualmente non è disponibile letteratura correlata.

## Informazioni sul mercato italiano

Il farmaco è in commercio, con 11 autorizzazioni valide su 11; il testo dell'indicazione approvata e la forma farmaceutica non sono riportati nei dati compilati.

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 045976065 | VILDAGLIPTIN\*56 cpr 50 mg | TEVA B.V. | Autorizzata |
| 050102021 | VILDAGLIPTIN\*56 cpr 50 mg | PHARMACARE Srl | Autorizzata |
| 044763050 | VILDAGLIPTIN\*56 cpr rivestite 50 mg | SANDOZ SpA | Autorizzata |
| 038144059 | GALVUS\*56 cpr 50 mg | NOVARTIS EUROPHARM LTD | Autorizzata |
| 047877042 | VILDAGLIPTIN\*56 cpr 50 mg | ACCORD HEALTHCARE SLU | Autorizzata |
| 048636029 | VILDAGLIPTIN\*56 cpr 50 mg | DOC GENERICI Srl | Autorizzata |
| 047317021 | VILDAGLIPTIN\*56 cpr 50 mg | AUROBINDO PHARMA ITALIA Srl | Autorizzata |
| 048948032 | VILDAGLIPTIN\*56 cpr 50 mg | TOWA PHARMACEUTICAL SpA | Autorizzata |
| 045209044 | VILDAGLIPTIN\*56 cpr 50 mg | KRKA D.D.NOVO MESTO | Autorizzata |
| 048318051 | VILDAGLIPTIN\*56 cpr 50 mg | MYLAN SpA | Autorizzata |
| 047916135 | VILDAGLIPTIN\*56 cpr 50 mg | EG SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni di sicurezza

Per le informazioni di sicurezza (avvertenze, controindicazioni e interazioni) si rimanda al foglietto illustrativo.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
- La previsione per la sindrome della persona rigida è solo computazionale (L5), senza alcuno studio clinico o pubblicazione, e non esiste un meccanismo biologico plausibile.

<!-- review:begin it-lic-20261106-vildagliptin-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione per la sindrome della persona rigida è solo computazionale (L5), senza alcuno studio clinico o pubblicazione, e non esiste un meccanismo biologico plausibile. / Il prodotto non ha attualmente autorizzazioni valide in Italia, il che limita ulteriormente l'accessibilità pratica.» Rimosso: il numero o lo stato delle autorizzazioni indicato non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-vildagliptin-1 -->

**Per procedere sarebbe necessario:**
- Un razionale meccanicistico credibile tra inibizione della DPP-4 e patogenesi autoimmune della sindrome (anti-GAD65), supportato da dati preclinici.
- Dati sul meccanismo d'azione e sulla sicurezza (avvertenze e controindicazioni dal foglietto illustrativo AIFA).
- Una verifica della situazione regolatoria delle 11 autorizzazioni valide.

**Nota su un'altra indicazione:** per il **diabete mellito di tipo 1** esiste evidenza clinica di livello L2 per vildagliptin. Comprende studi di fase 2 completati (tra cui rapamicina più vildagliptin sulla funzione β-cellulare, con un RCT pubblicato nel 2021) e uno studio di fase 3 con stato sconosciuto su 44 pazienti. Le prove sono però di piccola dimensione, in parte di tipo meccanicistico, e il disegno in combinazione non isola l'effetto di vildagliptin. Rimane inoltre il segnale di sicurezza di pancreatite da monitorare. Merita quindi di essere valutata separatamente come domanda di ricerca, indipendentemente dall'indicazione principale di questo rapporto.

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Il prodotto non ha attualmente autorizzazioni valide in Italia, il che limita ulteriormente l'accessibilità pratica» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL142703 (vildagliptin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL142703) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

