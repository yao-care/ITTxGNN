---
layout: default
title: Voxilaprevir
parent: Solo previsione del modello (L5)
nav_order: 467
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "voxilaprevir"
predicted_indications: ["hepatitis B virus infection", "hepatitis E virus infection", "hepatitis, viral, animal", "hepatitis A virus infection", "Omsk hemorrhagic fever", "Kyasanur forest disease", "HIV infectious disease", "chronic hepatitis B virus infection", "simian immunodeficiency virus infection", "feline acquired immunodeficiency syndrome"]
description: "Voxilaprevir: nuova indicazione prevista, Infezione da virus dell'epatite B (hepatitis B virus infection) (livello di evidenza L5). In Italia, confezioni AIFA: 1 (autorizzate: 1)"
---

# Voxilaprevir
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

## Voxilaprevir: Infezione da virus dell'epatite B (hepatitis B virus infection)
{: .text-alpha }

## Sintesi in una frase

Voxilaprevir è un inibitore della proteasi NS3/4A del virus dell'epatite C (HCV), utilizzato in associazione con sofosbuvir e velpatasvir per l'infezione cronica da HCV.
Il modello TxGNN lo predice come potenzialmente efficace per l'**infezione da virus dell'epatite B**, ma per questa indicazione non risultano **sperimentazioni cliniche** né **pubblicazioni** che ne dimostrino l'attività anti-HBV: le 9 pubblicazioni raccolte riguardano tutte l'HCV.

---

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Infezione da virus dell'epatite B (hepatitis B virus infection) |
| Punteggio di predizione TxGNN | 0.9984 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

---

## Perché questa predizione è plausibile?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Voxilaprevir è (traduzione non ufficiale): «Inibitore della serina proteasi NS3/NS4A del virus dell'epatite C». Testo originale in inglese: "Hepatitis C virus serine protease, NS3/NS4A inhibitor" ([ChEMBL CHEMBL3707372 (voxilaprevir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3707372), CC BY-SA 3.0; consultato il 2026-11-19). Sulla base delle informazioni note, voxilaprevir è un inibitore della proteasi NS3/4A di HCV, parte dell'associazione sofosbuvir/velpatasvir/voxilaprevir, la cui efficacia nell'epatite C è documentata.

Dal punto di vista meccanicistico, tuttavia, il collegamento con l'epatite B è debole. HBV non codifica una proteasi simile a NS3/4A (utilizza una trascrittasi inversa/polimerasi e la proteina del core), quindi non esiste un bersaglio omologo. L'elevato punteggio TxGNN riflette verosimilmente la vicinanza nella rete tra virus epatitici, più che un bersaglio farmacologico condiviso.

Anche le altre predizioni del modello (epatite E, epatite A, febbre emorragica di Omsk, malattia della foresta di Kyasanur, HIV, SIV, FIV) hanno evidenza solo predittiva o indiretta. Per i flavivirus (Omsk, Kyasanur) esiste una razionale teorica a livello di famiglia (proteasi NS2B/NS3), ma senza alcun dato sperimentale. Per HIV, SIV e FIV la proteasi è aspartica e quindi diversa dal bersaglio di voxilaprevir.

---

## Evidenze da sperimentazioni cliniche

Attualmente non risultano sperimentazioni cliniche registrate correlate all'infezione da virus dell'epatite B.

Nota: per altre indicazioni predette (epatite A, HIV) il sistema ha associato alcuni studi, ma si tratti di studi su HCV (farmacocinetica di fase 1, ribavirina in fase 4, coorti di ritrattamento, registro pediatrico, coinfezione HIV/HCV) che non testano quelle malattie e non costituiscono evidenza clinica per esse.

---

## Evidenze dalla letteratura

