---
layout: default
title: Rifaximin
parent: Solo previsione del modello (L5)
nav_order: 380
evidence_level: L5
indication_count: 6
last_modified_at: 2026-11-24
description: "Rifaximin: nuova indicazione prevista, Candidiasi orale (livello di evidenza L5). Indicazione originale: Encefalopatia epatica, coma epatico"
monitor_inn: "rifaximin"
predicted_indications: ["oral candidiasis", "commissural lip fistula", "osteoradionecrosis of the mandible", "oral leukoedema", "burning mouth syndrome", "candidiasis"]
---

# Rifaximin
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **6** 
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

## Rifaximina: dall'encefalopatia epatica alla candidiasi orale
{: .text-alpha }

## Riepilogo in una frase

La rifaximina è un antibiotico orale non assorbibile, originariamente usato per l'encefalopatia epatica e il coma epatico.
Il modello TxGNN la predice come potenzialmente efficace per la **candidiasi orale**, ma il supporto è **molto debole**: non risultano **sperimentazioni cliniche** e l'unica pubblicazione pertinente segnala un possibile **rischio** (infezioni da *Candida* resistenti alla micafungina), non un beneficio.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Encefalopatia epatica, coma epatico |
| Nuova indicazione prevista | Candidiasi orale |
| Punteggio di predizione TxGNN | 0,9975 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

## Perché questa predizione è (poco) ragionevole?

Secondo le sezioni «Mechanism of Action» e «Microbiology» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Rifaximin (traduzione non ufficiale): «La rifaximina è un farmaco antibatterico. […] La rifaximina è un derivato semisintetico della rifampicina e agisce legandosi alla subunità beta della RNA polimerasi DNA-dipendente batterica, bloccando una delle fasi della trascrizione. Ciò determina l'inibizione della sintesi proteica batterica e di conseguenza inibisce la crescita dei batteri.» Testo originale in inglese: "Rifaximin is an antibacterial drug. […] Rifaximin is a semi-synthetic derivative of rifampin and acts by binding to the beta-subunit of bacterial DNA-dependent RNA polymerase blocking one of the steps in transcription. This results in inhibition of bacterial protein synthesis and consequently inhibits the growth of bacteria." ([DailyMed: Xifaxan (rifaximin) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7afafa63-3236-4212-9589-045db6b01c0b), versione del 2025-08-27; consultato il 2026-11-19). In base alle conoscenze generali, la rifaximina è un antibiotico non assorbito che inibisce la RNA polimerasi batterica; agisce soprattutto a livello intestinale e non ha attività nota contro *Candida*.

Non emerge quindi un legame meccanicistico plausibile con la candidiasi orale. L'alto punteggio proviene dal modello TxGNN (deep learning) e può riflettere similitudini apprese dal modello tra malattie correlate, non evidenze biologiche; inoltre è contraddetto dal segnale clinico disponibile.

Lo studio di coorte disponibile suggerisce anzi un possibile effetto avverso: l'uso di rifaximina nei pazienti sottoposti a trapianto allogenico di cellule staminali emopoietiche è stato associato a infezioni da *Candida* resistenti alla micafungina, probabilmente per alterazione del microbioma intestinale.

Le altre indicazioni previste (fistola commissurale del labbro, osteoradionecrosi della mandibola, leucoedema orale, sindrome della bocca urente) hanno punteggi simili ma nessuna evidenza clinica o bibliografica e nessuna giustificazione meccanicistica. La candidiasi (generica) presenta un quadro analogo di evidenza indiretta e di segnale di rischio.

## Evidenza dalle sperimentazioni cliniche

Al momento non risultano sperimentazioni cliniche correlate registrate.

<!-- review:begin it-lic-20261106-rifaximin-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Entrambe le autorizzazioni risultano cancellate: attualmente non ci sono autorizzazioni valide in Italia.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-rifaximin-1 -->

## Evidenza dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [34180023](https://pubmed.ncbi.nlm.nih.gov/34180023/) | 2021 | Studio di coorte | Annals of Hematology | Nei pazienti sottoposti a trapianto allogenico di cellule staminali, la profilassi con rifaximina è stata associata a infezioni da *Candida* resistenti alla micafungina (segnale di danno, non di beneficio) |

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 025300029 | NORMIX\*12 cpr rivestite 200 mg | ALFASIGMA SpA | Autorizzata |
| 041924046 | TIXTELLER\*56 cpr rivestite 550 mg | ALFASIGMA SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

- **Controindicazioni nel grafo di conoscenza** (non derivate dal foglietto illustrativo): colite da *Clostridium difficile* ed enterocolite necrotizzante perinatale.
- **Interazioni farmacologiche**: sono state individuate 69 interazioni. Tra quelle di livello **maggiore** figura il vaccino vivo contro il colera (*Vibrio cholerae* CVD 103-HgR). Tra quelle di livello **moderato** figurano, ad esempio, ciclosporina, warfarin, tolvaptan, cabozantinib, apalutamide, alpelisib, daclatasvir, ledipasvir ed encorafenib.

Per le avvertenze e le controindicazioni complete, consultare il foglietto illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
Non esiste un meccanismo antifungino plausibile, non ci sono sperimentazioni cliniche e l'unica evidenza disponibile indica un possibile rischio (selezione di *Candida* resistente) anziché un beneficio.

<!-- review:begin it-lic-20261106-rifaximin-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Non esiste un meccanismo antifungino plausibile, non ci sono sperimentazioni cliniche e l'unica evidenza disponibile indica un possibile rischio (selezione di *Candida* resistente) anziché un beneficio. Inoltre, in Italia non vi sono autorizzazioni valide.» Rimosso: il numero o lo stato delle autorizzazioni indicato non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-rifaximin-2 -->

**Per procedere sarebbe necessario:**
- Dati sul meccanismo d'azione e valutazione di un'eventuale attività antifungina o di un effetto indiretto sul microbioma orale
- Estrazione e analisi del foglietto illustrativo AIFA (avvertenze e controindicazioni), attualmente mancante e bloccante per lo screening di sicurezza
- Studi preclinici o clinici specifici che valutino la candidiasi orale come esito, con attenzione al segnale di rischio già osservato

<!-- review:begin it-lic-20261106-rifaximin-3 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Studi preclinici o clinici specifici che valutino la candidiasi orale come esito, con attenzione al segnale di rischio già osservato / Chiarimento dello stato regolatorio in Italia, considerato che tutte le autorizzazioni sono cancellate» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-rifaximin-3 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Entrambe le autorizzazioni risultano cancellate: attualmente non ci sono autorizzazioni valide in Italia» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Inoltre, in Italia non vi sono autorizzazioni valide» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Chiarimento dello stato regolatorio in Italia, considerato che tutte le autorizzazioni sono cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Xifaxan (rifaximin) prescribing information, Cardinal Health 107, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=7afafa63-3236-4212-9589-045db6b01c0b) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

