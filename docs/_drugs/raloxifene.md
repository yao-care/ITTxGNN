---
layout: default
title: Raloxifene
parent: Solo previsione del modello (L5)
nav_order: 372
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Raloxifene: nuova indicazione prevista, Ulcera duodenale (livello di evidenza L5). Indicazione originale: Osteoporosi post-menopausale / osteoporosi"
monitor_inn: "RALOXIFENE"
predicted_indications: ["duodenal ulcer (disease)", "hypoalphalipoproteinemia", "duodenal obstruction", "duodenogastric reflux"]
---

# Raloxifene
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

## Raloxifene: dall'osteoporosi post-menopausale all'ulcera duodenale
{: .text-alpha }

## Sintesi in una frase

Il raloxifene è un modulatore selettivo dei recettori degli estrogeni (SERM), utilizzato originariamente per il trattamento dell'osteoporosi post-menopausale.
Il modello TxGNN ne prevede una possibile efficacia nell'**ulcera duodenale** (punteggio molto alto, 0,9972), ma finora **non risultano studi clinici né pubblicazioni** a sostegno di questa ipotesi: si tratta di una predizione puramente computazionale.

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Osteoporosi post-menopausale / osteoporosi |
| Nuova indicazione prevista | Ulcera duodenale |
| Punteggio di predizione TxGNN | 0,9972 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 4) |
| Numero di autorizzazioni | 4 (valide: 2) |
| Decisione raccomandata | Hold |

Nota: l'indicazione originale non è ricavabile dai testi delle indicazioni autorizzate AIFA, che non sono disponibili nei dati compilati.

## Perché questa predizione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Raloxifene (traduzione non ufficiale): «Raloxifene è un agonista/antagonista degli estrogeni, comunemente definito modulatore selettivo del recettore degli estrogeni (SERM). Le azioni biologiche di raloxifene sono in gran parte mediate dal legame con i recettori degli estrogeni. Tale legame determina l'attivazione delle vie estrogeniche in alcuni tessuti (agonismo) e il blocco delle vie estrogeniche in altri (antagonismo).» Testo originale in inglese: "Raloxifene is an estrogen agonist/antagonist, commonly referred to as a selective estrogen receptor modulator (SERM). The biological actions of raloxifene are largely mediated through binding to estrogen receptors. This binding results in activation of estrogenic pathways in some tissues (agonism) and blockade of estrogenic pathways in others (antagonism)." ([DailyMed: Evista (raloxifene hydrochloride) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fcaaa6dc-74e8-4fb8-800c-5574bf0f8de9), versione del 2026-02-11; consultato il 2026-11-19). Sulla base delle conoscenze generali, il raloxifene è un SERM con attività agonista estrogenica sull'osso e antagonista a livello di mammella e utero. La sua efficacia nell'osteoporosi post-menopausale è consolidata.

Non esiste un meccanismo stabilito che colleghi il raloxifene alla fisiopatologia dell'ulcera peptica (infezione da *H. pylori*, secrezione acida, difesa della mucosa). Un eventuale legame resta speculativo, ad esempio attraverso effetti dei recettori estrogenici sulla protezione della mucosa gastrica o sull'infiammazione. L'assenza dei dati sul meccanismo d'azione limita ulteriormente la valutazione.

Il punteggio elevato è quindi, allo stato attuale, l'unico elemento a favore e va interpretato con grande cautela.

### Altre predizioni del modello (tutte di livello L5, decisione Hold)

| Rango | Indicazione prevista | Punteggio TxGNN | Considerazioni |
|------|------|------|------|
| 2 | Ipoalfalipoproteinemia | 0,9965 | Il raloxifene riduce modestamente LDL-C e fibrinogeno nelle donne in post-menopausa, ma gli effetti sull'HDL-C sono in genere piccoli o neutri; il beneficio non è supportato. |
| 3 | Ostruzione duodenale | 0,9964 | Condizione prevalentemente meccanica/strutturale, gestita per via chirurgica o endoscopica; la predizione è probabilmente un artefatto di prossimità nella rete. |
| 4 | Reflusso duodeno-gastrico | 0,9959 | Disturbo di motilità e funzione pilorica; il raloxifene non ha azione procinetica, chelante dei sali biliari o di protezione mucosale nota. |

