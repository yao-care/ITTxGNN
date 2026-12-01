---
layout: default
title: Niclosamide
parent: Prove moderate (L3-L4)
nav_order: 319
evidence_level: L4
indication_count: 10
last_modified_at: 2026-11-24
description: "Niclosamide: nuova indicazione prevista, Malattia cardiaca (heart disease) (livello di evidenza L4). Indicazione originale: Non disponibile nei dati compilati"
monitor_inn: "NICLOSAMIDE"
drugbank_id: DB06803
predicted_indications: ["heart disease", "Laubry-Pezzi syndrome", "Pierre Robin syndrome associated with a chromosomal anomaly", "genetic syndromic Pierre Robin syndrome", "partial deletion of the long arm of chromosome 7", "orofacial clefting syndrome", "pulmonary valve disease", "interventricular septum aneurysm", "Jeune syndrome situs inversus", "disorder of fucoglycosan synthesis"]
---

# Niclosamide
{: .fs-9 }

Livello di evidenza: **L4** | Indicazioni previste: **10** 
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

## Niclosamide: Dall'uso antielmintico alla malattia cardiaca
{: .text-alpha }

## Sintesi in una frase

Niclosamide è un antielmintico. Il modello TxGNN ne predice un possibile effetto su **malattia cardiaca** (heart disease), ma a oggi non esistono **sperimentazioni cliniche** e le **14 pubblicazioni** reperite sono quasi tutte studi preclinici, in vitro o indiretti: si tratta di un'ipotesi di ricerca, non di un'indicazione supportata.

