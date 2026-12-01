---
layout: default
title: Etoposide
parent: Solo previsione del modello (L5)
nav_order: 183
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "ETOPOSIDE"
predicted_indications: ["well-differentiated fetal adenocarcinoma of the lung", "primary pulmonary lymphoma", "pulmonary blastoma", "Ewing sarcoma", "botryoid-type embryonal rhabdomyosarcoma of the vagina", "rhabdomyosarcoma (disease)", "embryonal extrahepatic bile duct rhabdomyosarcoma", "parameningeal embryonal rhabdomyosarcoma", "extrahepatic bile duct rhabdomyosarcoma", "prostate embryonal rhabdomyosarcoma"]
description: "Etoposide: nuova indicazione prevista, Well-differentiated fetal adenocarcinoma of the lung (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Etoposide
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

## Etoposide: Well-differentiated fetal adenocarcinoma of the lung
{: .text-alpha }

## Sintesi

L'etoposide è un chemioterapico antineoplastico originariamente impiegato nel carcinoma polmonare a piccole cellule e nei tumori germinali del testicolo (seminoma, tumore del sacco vitellino, teratoma). Il modello TxGNN, tra le 10 indicazioni candidate, ne prevede l'efficacia in particolare nel **sarcoma di Ewing**, con **oltre 30 studi clinici registrati** (di cui diversi di fase 3) e **numerose pubblicazioni**, tra cui più RCT di fase 3. In questo caso l'impiego è già pratica clinica consolidata e non una vera novità di riposizionamento.

> Nota: la predizione rank 1 del modello (adenocarcinoma fetale ben differenziato del polmone) ha una sola evidenza (case report) e decisione "Hold". Questo report si concentra sull'indicazione con le evidenze più solide, il sarcoma di Ewing, e riassume le altre in una tabella.

---

## Quadro di sintesi

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Well-differentiated fetal adenocarcinoma of the lung |
| Punteggio di predizione TxGNN | 0.9994 |
| Livello di evidenza | L5 (sarcoma di Ewing) |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Proceed with Guardrails (procedere con cautele) |

---

## Perché la predizione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Etoposide (traduzione non ufficiale): «L'etoposide induce rotture dei filamenti di DNA mediante un'interazione con la DNA-topoisomerasi II o la formazione di radicali liberi, determinando l'arresto del ciclo cellulare, principalmente nella fase G2 del ciclo cellulare, e la morte cellulare.» Testo originale in inglese: "Etoposide causes the induction of DNA strand breaks by an interaction with DNA-topoisomerase II or the formation of free radicals, leading to cell cycle arrest, primarily at the G2 stage of the cell cycle, and cell death." ([DailyMed: Avopef (etoposide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acc1e443-ef7b-486f-a638-710a20e81059), versione del 2026-10-07; consultato il 2026-11-19). In base alle informazioni note, l'etoposide è un inibitore della topoisomerasi II, la cui efficacia nel carcinoma polmonare a piccole cellule e nei tumori germinali è dimostrata. Meccanisticamente può essere applicabile ai tumori a piccole cellule rotonde, a rapida proliferazione e chemiosensibili, come il sarcoma di Ewing.

Il sarcoma di Ewing è noto per l'elevata sensibilità ad agenti genotossici come l'etoposide (Gorthi et al., *Nature* 2018). L'aggiunta di ifosfamide ed etoposide alla chemioterapia standard ha migliorato la sopravvivenza libera da eventi nella malattia non metastatica (RCT di fase 3 INT-0154, PMID 12594313). I regimi con etoposide (per es. VDC/IE) sono standard di cura e compaiono nelle raccomandazioni di consenso. Si tratta quindi di pratica clinica già stabilita più che di riposizionamento in senso stretto.

---

## Evidenze da studi clinici (sarcoma di Ewing)

Selezione dei più rilevanti tra gli studi registrati (massimo 10):