## Evidenze da studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

Attualmente non risulta alcuna letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 040742025 | RALOXIFENE\*28 cpr rivestite 60 mg | SANDOZ SpA | Autorizzata |
| 034153027 | EVISTA\*28 cpr rivestite 60 mg | SUBSTIPHARM | Autorizzata |
| 034154017 | OPTRUMA\*14 cpr rivestite 60 mg | ELI LILLY NEDERLAND BV | Non più autorizzata |
| 034154029 | OPTRUMA\*28 cpr rivestite 60 mg | ELI LILLY NEDERLAND BV | Non più autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.
«Non più autorizzata»: la confezione non figura più nell'elenco AIFA delle confezioni autorizzate.

<!-- licenses:end -->

Tutte le autorizzazioni sono monocomponente.

<!-- review:begin it-lic-20261106-raloxifene-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Tutte e quattro le autorizzazioni sono monocomponente e risultano cancellate: al momento non vi sono autorizzazioni valide in Italia.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-raloxifene-1 -->

## Considerazioni sulla sicurezza

I dati sulle controindicazioni derivano dal grafo di conoscenza (non dal testo del foglio illustrativo). Il raloxifene risulta associato alle seguenti condizioni:

- **Cardiovascolari e tromboembolici**: ipertensione/disturbo ipertensivo, fibrillazione atriale, tromboflebite, embolia polmonare, trombofilia, sindrome da anticorpi antifosfolipidi, occlusione dell'arteria retinica, coronaropatia
- **Cerebrovascolari**: ictus, disturbo cerebrovascolare, infarto cerebrale, attacco ischemico transitorio, insufficienza vertebro-basilare, suscettibilità all'ictus ischemico
- **Epatiche e biliari**: epatopatia, malattia della colecisti
- **Metaboliche e renali**: ipertrigliceridemia, compromissione della funzione renale

**Interazioni farmacologiche**: la ricerca ha individuato 100 interazioni potenziali (fonte DDInter), tutte con livello di gravità non classificato ("Unknown"). Tra quelle elencate figurano calcitriolo, pantoprazolo, glimepiride, mesalazina, doxiciclina, clotrimazolo, morfina, metformina, omeprazolo, lansoprazolo, sucralfato, rosiglitazone, vancomicina, lattulosio, triamcinolone, simvastatina, nistatina, nateglinide, scopolamina e tetraciclina. La rilevanza clinica di queste interazioni va verificata.

Per avvertenze e controindicazioni ufficiali, consultare il foglio illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La predizione si basa unicamente su un punteggio computazionale elevato, senza studi clinici, letteratura o un meccanismo plausibile che colleghi il raloxifene all'ulcera duodenale.

<!-- review:begin it-lic-20261106-raloxifene-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La predizione si basa unicamente su un punteggio computazionale elevato, senza studi clinici, letteratura o un meccanismo plausibile che colleghi il raloxifene all'ulcera duodenale. Inoltre, in Italia non vi sono autorizzazioni valide e il profilo di sicurezza (rischio tromboembolico e cerebrovascolare) è rilevante.» Rimosso: il numero o lo stato delle autorizzazioni indicato non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-raloxifene-2 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (MOA) del raloxifene
- Il foglio illustrativo AIFA con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- Una revisione sistematica della letteratura su raloxifene e patologie gastroduodenali (e, per il rango 2, sul profilo lipidico/HDL)
- Una valutazione del rapporto beneficio-rischio, considerando il rischio tromboembolico e cerebrovascolare
- Una verifica della possibilità di commercializzazione

<!-- review:begin it-lic-20261106-raloxifene-3 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Una verifica della possibilità di commercializzazione, dato che tutte le autorizzazioni italiane sono cancellate» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-raloxifene-3 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «e risultano cancellate: al momento non vi sono autorizzazioni valide in Italia» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Inoltre, in Italia non vi sono autorizzazioni valide e il profilo di sicurezza (rischio tromboembolico e cerebrovascolare) è rilevante» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «dato che tutte le autorizzazioni italiane sono cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Evista (raloxifene hydrochloride) prescribing information, Eli Lilly and Company](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fcaaa6dc-74e8-4fb8-800c-5574bf0f8de9) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