<!-- review:begin it-lic-20261106-niclosamide-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Niclosamide è un antielmintico, la cui unica autorizzazione italiana censita (Yomesan) risulta cancellata.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-niclosamide-1 -->

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non disponibile nei dati compilati (il testo dell'indicazione della licenza è vuoto; il farmaco è noto come antielmintico) |
| Nuova indicazione predetta | Malattia cardiaca (heart disease) |
| Punteggio di predizione TxGNN | 0,9988 |
| Livello di evidenza | L4 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

## Perché questa predizione può essere ragionevole?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Niclosamide è (traduzione non ufficiale): «Inibitore del DNA». Testo originale in inglese: "DNA inhibitor" ([ChEMBL CHEMBL1448 (niclosamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1448), CC BY-SA 3.0; consultato il 2026-11-19). Niclosamide è un antielmintico noto, presente nell'elenco dei farmaci essenziali dell'OMS, ma il suo uso è stato interrotto negli Stati Uniti. In letteratura viene descritto come inibitore del fosforilazione ossidativa mitocondriale (disaccoppiante) e modulatore di vie di segnalazione multiple.

Gli studi preclinici offrono un collegamento plausibile con l'ambito cardiovascolare:
- Nel topo, niclosamide ha attenuato lo scompenso cardiaco da sovraccarico pressorio, migliorando la funzione mitocondriale dei cardiomiociti (PMID 34736968).
- Nelle cellule interstiziali valvolari umane ha ridotto la calcificazione tramite inibizione della via AMPK/mTOR (PMID 39515588).
- Sono coinvolte vie come Wnt, STAT3 e mTOR, oltre alla modulazione dei canali TMEM16A/TMEM16F.

Esiste però un segnale di sicurezza rilevante: niclosamide potenzia TMEM16A e induce vasocostrizione (PMID 38814250). Inoltre la biodisponibilità orale è molto bassa. Il punteggio TxGNN da solo non basta a giustificare un avanzamento.

## Evidenze da sperimentazioni cliniche

Al momento non risulta alcuna sperimentazione clinica registrata correlata.

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [34736968](https://pubmed.ncbi.nlm.nih.gov/34736968/) | 2021 | Studio animale | Eur J Pharmacol | Niclosamide attenua lo scompenso cardiaco da sovraccarico pressorio nel topo, potenziando la respirazione mitocondriale |
| [39515588](https://pubmed.ncbi.nlm.nih.gov/39515588/) | 2024 | In vitro | Biochem Pharmacol | Riduce la calcificazione nelle cellule valvolari umane via AMPK/mTOR |
| [38814250](https://pubmed.ncbi.nlm.nih.gov/38814250/) | 2024 | Studio meccanicistico in vitro/ex vivo | J Gen Physiol | Potenzia TMEM16A e induce vasocostrizione (segnale di sicurezza) |
| [29736201](https://pubmed.ncbi.nlm.nih.gov/29736201/) | 2018 | Studio animale | Am J Transl Res | Niclosamide etanolamina migliora diabete e nefropatia diabetica nel topo (indiretto) |
| [36684586](https://pubmed.ncbi.nlm.nih.gov/36684586/) | 2022 | In vitro | Front Cardiovasc Med | La proteina Spike di SARS-CoV-2 attiva TMEM16F e l'attività procoagulante piastrinica; niclosamide tra i molecole inibitori (indiretto) |
| [33827113](https://pubmed.ncbi.nlm.nih.gov/33827113/) | 2021 | Studio preclinico | Nature | Farmaci che inibiscono TMEM16, tra cui niclosamide, bloccano i sincizi indotti da Spike (indiretto) |
| [39102426](https://pubmed.ncbi.nlm.nih.gov/39102426/) | 2024 | Studio meccanicistico preclinico | PLoS Pathog | Sincizi da Spike senescenti e scompenso cardiaco; niclosamide non è il soggetto principale |
| [38288981](https://pubmed.ncbi.nlm.nih.gov/38288981/) | 2024 | Studio preclinico (nanoparticelle) | ACS Appl Mater Interfaces | Nanopiattaforma con niclosamide per prevenire l'infarto miocardico nel topo |
| [41453737](https://pubmed.ncbi.nlm.nih.gov/41453737/) | 2026 | Studio meccanicistico | Am J Transplant | Interazione TMEM16F–CLIC1 nel rigetto dopo trapianto cardiaco (indiretto) |
| [41794413](https://pubmed.ncbi.nlm.nih.gov/41794413/) | 2026 | Studio preclinico | Immun Inflamm Dis | CXCL4 derivata dai mastociti e ferroptosi nella cardiomiopatia settica (indiretto) |

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 018725010 | YOMESAN\*4 cpr mast 500 mg | BAYER AG | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni di sicurezza

**Interazioni farmacologiche** (7 segnalazioni complessive):
- **Maggiore**: tizanidina.
- **Moderate**: alosetron, bendamustina, duloxetina, ropinirolo, ramelteone.
- Dal punto di vista farmacologico, niclosamide interagisce anche con il canale KNa1.1 (KCNT1).

**Segnale di sicurezza cardiovascolare**: potenziamento di TMEM16A con vasocostrizione (PMID 38814250), particolarmente rilevante per un'eventuale indicazione cardiaca.

Per avvertenze e controindicazioni, consultare il foglio illustrativo.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
L'evidenza è solo preclinica (animale e in vitro), senza sperimentazioni cliniche, e vi è un segnale di vasocostrizione che pesa contro l'uso cardiovascolare; la biodisponibilità orale è molto bassa. Il punteggio TxGNN elevato non è sufficiente a giustificare l'avanzamento.

**Per procedere sono necessari:**
- Recupero del foglio illustrativo AIFA (avvertenze e controindicazioni) per lo screening di sicurezza.
- Dati sul meccanismo d'azione da DrugBank.
- Studi preclinici più solidi in modelli cardiaci, con valutazione specifica del rischio vasocostrittivo.
- Strategie di formulazione o derivati (ad esempio la niclosamide etanolamina o sistemi di rilascio mirato) per superare la bassa biodisponibilità.
- Verifica della disponibilità del prodotto in Italia.

<!-- review:begin it-lic-20261106-niclosamide-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Verifica della disponibilità del prodotto in Italia, dato che l'unica autorizzazione è cancellata.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-niclosamide-2 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «la cui unica autorizzazione italiana censita (Yomesan) risulta cancellata» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «dato che l'unica autorizzazione è cancellata» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL1448 (niclosamide): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL1448) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

