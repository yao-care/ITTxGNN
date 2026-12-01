---
layout: default
title: Cyanocobalamin
parent: Solo previsione del modello (L5)
nav_order: 130
evidence_level: L5
indication_count: 1
monitor_inn: "Cyanocobalamin"
predicted_indications: ["biotin metabolic disease"]
last_modified_at: 2026-11-24
description: "Cyanocobalamin: nuova indicazione prevista, Malattia del metabolismo della biotina (biotin metabolic disease) (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Cyanocobalamin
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

## Cianocobalamina: vitamina B12 idrosolubile → malattia del metabolismo della biotina (biotin metabolic disease)
{: .text-alpha }

## Sintesi

La cianocobalamina è una forma di vitamina B12. Il modello TxGNN ne predice una possibile efficacia per la **malattia del metabolismo della biotina (biotin metabolic disease)**. A sostegno di questa direzione non risulta alcuno studio clinico registrato e vi è **una sola pubblicazione**, una rassegna sulla produzione biotecnologica di vitamine che non riguarda il trattamento della malattia.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione predetta | Malattia del metabolismo della biotina (biotin metabolic disease) |
| Punteggio di predizione TxGNN | 0,9960 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

## Perché questa predizione potrebbe essere ragionevole?

Secondo la sezione «Clinical Pharmacology» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Cyanocobalamin (traduzione non ufficiale): «FARMACOLOGIA CLINICA La vitamina B12 è essenziale per la crescita, la riproduzione cellulare, l'ematopoiesi e la sintesi delle nucleoproteine e della mielina.» Testo originale in inglese: "CLINICAL PHAMRACOLOGY Vitamin B12 is essential to growth, cell reproduction, hematopoiesis, and nucleoprotein and myelin synthesis." ([DailyMed: cyanocobalamin prescribing information, SOLA Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e559c6c8-2973-77fb-e053-2995a90af43d), versione del 2025-12-08; consultato il 2026-11-19). Si sa che è una vitamina idrosolubile del gruppo B, come la biotina.

Esiste una possibile vicinanza biologica: entrambe le vitamine fungono da cofattori in reazioni di carbossilazione e di mutasi. La vitamina B12 serve alla metilmalonil-CoA mutasi, mentre la propionil-CoA carbossilasi, enzima biotina-dipendente, opera nella stessa via di catabolismo del propionato. Si tratta tuttavia soltanto di un'inferenza di prossimità tra vie metaboliche.

La cianocobalamina non corregge il deficit di biotinidasi né quello di olocarbossilasi sintetasi, che si trattano con la supplementazione di biotina. L'alto punteggio del modello riflette probabilmente la vicinanza tra vitamine e cofattori nella rete di dati, non un rapporto terapeutico dimostrato.

## Evidenze dagli studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [1368195](https://pubmed.ncbi.nlm.nih.gov/1368195/) | 1992 | Rassegna | Journal of Chemical Technology and Biotechnology | Rassegna sulla produzione biotecnologica di vitamine, coenzimi e biofattori correlati; tratta i processi produttivi, non il trattamento della malattia del metabolismo della biotina |

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 003785033 | DOBETIN\*5 fiale SC IM 1.000 mcg 1 ml | ANGELINI SpA | Autorizzata |
| 003785058 | DOBETIN\*orale gtt 15 ml 20 mcg/ml | ANGELINI SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

**Interazioni farmacologiche:** dalla ricerca risultano 100 interazioni. Tra quelle elencate, la maggior parte è di livello minore, in particolare con gli antiacidi e gli inibitori di pompa o H2-antagonisti:
- Famotidina, ranitidina, cimetidina, nizatidina (livello minore)
- Omeprazolo, esomeprazolo, lansoprazolo, dexlansoprazolo, rabeprazolo, pantoprazolo (livello minore)
- Cloruro di potassio (livello minore)

Per altre associazioni (glimepiride, metformina, acarbosio, rosiglitazone, morfina, mesalazina, doxiciclina, sucralfato) il livello di gravità non è classificato.

Per avvertenze e controindicazioni si rimanda al foglietto illustrativo.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
La predizione si basa solo su un punteggio elevato del modello, senza studi clinici e con una sola rassegna non pertinente alla malattia. Il trattamento standard è la biotina, e la cianocobalamina non ne corregge il difetto di base.

**Per procedere occorre:**
- Dati sul meccanismo d'azione della cianocobalamina
- Studi o evidenze che affrontino direttamente la malattia del metabolismo della biotina
- Avvertenze e controindicazioni dal foglietto illustrativo AIFA
- Verifica dello stato delle autorizzazioni e delle indicazioni approvate nei dati locali

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale); le predizioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: cyanocobalamin prescribing information, SOLA Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=e559c6c8-2973-77fb-e053-2995a90af43d) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

