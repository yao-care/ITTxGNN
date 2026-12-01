---
layout: default
title: Itraconazole
parent: Prove moderate (L3-L4)
nav_order: 247
evidence_level: L4
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "itraconazole"
predicted_indications: ["pneumocystosis"]
description: "Itraconazole: nuova indicazione prevista, Pneumocistosi (pneumocystosis) (livello di evidenza L4). In Italia, confezioni AIFA: 10 (autorizzate: 10)"
---

# Itraconazole
{: .fs-9 }

Livello di evidenza: **L4** | Indicazioni previste: **1** 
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

## Itraconazole: Pneumocistosi (pneumocystosis)
{: .text-alpha }

## Sintesi in una frase

L'itraconazolo è un antimicotico azolico, usato originariamente per candidosi (esofagea, disseminata, candidemia), istoplasmosi, aspergillosi, blastomicosi, coccidioidomicosi, sporotricosi, fusariosi e piedra bianca/nera.
Il modello TxGNN lo predice come potenzialmente efficace per la **pneumocistosi**, con un punteggio elevato (0,9934).
Il supporto è però debole: **nessuno studio clinico registrato** e **20 pubblicazioni** per lo più generiche (revisioni e casi clinici) che non dimostrano un'efficacia diretta.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione predetta | Pneumocistosi (pneumocystosis) |
| Punteggio di predizione TxGNN | 0.9934 |
| Livello di evidenza | L4 (secondo la classificazione del dossier; nessuno studio clinico, solo revisioni e dati indiretti) |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 10 su 10) |
| Numero di autorizzazioni | 10 (valide: 10) |
| Decisione raccomandata | Hold |

## Perché questa predizione è plausibile?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Itraconazole (traduzione non ufficiale): «Studi in vitro hanno dimostrato che itraconazolo inibisce la sintesi dell'ergosterolo dipendente dal citocromo P450, che è un componente vitale delle membrane cellulari fungine.» Testo originale in inglese: "In vitro studies have demonstrated that itraconazole inhibits the cytochrome P450-dependent synthesis of ergosterol, which is a vital component of fungal cell membranes." ([DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0), versione del 2026-07-13; consultato il 2026-11-19). In base alle conoscenze generali, l'itraconazolo inibisce la lanosterolo 14-alfa-demetilasi fungina (CYP51), bloccando la sintesi dell'ergosterolo, componente essenziale della membrana dei funghi.

Qui sta il punto critico: *Pneumocystis jirovecii* non possiede ergosterolo nella membrana e utilizza invece colesterolo. Il meccanismo azolico non è quindi biologicamente ben adatto a questo organismo. Il punteggio elevato di TxGNN riflette probabilmente la vicinanza, nella rete di conoscenza, ad altre indicazioni fungine (istoplasmosi, aspergillosi, candidosi) più che un meccanismo validato.

Inoltre, la terapia standard della pneumocistosi (trimetoprim-sulfametossazolo, pentamidina, atovaquone) è consolidata, per cui il bisogno clinico non soddisfatto che giustificherebbe un riposizionamento è limitato.

## Evidenze da studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

