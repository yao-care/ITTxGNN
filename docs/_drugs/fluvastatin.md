---
layout: default
title: Fluvastatin
parent: Solo previsione del modello (L5)
nav_order: 209
evidence_level: L5
indication_count: 6
monitor_inn: "Fluvastatin"
predicted_indications: ["HIV infectious disease", "cholesterol-ester transfer protein deficiency", "neurodevelopmental disorder with ataxic gait, absent speech, and decreased cortical white matter", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome", "fibroma of prostate"]
last_modified_at: 2026-11-24
description: "Fluvastatin: nuova indicazione prevista, Infezione da HIV (livello di evidenza L5). Indicazione originale: Aterosclerosi…"
---

# Fluvastatin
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

## Fluvastatina: dall'ipercolesterolemia/aterosclerosi all'infezione da HIV
{: .text-alpha }

## Sintesi in una frase

La fluvastatina è una statina, inibitore dell'HMG-CoA reduttasi, usata per ridurre il colesterolo e il rischio cardiovascolare. Il modello TxGNN prevede un possibile interesse per l'**infezione da HIV**, ma finora non risultano **sperimentazioni cliniche registrate** e sono disponibili **13 pubblicazioni**, in gran parte focalizzate sulla gestione della dislipidemia e sulla sicurezza nei pazienti con HIV, non su un effetto sulla malattia.

---

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Aterosclerosi, disturbi arteriosclerotici e iperlipidemia familiare combinata (relazioni registrate nel grafo di conoscenza; i testi delle autorizzazioni AIFA non riportano l'indicazione) |
| Nuova indicazione prevista | Infezione da HIV |
| Punteggio di predizione TxGNN | 0,9988 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 6 su 8) |
| Numero di autorizzazioni | 8 (valide: 6) |
| Decisione raccomandata | Hold |

Nota sul livello di evidenza: la letteratura riguarda pazienti con HIV (dislipidemia, interazioni con gli antiretrovirali, co-infezione HCV), ma nessuno studio indicato valuta la fluvastatina come trattamento dell'infezione da HIV in sé. Per questo il livello è L5.

---

## Perché questa predizione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Fluvastatin (traduzione non ufficiale): «Fluvastatina è un inibitore competitivo della HMG-CoA reduttasi, l'enzima limitante della velocità che converte il 3-idrossi-3-metilglutaril-coenzima A (HMG-CoA) in mevalonato, un precursore del colesterolo.» Testo originale in inglese: "Fluvastatin is a competitive inhibitor of HMG-CoA reductase, the rate limiting enzyme that converts 3-hydroxy-3-methylglutaryl-coenzyme A (HMG-CoA) to mevalonate, a precursor of cholesterol." ([DailyMed: Fluvastatin Sodium Er (fluvastatin sodium) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5ab4296c-87c2-4c64-b218-d620eef51310), versione del 2024-01-31; consultato il 2026-11-19). In base alle informazioni note, la fluvastatina inibisce l'HMG-CoA reduttasi (gene *HMGCR*), enzima chiave della sintesi del colesterolo, e il suo uso nell'iperlipidemia è consolidato.

Il collegamento con l'HIV non è antivirale. Riguarda la gestione della dislipidemia associata alla terapia antiretrovirale e un possibile effetto sull'infiammazione e sull'attivazione immunitaria. La fluvastatina è eliminata soprattutto via CYP2C9 e non principalmente via CYP3A4, quindi presenta un rischio di interazione con gli inibitori della proteasi inferiore rispetto a simvastatina o lovastatina. Dati preclinici nel modello murino di nefropatia associata all'HIV suggeriscono inoltre una protezione dei podociti. Il punteggio elevato di TxGNN è coerente con questa letteratura, ma la prova riguarda soprattutto il controllo lipidico e la sicurezza, non la modifica del decorso dell'HIV.

---

## Evidenze da sperimentazioni cliniche

Attualmente non risultano sperimentazioni cliniche correlate registrate.

---

## Evidenze dalla letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [20118492](https://pubmed.ncbi.nlm.nih.gov/20118492/) | 2010 | Studio randomizzato in aperto | J Antimicrob Chemother | Fluvastatina come adiuvante di interferone pegilato e ribavirina in pazienti co-infetti HIV/HCV genotipo 1 |
| [12351967](https://pubmed.ncbi.nlm.nih.gov/12351967/) | 2002 | Studio clinico | AIDS | Efficacia e sicurezza della fluvastatina in pazienti HIV iperlipidemici trattati con inibitori della proteasi |
| [15293079](https://pubmed.ncbi.nlm.nih.gov/15293079/) | 2004 | Studio clinico | Infection | Confronto fluvastatina e pravastatina su lipidi e interazione con indinavir in pazienti HIV |
| [19215577](https://pubmed.ncbi.nlm.nih.gov/19215577/) | 2009 | Studio pilota | J Viral Hepat | Effetto della fluvastatina sulla replicazione dell'HCV in pazienti co-infetti HIV-HCV |
| [33238713](https://pubmed.ncbi.nlm.nih.gov/33238713/) | 2021 | Coorte osservazionale | AIDS Res Hum Retroviruses | Effetto delle statine su infiammazione e attivazione immunitaria in persone con HIV in terapia efficace |
| [23703578](https://pubmed.ncbi.nlm.nih.gov/23703578/) | 2013 | Revisione | Clin Pharmacokinet | Interazioni tra statine e inibitori della proteasi antivirali |
| [12660532](https://pubmed.ncbi.nlm.nih.gov/12660532/) | 2003 | Revisione | AIDS | Statine e fibrati per l'iperlipidemia in pazienti HIV in HAART |
| [19188342](https://pubmed.ncbi.nlm.nih.gov/19188342/) | 2009 | Preclinico | Nephrol Dial Transplant | La fluvastatina previene il danno podocitario nel modello murino di nefropatia da HIV |
| [19838098](https://pubmed.ncbi.nlm.nih.gov/19838098/) | 2010 | Studio randomizzato (indiretto) | AIDS | Rosuvastatina vs pravastatina in pazienti HIV con dislipidemia; non riguarda la fluvastatina |
| [16868453](https://pubmed.ncbi.nlm.nih.gov/16868453/) | 2006 | Studio clinico (indiretto) | AIDS | Ezetimibe vs fluvastatina 80 mg nella dislipidemia HIV: riduzione LDL simile (20% vs 24%) |

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 029199041 | LIPAXAN\*28 cpr 80 mg rilascio prolungato | ETHYX PHARMACEUTICALS | Autorizzata |
| 038580027 | FLUVASTATINA\*28 cpr 80 mg rilascio prolungato | DOC GENERICI Srl | Autorizzata |
| 038602037 | FLUVASTATINA\*28 cpr 80 mg rilascio prolungato | AUROBINDO PHARMA ITALIA Srl | Autorizzata |
| 038582021 | FLUVASTATINA\*28 cpr 80 mg rilascio prolungato | EG SpA | Autorizzata |
| 038659049 | FLUVASTATINA\*28 cpr 80 mg rilascio prolungato | MYLAN SpA | Autorizzata |
| 029163033 | LESCOL\*28 cpr 80 mg rilascio prolungato | ETHYX PHARMACEUTICALS | Autorizzata |
| 038581029 | FLUVASTATINA\*28 cpr 80 mg rilascio prolungato | TEVA ITALIA Srl | Non più autorizzata |
| 038831032 | FLUVASTATINA\*28 cpr 80 mg rilascio prolungato | ZENTIVA ITALIA Srl | Non più autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.
«Non più autorizzata»: la confezione non figura più nell'elenco AIFA delle confezioni autorizzate.

<!-- licenses:end -->

Le autorizzazioni riguardano tutte il singolo principio attivo; accanto a quelle valide figurano anche confezioni uscite dall'elenco AIFA delle confezioni autorizzate (vedi la tabella qui sotto).

<!-- review:begin it-lic-20261117-fluvastatin-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Sono presenti 8 autorizzazioni valide, tutte per il singolo principio attivo; qui ne sono elencate 5.» Corretto secondo l'elenco AIFA delle confezioni autorizzate (dati al 2026-11-17): le confezioni che non vi compaiono più (né nella Banca Dati Farmaci) non sono più autorizzate. I numeri aggiornati sono nella panoramica rapida. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv); [AIFA – Banca Dati Farmaci (ricerca medicinali autorizzati)](https://medicinali.aifa.gov.it/); [AIFA – Liste dei farmaci di Classe A (30/09/2025)](https://www.aifa.gov.it/liste-farmaci-a-h).

<!-- review:end it-lic-20261117-fluvastatin-1 -->

---

## Considerazioni sulla sicurezza

- **Controindicazioni registrate nel grafo di conoscenza** (non provenienti dal foglietto illustrativo): malattie del fegato, malattie della colecisti, miopatia, malattie muscolari e dello muscolo scheletrico, paralisi periodica familiare, disturbi ipotensivi, abuso/dipendenza da sostanze, rabdomiolisi, fascite nodulare, traumi.
- **Interazioni**: nei dati compilati compare solo il bersaglio farmacologico (HMG-CoA reduttasi), non interazioni con altri farmaci. In letteratura la fluvastatina ha un rischio di interazione con gli inibitori della proteasi inferiore rispetto ad altre statine, ma restano rare miopatie e rabdomiolisi come per tutta la classe.

Per le avvertenze complete fare riferimento al foglietto illustrativo.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
Nessuno studio indicato valuta direttamente la fluvastatina come trattamento dell'infezione da HIV, non ci sono sperimentazioni registrate e la letteratura sostiene soprattutto il controllo lipidico e la sicurezza. Il punteggio TxGNN molto alto non è sufficiente da solo. Le altre predizioni (deficit di CETP, disturbo del neurosviluppo raro, infezioni da lentivirus animali SIV/FIV, fibroma della prostata) non hanno evidenze né un legame meccanicistico plausibile.

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (MOA) da DrugBank
- Avvertenze e controindicazioni dal foglietto illustrativo AIFA (bloccante per lo screening di sicurezza)
- Studi clinici controllati che valutino endpoint specifici dell'HIV (infiammazione, attivazione immunitaria, eventi cardiovascolari)
- Definizione chiara dell'obiettivo: gestione della dislipidemia nei pazienti HIV (già coperta dall'indicazione lipidica) oppure modifica della malattia

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | «8 autorizzazioni valide» → 8 autorizzazioni, di cui 6 valide | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv); [AIFA – Banca Dati Farmaci (ricerca medicinali autorizzati)](https://medicinali.aifa.gov.it/); [AIFA – Liste dei farmaci di Classe A (30/09/2025)](https://www.aifa.gov.it/liste-farmaci-a-h) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Fluvastatin Sodium Er (fluvastatin sodium) prescribing information, Sandoz Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=5ab4296c-87c2-4c64-b218-d620eef51310) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

