---
layout: default
title: Labetalol
parent: Solo previsione del modello (L5)
nav_order: 251
evidence_level: L5
indication_count: 3
last_modified_at: 2026-11-24
monitor_inn: "labetalol"
predicted_indications: ["malignant hypertensive renal disease", "pulmonary hypertension owing to lung disease and/or hypoxia", "pulmonary hypertension with unclear multifactorial mechanism"]
description: "Labetalol: nuova indicazione prevista, Malignant hypertensive renal disease (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Labetalol
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **3** 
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

## Labetalol: Malignant hypertensive renal disease
{: .text-alpha }

## Riepilogo in una frase

Il labetalolo è un farmaco bloccante alfa-1 e beta-adrenergico non selettivo, originariamente usato per i disturbi ipertensivi e l'ipertensione.
Il modello TxGNN prevede che possa essere efficace per l'**ipertensione renovascolare maligna**, ma il supporto è molto debole: **nessuno studio clinico** registrato e **una sola pubblicazione** (un caso clinico, non diretto sull'indicazione).

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Malignant hypertensive renal disease |
| Punteggio di previsione TxGNN | 0.9908 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

## Perché questa previsione è plausibile?

Il labetalolo combina il blocco dei recettori alfa-1 e beta non selettivo. Riduce le resistenze vascolari sistemiche e, tramite il blocco beta, può ridurre l'attività reninica. Questo offre una base farmacologica per l'ipertensione maligna di origine renovascolare. Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Labetalol (traduzione non ufficiale): «Il labetalolo possiede attività di blocco competitivo sia alfa1-adrenergico sia beta-adrenergico. Nell'uomo, il rapporto tra blocco alfa e blocco beta è stato stimato pari a circa 1:7 dopo somministrazione endovenosa.» Testo originale in inglese: "Labetalol has both competitive alpha1-adrenergic blocking and competitive beta-adrenergic blocking activity. In man, the ratio of alpha- to beta-blockade has been estimated to be approximately 1:7 following intravenous administration." ([DailyMed: Labetalol Hcl In Dextrose (labetalol hydrochloride) prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=99a715a0-4579-410c-b102-7ef6fab8db55), versione del 2025-12-19; consultato il 2026-11-19).

Va sottolineato che si tratta sostanzialmente di un'estensione dell'indicazione ipertensiva già esistente, più che di un vero riposizionamento. L'unica pubblicazione collegata descrive un caso di ipertensione maligna indotta da allucinogeni con vasculite, in cui labetalolo e minoxidil sono stati usati per il controllo iniziale della pressione. Non fornisce prove dirette sull'efficacia del labetalolo in questa condizione. Il punteggio elevato di TxGNN è solo una previsione computazionale.

Anche per le altre tre previsioni a punteggio simile il supporto è debole:
- **Ipertensione maligna con malattia renale ipertensiva** (0.9908): plausibile per la riduzione pressoria, ma senza studi né letteratura; andrebbero valutati gli esiti renali.
- **Ipertensione polmonare da malattia polmonare e/o ipossia** (0.9908): legame meccanicistico debole. Il blocco beta non selettivo può peggiorare il broncospasmo e l'ipossia. Le 10 pubblicazioni recuperate riguardano soprattutto ipertensione sistemica o gestazionale, intossicazione da beta-bloccanti e modelli animali; nessuna valuta il labetalolo nell'ipertensione polmonare.
- **Ipertensione polmonare ad aspetto multifattoriale non chiaro** (0.9908): nessuna base meccanicistica diretta, poiché il labetalolo agisce sul tono vascolare sistemico e non sul rimodellamento vascolare polmonare; i beta-bloccanti sono usati con cautela per il possibile effetto negativo sul ventricolo destro.

## Evidenze da studi clinici

Al momento nessuno studio clinico correlato risulta registrato.

## Evidenze dalla letteratura

Per la previsione principale (ipertensione renovascolare maligna):

<!-- review:begin it-lic-20261106-labetalol-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Entrambe le autorizzazioni, intestate a TEOFARMA Srl, risultano revocate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-labetalol-1 -->

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [7242419](https://pubmed.ncbi.nlm.nih.gov/7242419/) | 1981 | Caso clinico | The Medical Journal of Australia | Ipertensione maligna in un giovane di 20 anni con vasculite indotta da allucinogeni; risposta al prednisone; labetalolo e minoxidil utili nel controllo iniziale della pressione |

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 023578014 | TRANDATE\*30 cpr 100 mg | TEOFARMA Srl | Autorizzata |
| 023578038 | TRANDATE\*30 cpr 200 mg | TEOFARMA Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni sulla sicurezza

I dati su avvertenze e controindicazioni dal foglietto illustrativo non sono disponibili; si rimanda al foglietto illustrativo.

- **Controindicazioni dal grafo di conoscenza (non da testo di etichetta)**: tra le condizioni associate figurano insufficienza epatica, encefalopatia epatica, malattia renale, anuria, diabete mellito e chetoacidosi diabetica, blocco atrioventricolare, enfisema polmonare e malattie bronchiali, lupus eritematoso sistemico, pancreatite, gotta, ipotensione e disturbi d'ansia/nevrotici.
- **Interazioni farmacologiche**: sono state rilevate 241 interazioni. Tra quelle mostrate:
  - **Maggiori**: epinefrina, dolasetron.
  - **Moderate**: corticosteroidi (idrocortisone, desametasone, betametasone, triamcinolone, budesonide), anticolinergici (atropina, ioscimamina, metscopolamina, diciclomina), morfina, cimetidina, canagliflozin, dapagliflozin, clorpropamide, sali di calcio.
  - **Minori**: acido acetilsalicilico, ossido di magnesio.

Nell'ipertensione polmonare da malattia polmonare il blocco beta non selettivo pone un potenziale problema di sicurezza.

## Conclusioni e prossimi passi

**Decisione: Hold**

**Motivazione:**
Tutte le previsioni sono a livello di evidenza L5, senza studi clinici e con letteratura non pertinente. L'ipertensione maligna renovascolare e renale è in gran parte un'estensione dell'indicazione ipertensiva già nota, mentre per l'ipertensione polmonare il legame meccanicistico è debole e il profilo di sicurezza preoccupante.

**Per procedere sono necessari:**
- Foglietto illustrativo AIFA con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- Dati sul meccanismo d'azione (ad esempio da DrugBank)
- Verifica dello stato regolatorio e della disponibilità commerciale attuale del labetalolo in Italia
- Revisione mirata della letteratura sull'uso del labetalolo nell'ipertensione maligna e renovascolare, con valutazione degli esiti renali
- Esclusione dell'ipertensione polmonare dalle priorità, salvo nuove evidenze dirette

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Entrambe le autorizzazioni, intestate a TEOFARMA Srl, risultano revocate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Labetalol Hcl In Dextrose (labetalol hydrochloride) prescribing information, Hikma Pharmaceuticals USA Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=99a715a0-4579-410c-b102-7ef6fab8db55) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