Sono riportate le pubblicazioni più pertinenti, con priorità a studi randomizzati, poi revisioni e case report. Nessuna dimostra l'efficacia dell'itraconazolo nella pneumocistosi.

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [11737382](https://pubmed.ncbi.nlm.nih.gov/11737382/) | 2001 | Studio di fase III randomizzato in doppio cieco vs placebo (tipo non ancora classificato nel dossier) | HIV Medicine | Itraconazolo in capsule per la prevenzione delle infezioni fungine profonde in pazienti HIV immunodepressi; non riguarda specificamente la pneumocistosi |
| [21973267](https://pubmed.ncbi.nlm.nih.gov/21973267/) | 2011 | Revisione | Clinical Pharmacokinetics | Penetrazione degli antinfettivi (inclusi gli antimicotici) nel liquido di rivestimento epiteliale polmonare |
| [21418688](https://pubmed.ncbi.nlm.nih.gov/21418688/) | 2010 | Revisione | BMJ Clinical Evidence | Profilassi primaria e secondaria delle infezioni opportunistiche in HIV |
| [15250025](https://pubmed.ncbi.nlm.nih.gov/15250025/) | 2004 | Revisione | Clinical Infectious Diseases | Profilassi antimicrobica nella neutropenia febbrile; il trimetoprim-sulfametossazolo è molto efficace contro la polmonite da *P. carinii* |
| [2121456](https://pubmed.ncbi.nlm.nih.gov/2121456/) | 1990 | Revisione | Drugs | Terapia e profilassi delle infezioni protozoarie sistemiche, inclusa *P. carinii* |
| [8016481](https://pubmed.ncbi.nlm.nih.gov/8016481/) | 1993 | Revisione | Seminars in Respiratory Infections | Infezioni dopo trapianto di polmone |
| [8397916](https://pubmed.ncbi.nlm.nih.gov/8397916/) | 1993 | Revisione | Current Clinical Topics in Infectious Diseases | Profilassi e trattamento delle infezioni nei pazienti sottoposti a trapianto di midollo osseo |
| [2233233](https://pubmed.ncbi.nlm.nih.gov/2233233/) | 1990 | Serie di casi/revisione | Medicine | Istoplasmosi disseminata nell'AIDS: quadro clinico, diagnosi e trattamento |
| [26036497](https://pubmed.ncbi.nlm.nih.gov/26036497/) | 2015 | Coorte | Transplantation Proceedings | Infezioni fungine invasive dopo trapianto di rene (esperienza di un centro) |
| [36891307](https://pubmed.ncbi.nlm.nih.gov/36891307/) | 2023 | Case report e revisione | Frontiers in Immunology | Coinfezione da *Talaromyces marneffei* e *P. jirovecii* in un bambino con mutazione di STAT1 |

## Informazioni sul mercato italiano

Il testo dell'indicazione approvata e la forma farmaceutica non sono disponibili nei dati compilati.

<!-- review:begin it-lic-20261106-itraconazole-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Tutte le autorizzazioni sono cancellate. Il testo dell'indicazione approvata e la forma farmaceutica non sono disponibili nei dati compilati.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-itraconazole-1 -->

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 035899018 | ITRACONAZOLO\*8 cps 100 mg | SANDOZ SpA | Autorizzata |
| 036377012 | ITRACONAZOLO\*8 cps 100 mg | TEVA ITALIA Srl | Autorizzata |
| 044757146 | ITRAGERM\*8 cps 50 mg | ISDIN Srl | Autorizzata |
| 037080037 | ITRACONAZOLO\*8 cps 100 mg | EG SpA | Autorizzata |
| 027814019 | TRIASPORIN\*8 cps 100 mg | ITALFARMACO SpA | Autorizzata |
| 027808017 | SPORANOX\*8 cps 100 mg | JANSSEN CILAG SpA | Autorizzata |
| 027814021 | TRIASPORIN\*orale soluz 150 ml 10 mg/ml | ITALFARMACO SpA | Autorizzata |
| 035874015 | ITRACONAZOLO\*8 cps 100 mg | DOC GENERICI Srl | Autorizzata |
| 036010015 | TRAZER\*8 cps 100 mg | S.F. GROUP Srl | Autorizzata |
| 037122049 | ITRACONAZOLO\*8 cps 100 mg | MYLAN SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni di sicurezza

I dati di sicurezza tratti dal foglio illustrativo AIFA non sono disponibili; si rimanda al foglio illustrativo.

- **Condizioni associate a controindicazione nel knowledge graph** (archi farmaco-malattia di PrimeKG, non testo di scheda tecnica): sindrome del QT lungo (anche familiare), torsade de pointes, scompenso cardiaco congestizio, cardiomiopatie (inclusa ipertrofica), cardiopatia ischemica e coronaropatia, valvulopatie, fibrosi endomiocardica, epatopatie e danno epatico da farmaci, nefropatie e insufficienza renale, BPCO, neuropatia periferica, ipocalcemia/ipercalcemia e nefrocalcinosi, deficit di potassio, acloridria, disturbi della vista e della vista (cecità), ipoacusia.
- **Interazioni farmacologiche**: 295 interazioni rilevate. Tra quelle mostrate, di livello **maggiore**: loperamide, triamcinolone, budesonide. Di livello **moderato**: famotidina, ranitidina, cimetidina, omeprazolo, rabeprazolo, idrocortisone, desametasone, betametasone, alosetron, aprepitant. Di livello **minore**: metformina, pioglitazone, clorpropamide, amfotericina B.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
- Manca qualsiasi studio clinico, la letteratura è indiretta e il meccanismo azolico non è adatto a *Pneumocystis* (privo di ergosterolo). Le terapie standard sono ben consolidate e il punteggio TxGNN elevato sembra riflettere la prossimità ad altre micosi più che un'efficacia reale.

<!-- review:begin it-lic-20261106-itraconazole-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Le terapie standard sono ben consolidate e il punteggio TxGNN elevato sembra riflettere la prossimità ad altre micosi più che un'efficacia reale. / Tutte le autorizzazioni italiane sono cancellate e il profilo di sicurezza (cardiaco, epatico, numerose interazioni) richiede cautela.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-itraconazole-2 -->

**Per procedere sarebbero necessari:**
- Dati sul meccanismo d'azione (MOA) e su un eventuale bersaglio in *Pneumocystis*
- Dati preclinici *in vitro*/*in vivo* sull'attività contro *P. jirovecii*
- Testo del foglio illustrativo AIFA (avvertenze e controindicazioni), attualmente un vuoto bloccante per la valutazione di sicurezza
- Chiarimento dello stato regolatorio
- Giustificazione del vantaggio rispetto a trimetoprim-sulfametossazolo, pentamidina e atovaquone

<!-- review:begin it-lic-20261106-itraconazole-3 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Chiarimento dello stato regolatorio, dato che non esistono autorizzazioni valide in Italia» Rimosso: il numero o lo stato delle autorizzazioni indicato non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-itraconazole-3 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Tutte le autorizzazioni sono cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Tutte le autorizzazioni italiane sono cancellate e il profilo di sicurezza (cardiaco, epatico, numerose interazioni) richiede cautela» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «dato che non esistono autorizzazioni valide in Italia» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Sporanox (itraconazole) prescribing information, Janssen Pharmaceuticals, Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a4d555fa-787c-40fb-bb7d-b0d4f7318fd0) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

