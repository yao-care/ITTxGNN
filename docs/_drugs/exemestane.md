---
layout: default
title: Exemestane
parent: Solo previsione del modello (L5)
nav_order: 187
evidence_level: L5
indication_count: 7
last_modified_at: 2026-11-24
monitor_inn: "EXEMESTANE"
predicted_indications: ["antithrombin deficiency type 2", "amenorrhea (disease)", "factor 5 excess with spontaneous thrombosis", "heparin cofactor 2 deficiency", "thrombophilia", "migraine disorder", "migraine with brainstem aura"]
description: "Exemestane: nuova indicazione prevista, Antithrombin deficiency type 2 (livello di evidenza L5). In Italia, confezioni AIFA: almeno 20"
---

# Exemestane
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **7** 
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

## Exemestane: Antithrombin deficiency type 2
{: .text-alpha }

## Riepilogo in una frase

Exemestane è un inibitore steroideo dell'aromatasi, usato nel trattamento del carcinoma mammario ormono-dipendente. Il modello TxGNN lo associa con punteggio elevato all'**amenorrea** (e a diverse condizioni trombofiliche ed emicraniche), ma la predizione di rango 1, il **deficit di antitrombina di tipo 2**, non ha **alcuno studio clinico né pubblicazione** a supporto. La predizione di rango 2, l'amenorrea, ha **0 studi clinici** e **5 pubblicazioni** indirette, che descrivono un effetto farmacologico atteso più che una indicazione terapeutica.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione predetta | Antithrombin deficiency type 2 |
| Punteggio di predizione TxGNN | 0.9983 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: almeno 20) |
| Numero di autorizzazioni | almeno 20 |
| Decisione raccomandata | Hold |

## Perché questa predizione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Exemestane (traduzione non ufficiale): «La crescita delle cellule del carcinoma mammario può essere estrogeno-dipendente. L'aromatasi è il principale enzima che converte gli androgeni in estrogeni sia nelle donne in pre- sia in postmenopausa. […] L'exemestane è un inattivatore steroideo irreversibile dell'aromatasi, strutturalmente correlato al substrato naturale androstenedione.» Testo originale in inglese: "Breast cancer cell growth may be estrogen-dependent. Aromatase is the principal enzyme that converts androgens to estrogens both in pre- and postmenopausal women. […] Exemestane is an irreversible, steroidal aromatase inactivator, structurally related to the natural substrate androstenedione." ([DailyMed: Aromasin (exemestane) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cf066b7a-032a-416c-8d40-15ba581423e3), versione del 2025-12-24; consultato il 2026-11-19). In base alle conoscenze generali, exemestane è un inibitore steroideo dell'aromatasi che riduce la sintesi di estrogeni; la sua efficacia nel carcinoma mammario ormono-positivo in postmenopausa è nota.

Per il deficit di antitrombina di tipo 2 **non emerge alcun razionale meccanicistico**: si tratta di un difetto ereditario del gene SERPINC1, e la soppressione estrogenica non corregge la funzione dell'antitrombina. Lo stesso vale per il fattore V in eccesso con trombosi spontanea e per il deficit del cofattore II dell'eparina: la predizione è solo un output del modello, senza supporto clinico o bibliografico.

Per l'**amenorrea**, exemestane sopprime gli estrogeni, quindi l'amenorrea è più correttamente un effetto farmacologico atteso o un esito legato al trattamento che un bersaglio terapeutico. La letteratura riguarda il recupero della funzione ovarica dopo chemioterapia e la soppressione ovarica nelle pazienti premenopausali con carcinoma mammario, non il trattamento dell'amenorrea con exemestane.

Per la trombofilia esiste solo un razionale debole e speculativo (meno estrogeni, minor ipercoagulabilità indotta da estrogeni), mentre per l'emicrania (comune e con aura del tronco encefalico) l'ipotesi estrogenica è teorica e gli inibitori dell'aromatasi possono causare cefalea.

## Evidenza da studi clinici

Al momento non risultano studi clinici correlati registrati per la predizione di rango 1 (deficit di antitrombina di tipo 2).

## Evidenza dalla letteratura