| Numero studio | Fase | Stato | Arruolamento | Risultati chiave |
|---------|------|------|------|---------|
| [NCT00002516](https://clinicaltrials.gov/study/NCT00002516) | Fase 3 | Sconosciuto | N/D | EICESS 92: confronto randomizzato di regimi chemioterapici con etoposide in Ewing, più chirurgia e radioterapia |
| [NCT00020566](https://clinicaltrials.gov/study/NCT00020566) | Fase 3 | Sconosciuto | 1200 | EURO-E.W.I.N.G.99: chemioterapia con o senza radioterapia/chirurgia e trapianto di cellule staminali |
| [NCT00006734](https://clinicaltrials.gov/study/NCT00006734) | Fase 3 | Completato | 587 | Intensificazione della chemioterapia per compressione degli intervalli in Ewing e tumori correlati |
| [NCT01231906](https://clinicaltrials.gov/study/NCT01231906) | Fase 3 | Completato | 642 | Aggiunta di vincristina-topotecan-ciclofosfamide al regime standard a 5 farmaci (incluso etoposide) nella malattia non metastatica |
| [NCT02063022](https://clinicaltrials.gov/study/NCT02063022) | Fase 3 | Completato | 278 | Intensificazione della dose nella malattia non metastatica: trattamento standard vs intensivo |
| [NCT02306161](https://clinicaltrials.gov/study/NCT02306161) | Fase 3 | Attivo, non in arruolamento | 312 | Aggiunta di ganitumab alla chemioterapia multi-agente (con etoposide) nella malattia metastatica |
| [NCT02727387](https://clinicaltrials.gov/study/NCT02727387) | Fase 2 | Completato | 155 | Alte dosi di chemioterapia, radioterapia e consolidamento nel sarcoma di Ewing metastatico |
| [NCT00002466](https://clinicaltrials.gov/study/NCT00002466) | Fase 2 | Completato | N/D | Ciclofosfamide, doxorubicina, vincristina, etoposide e ifosfamide seguiti da resezione e radioterapia in PNET/Ewing |
| [NCT01864109](https://clinicaltrials.gov/study/NCT01864109) | Fase 2 | Attivo, non in arruolamento | 83 | Irinotecan e temozolomide aggiunti a chemioterapia ad alte dosi in Ewing di nuova diagnosi |
| [NCT00002643](https://clinicaltrials.gov/study/NCT00002643) | Fase 2 | Completato | 130 | Terapia intensiva con supporto di fattori di crescita in Ewing metastatico alla diagnosi |

---

## Evidenze dalla letteratura (sarcoma di Ewing)

| PMID | Anno | Tipo | Rivista | Risultati chiave |
|------|-----|------|------|---------|
| [12594313](https://pubmed.ncbi.nlm.nih.gov/12594313/) | 2003 | RCT fase 3 | N Engl J Med | L'aggiunta di ifosfamide ed etoposide alla chemioterapia standard migliora la sopravvivenza in Ewing/PNET dell'osso di nuova diagnosi |
| [36522207](https://pubmed.ncbi.nlm.nih.gov/36522207/) | 2022 | RCT fase 3 | Lancet | EE2012: confronto di due regimi chemioterapici standard (europeo e USA) in Ewing di nuova diagnosi |
| [36669140](https://pubmed.ncbi.nlm.nih.gov/36669140/) | 2023 | RCT fase 3 | J Clin Oncol | Ganitumab con chemioterapia a intervalli compressi nel sarcoma di Ewing metastatico |
| [23091096](https://pubmed.ncbi.nlm.nih.gov/23091096/) | 2012 | RCT | J Clin Oncol | Chemioterapia a intervalli compressi (alternanza VDC e IE) nel sarcoma di Ewing localizzato |
| [31952545](https://pubmed.ncbi.nlm.nih.gov/31952545/) | 2020 | Protocollo RCT | Trials | Protocollo EURO EWING 2012 per Ewing di nuova diagnosi |
| [37403815](https://pubmed.ncbi.nlm.nih.gov/37403815/) | 2023 | Linee guida di consenso | Cancer | Raccomandazioni del National Ewing Sarcoma Tumor Board sulla gestione del sarcoma di Ewing |
| [26304893](https://pubmed.ncbi.nlm.nih.gov/26304893/) | 2015 | Revisione | J Clin Oncol | Gestione attuale e approcci futuri nel sarcoma di Ewing |
| [39713774](https://pubmed.ncbi.nlm.nih.gov/39713774/) | 2024 | Analisi retrospettiva | Sarcoma | Etoposide orale in 33 pazienti adolescenti e adulti con Ewing recidivante o refrattario |
| [29513652](https://pubmed.ncbi.nlm.nih.gov/29513652/) | 2018 | Studio meccanicistico | Nature | EWS-FLI1 causa R-loop e blocca la riparazione BRCA1, spiegando la sensibilità all'etoposide |
| [37651654](https://pubmed.ncbi.nlm.nih.gov/37651654/) | 2023 | Follow-up a lungo termine | J Clin Oncol | Esiti a lungo termine in Ewing localizzato trattato con chemioterapia a intervalli compressi (AEWS0031) |

---

## Altre indicazioni previste dal modello

| Indicazione | Punteggio | Evidenza | Decisione | Nota |
|------|------|------|------|------|
| Adenocarcinoma fetale ben differenziato del polmone | 0,9994 | L5 | Hold | Un solo case report/revisione; nessuno studio registrato |
| Linfoma polmonare primitivo | 0,9994 | L5 | Hold | Letteratura prevalentemente su altri sottotipi di linfoma; nessuno studio specifico |
| Blastoma polmonare | 0,9994 | L5 | Hold | Solo case report e piccole serie; malattia rara |
| Rabdomiosarcoma (generale) | 0,9979 | L1 | Proceed with Guardrails | Ifosfamide/etoposide superiore a vincristina/melfalan nella malattia metastatica (PMID 11846301); studio di fase 3 NCT00003052; il contributo indipendente dell'etoposide non è isolato e il backbone standard resta VAC |
| Rabdomiosarcoma embrionale botrioide della vagina | 0,9980 | L5 | Hold | Solo un case report (cervice uterina) |
| Rabdomiosarcoma embrionale parameningeo | 0,9976 | L5 | Hold | Letteratura generale, indiretta |
| Rabdomiosarcoma embrionale prostatico | 0,9974 | L5 | Hold | Una sola revisione del 1987 |
| Rabdomiosarcoma embrionale dei dotti biliari extraepatici (due voci) | 0,9976 / 0,9975 | L5 | Hold | Nessuno studio né letteratura; segnale solo predittivo |

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 024639039 | VEPESID\*20 cps molli 50 mg | CHEPLAPHARM ARZNEIMITTEL GMBH | Autorizzata |
| 024639041 | VEPESID\*10 cps molli 100 mg | CHEPLAPHARM ARZNEIMITTEL GMBH | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Citotossicità

| Voce | Contenuto |
|------|------|
| Classificazione di citotossicità | Citotossico convenzionale (inibitore della topoisomerasi II, epipodofillotossina) |
| Rischio di mielosoppressione | Alto (i dati sulle controindicazioni del grafo di conoscenza segnalano neutropenia, trombocitopenia, leucopenia, agranulocitosi e anemia) |
| Classificazione emetogenica | Bassa-moderata (secondo la classe del farmaco; consultare il foglietto illustrativo) |
| Parametri da monitorare | Emocromo con formula, funzionalità epatica e renale, equilibrio acido-base |
| Protezione nella manipolazione | Necessarie le misure previste per la manipolazione dei farmaci citotossici |

---

## Considerazioni di sicurezza

**Controindicazioni/condizioni a rischio (dal grafo di conoscenza TxGNN, non dal foglietto illustrativo):** trombocitopenia, neutropenia, agranulocitosi, anemia (inclusa macrocitica), leucopenia, malattia polmonare interstiziale, fibrosi polmonare (anche post-infiammatoria), compromissione della funzione renale, acidosi (inclusa metabolica), danno epatico indotto da farmaci.

<!-- review:begin it-lic-20261106-etoposide-1 -->

> **Correzione di verifica (2026-11-06)**: Testo originale: «Entrambe le autorizzazioni risultano revocate: attualmente non vi è una specialità monocomponente valida in Italia nei dati compilati.» Rimosso: l'indicazione di prodotti monocomponente o in associazione non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-etoposide-1 -->

**Interazioni farmacologiche** (100 interazioni totali rilevate; principali di livello moderato):
- Aprepitant, rolapitant (antiemetici)
- Metronidazolo, tinidazolo
- Eliglustat
- Rosuvastatina, simvastatina

Sono presenti anche interazioni minori (levofloxacina) e di livello non noto (per es. calcitriolo, vitamina A, doxiciclina, cimetidina, amfotericina B, morfina).

Per avvertenze e controindicazioni ufficiali, consultare il foglietto illustrativo AIFA, non disponibile nei dati compilati.

---

## Conclusione e prossimi passi

**Decisione: Proceed with Guardrails**

**Motivazione:**
- Per il sarcoma di Ewing esistono più RCT di fase 3 (evidenza L1) e raccomandazioni di consenso che includono regimi con etoposide: l'uso è già standard di cura.
- Le altre indicazioni previste sono per lo più supportate solo da case report o da estrapolazione (Hold); il rabdomiosarcoma generale è L1 ma con contributo dell'etoposide non isolato.

**Per procedere sono necessari:**
- Avvertenze e controindicazioni ufficiali dal foglietto illustrativo AIFA (lacuna bloccante per lo screening di sicurezza)
- Dati dettagliati sul meccanismo d'azione (MOA) da DrugBank
- Chiarimento dello stato regolatorio in Italia
- Piano di monitoraggio: mielosoppressione, rischio di leucemia secondaria, dosaggio e schedula adeguati all'età
- Utilizzo in protocolli specializzati di oncologia pediatrica

<!-- review:begin it-lic-20261106-etoposide-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Chiarimento dello stato regolatorio in Italia (autorizzazioni attualmente revocate; verificare formulazioni alternative disponibili)» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-etoposide-2 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-06 | Rimosso: «Entrambe le autorizzazioni risultano revocate: attualmente non vi è una specialità monocomponente valida in Italia nei dati compilati» | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «(autorizzazioni attualmente revocate; verificare formulazioni alternative disponibili)» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Avopef (etoposide) prescribing information, AVYXA Pharma, LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=acc1e443-ef7b-486f-a638-710a20e81059) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