Le pubblicazioni raccolte per l'epatite B riguardano esclusivamente l'HCV (ritrattamento, resistenza, prezzi, epidemiologia); nessuna documenta attività anti-HBV.

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [35248212](https://pubmed.ncbi.nlm.nih.gov/35248212/) | 2022 | Coorte (studio a braccio singolo) | Lancet Gastroenterol Hepatol | Sofosbuvir-velpatasvir-voxilaprevir nel ritrattamento dell'HCV dopo fallimento dei DAA in Ruanda (SHARED-3) |
| [36535062](https://pubmed.ncbi.nlm.nih.gov/36535062/) | 2022 | Coorte | J Gastrointestin Liver Dis | Efficacia e sicurezza real-world di SOF/VEL/VOX in pazienti rumeni con HCV genotipo 1b non responder ai DAA |
| [40611935](https://pubmed.ncbi.nlm.nih.gov/40611935/) | 2025 | Coorte | J Clin Exp Hepatol | Impatto delle sostituzioni associate a resistenza e predittori di fallimento dei DAA in una coorte di eliminazione dell'HCV |
| [31041789](https://pubmed.ncbi.nlm.nih.gov/31041789/) | 2019 | Revisione | Semin Liver Dis | Ritrattamento di pazienti con HCV dopo fallimento dei DAA |
| [31114957](https://pubmed.ncbi.nlm.nih.gov/31114957/) | 2019 | Revisione | Clin Pharmacokinet | Aspetti farmacocinetici e farmacodinamici della terapia anti-HCV (aggiornamento 2019) |
| [29369303](https://pubmed.ncbi.nlm.nih.gov/29369303/) | 2018 | Revisione | AIDS Rev | Resoconto della Conferenza Internazionale sull'Epatite Virale 2017 |
| [30964552](https://pubmed.ncbi.nlm.nih.gov/30964552/) | 2019 | Studio di laboratorio | Hepatology | Percorsi evolutivi delle varianti HCV resistenti agli inibitori della proteasi |
| [40414600](https://pubmed.ncbi.nlm.nih.gov/40414600/) | 2025 | Studio trasversale | Ann Hepatol | Confronto globale dei prezzi dei farmaci per epatite B e C |
| [41570233](https://pubmed.ncbi.nlm.nih.gov/41570233/) | 2025 | Studio di prevalenza | Vopr Virusol | Prevalenza di marcatori di HIV, HBV e HCV in pazienti odontoiatrici |

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 045494010 | VOSEVI\*28 cpr rivestite 400 mg + 100 mg + 100 mg flacone | GILEAD SCIENCES IRELAND UC | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

**Interazioni farmacologiche** (19 interazioni registrate; principali):
- **Maggiori**: rosuvastatina, edoxaban, ciclosporina.
- **Moderate**: eluxadolina, acido obeticolico, cobicistat, apixaban, eltrombopag, artesunato, afatinib, bosutinib, cobimetinib, etinilestradiolo, idelalisib, lapatinib, lenvatinib, olaparib, pazopanib, teriflunomide.

Per avvertenze e controindicazioni si rimanda al foglio illustrativo.

---

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
La predizione per l'epatite B si basa solo sul modello (L5): non ci sono studi clinici né pubblicazioni sull'attività anti-HBV, non esiste un bersaglio omologo (HBV non ha una proteasi NS3/4A).

<!-- review:begin it-lic-20261106-voxilaprevir-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La predizione per l'epatite B si basa solo sul modello (L5): non ci sono studi clinici né pubblicazioni sull'attività anti-HBV, non esiste un bersaglio omologo (HBV non ha una proteasi NS3/4A) e l'unica autorizzazione italiana è cancellata.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-voxilaprevir-1 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (MOA) da DrugBank
- Avvertenze e controindicazioni dal foglio illustrativo AIFA (necessarie per lo screening di sicurezza)
- Studi preclinici in vitro di attività anti-HBV, prima di qualsiasi studio clinico
- Una valutazione delle interazioni farmacologiche rilevanti (in particolare rosuvastatina, edoxaban, ciclosporina)

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «e l'unica autorizzazione italiana è cancellata» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL3707372 (voxilaprevir): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL3707372) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