Per la predizione di rango 1 non è disponibile letteratura correlata. Di seguito la letteratura per il rango 2 (amenorrea), che resta indiretta:

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [23108951](https://pubmed.ncbi.nlm.nih.gov/23108951/) | 2013 | Coorte | Annals of Oncology | Incidenza e fattori predittivi del recupero della funzione ovarica in pazienti con carcinoma mammario e amenorrea indotta da chemioterapia passate da tamoxifene a exemestane |
| [26178334](https://pubmed.ncbi.nlm.nih.gov/26178334/) | 2015 | Revisione | Oncology (Williston Park) | Ruolo della soppressione ovarica nelle donne premenopausali con carcinoma mammario HR-positivo in fase precoce |
| [26951320](https://pubmed.ncbi.nlm.nih.gov/26951320/) | 2016 | Revisione | J Clin Oncol | Necessità del monitoraggio dell'estradiolo nelle donne in soppressione ovarica per carcinoma mammario |
| [31379370](https://pubmed.ncbi.nlm.nih.gov/31379370/) | 2019 | Revisione | Recenti Progressi in Medicina | Ruolo attuale degli analoghi LHRH nel carcinoma mammario precoce e avanzato in premenopausa |
| [28118723](https://pubmed.ncbi.nlm.nih.gov/28118723/) | 2016 | Revisione | Klinicka Onkologie | Trattamento con inibitori dell'aromatasi in postmenopausa e possibilità di gestirne gli effetti collaterali |

## Informazioni sul mercato italiano

Il testo dell'indicazione approvata e la forma farmaceutica non sono riportati nei dati.

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 045700010 | AROMASIN\*30 cpr rivestite 25 mg | MEDIFARM Srl | Autorizzata |
| 051334023 | AROMASIN\*30 cpr rivestite 25 mg | BB FARMA Srl | Autorizzata |
| 040320018 | EXEMESTANE\*30 cpr rivestite 25 mg | EG SpA | Autorizzata |
| 039850019 | EXEMESTANE\*30 cpr rivestite 25 mg | DOC GENERICI Srl | Autorizzata |
| 040940013 | EXEMESTANE\*30 cpr rivestite 25 mg | ZENTIVA ITALIA Srl | Autorizzata |
| 041190048 | NIBESTAN\*30 cpr rivestite 25 mg | WAVE PHARMA Srl | Autorizzata |
| 047266022 | AROMASIN\*30 cpr rivestite 25 mg | GMM FARMA Srl | Autorizzata |
| 040012015 | AXELTA\*30 cpr rivestite 25 mg | IST.GENTILI Srl | Autorizzata |
| 040886044 | EXEMESTANE\*30 cpr rivestite 25 mg | MYLAN SpA | Autorizzata |
| 040535041 | EXEMESTANE\*30 cpr rivestite 25 mg | SANDOZ SpA | Autorizzata |
| 040011013 | EXEGEN\*30 cpr rivestite 25 mg | GENETIC SpA | Autorizzata |
| 051334047 | AROMASIN\*30 cpr rivestite 25 mg | BB FARMA Srl | Autorizzata |
| 051334035 | AROMASIN\*30 cpr rivestite 25 mg | BB FARMA Srl | Autorizzata |
| 051334011 | AROMASIN\*30 cpr rivestite 25 mg | BB FARMA Srl | Autorizzata |
| 041398013 | MESTANE\*30 cpr rivestite 25 mg | SOPHOS BIOTECH Srl | Autorizzata |
| 047266034 | AROMASIN\*30 cpr rivestite 25 mg | GMM FARMA Srl | Autorizzata |
| 040275048 | EXEMESTANE\*30 cpr rivestite 25 mg | TEVA ITALIA Srl | Autorizzata |
| 042474015 | STANEXAM\*30 cpr rivestite 25 mg | ELLEVA PHARMA Srl | Autorizzata |
| 040900045 | MEXABREST\*30 cpr rivestite 25 mg | ACCORD HEALTHCARE SLU | Autorizzata |
| 034678033 | AROMASIN\*30 cpr rivestite 25 mg | PFIZER ITALIA Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.
I dati contengono solo una parte delle autorizzazioni; l'elenco può essere incompleto.

<!-- licenses:end -->

## Citotossicità

Exemestane è un farmaco antineoplastico (inibitore dell'aromatasi, terapia ormonale), non un citotossico convenzionale.

| Voce | Contenuto |
|------|------|
| Classificazione | Terapia ormonale/mirata (inibitore steroideo dell'aromatasi) |
| Rischio di mielosoppressione | Si rimanda alle avvertenze e precauzioni del foglio illustrativo |
| Classificazione emetogena | Si rimanda alle avvertenze e precauzioni del foglio illustrativo |
| Parametri da monitorare | Si rimanda al foglio illustrativo (tipicamente emocromo, funzionalità epatica e renale) |
| Protezione nella manipolazione | Si rimanda al foglio illustrativo |

## Considerazioni sulla sicurezza

Le informazioni su avvertenze e controindicazioni dal foglio illustrativo AIFA non sono disponibili nei dati compilati; si rimanda al foglio illustrativo.

**Interazioni farmacologiche:** la ricerca ha individuato 100 interazioni (20 mostrate nei dati). Quelle di livello **moderato** sono con **desametasone** e **troglitazone**. Le altre, tra cui pantoprazolo, morfina, metformina, omeprazolo, simvastatina, acido acetilsalicilico e rosuvastatina, hanno livello di gravità non classificato.

Nota di contesto: le condizioni trombofiliche predette sono rilevanti poiché gli inibitori dell'aromatasi hanno proprie avvertenze tromboemboliche, seppur inferiori a quelle del tamoxifene.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
Le predizioni si basano solo sul punteggio del modello (livello L5 per il rango 1; L4 per l'amenorrea, che è un effetto farmacologico atteso e non un obiettivo di riposizionamento). Mancano studi clinici, razionale meccanicistico e dati di sicurezza dal foglio illustrativo.

<!-- review:begin it-lic-20261106-exemestane-1 -->

> **Correzione di verifica (2026-11-06)**: Testo originale: «Mancano studi clinici, razionale meccanicistico e dati di sicurezza dal foglio illustrativo. Inoltre, tutte le autorizzazioni italiane sono cancellate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-exemestane-1 -->

**Per procedere sono necessari:**
- Scaricare e analizzare il foglio illustrativo AIFA (avvertenze e controindicazioni), lacuna bloccante per la valutazione di sicurezza
- Dati sul meccanismo d'azione da DrugBank
- Chiarimento delle indicazioni originali approvate e della forma farmaceutica
- Verifica del motivo della cancellazione delle autorizzazioni e dell'eventuale disponibilità attuale del prodotto
- Per qualsiasi indicazione candidata, razionale biologico credibile e dati preclinici o clinici prima di riconsiderare la decisione

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-06 | Rimosso: «Inoltre, tutte le autorizzazioni italiane sono cancellate» | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Aromasin (exemestane) prescribing information, Pharmacia & Upjohn Company LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=cf066b7a-032a-416c-8d40-15ba581423e3) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

