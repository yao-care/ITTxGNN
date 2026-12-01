---
layout: default
title: Famotidine
parent: Solo previsione del modello (L5)
nav_order: 190
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
monitor_inn: "Famotidine"
predicted_indications: ["duodenal obstruction", "abnormality of glucagon secretion", "multiple endocrine neoplasia", "acne (disease)"]
description: "Famotidine: nuova indicazione prevista, Duodenal obstruction (livello di evidenza L5). In Italia, confezioni AIFA: 2 (autorizzate: 2)"
---

# Famotidine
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

## Famotidine: Duodenal obstruction
{: .text-alpha }

## Sintesi

La famotidina è un antagonista dei recettori H2 dell'istamina, originariamente impiegato per ulcera gastrica e duodenale, malattia da reflusso gastroesofageo, esofagite e sindrome di Zollinger-Ellison.
Tra le indicazioni previste, quella con le evidenze più solide è la **malattia ulcerosa peptica** (8 studi clinici, di cui uno di fase 3), che però rientra già negli usi originari del farmaco e quindi non rappresenta un vero riposizionamento.

---

## Quadro Generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Duodenal obstruction |
| Punteggio di predizione TxGNN | 0.9999 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 2 su 2) |
| Numero di autorizzazioni | 2 (valide: 2) |
| Decisione raccomandata | Hold |

---

## Perché questa predizione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Famotidine (traduzione non ufficiale): «La famotidina è un inibitore competitivo dei recettori dell'istamina-2 (H2). La principale attività farmacologica clinicamente rilevante della famotidina è l'inibizione della secrezione gastrica. Sia la concentrazione acida sia il volume della secrezione gastrica sono soppressi dalla famotidina, mentre le variazioni della secrezione di pepsina sono proporzionali al volume secreto.» Testo originale in inglese: "Famotidine is a competitive inhibitor of histamine-2 (H2) receptors. The primary clinically important pharmacologic activity of famotidine is inhibition of gastric secretion. Both the acid concentration and volume of gastric secretion are suppressed by famotidine, while changes in pepsin secretion are proportional to volume output." ([DailyMed: Pepcid (famotidine) prescribing information, Bausch Health US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a06502d9-7903-4f37-833e-e5763d502def), versione del 2024-06-01; consultato il 2026-11-19). In base alle informazioni note, la famotidina è un antagonista selettivo del recettore H2 (gene HRH2) che riduce la secrezione acida gastrica, e la sua efficacia nelle patologie acido-correlate è consolidata.

Nel reflusso duodeno-gastrico, la riduzione dell'acidità potrebbe attenuare il danno mucosale causato dal contenuto duodenale refluito. Tuttavia, il farmaco non agisce direttamente sul reflusso biliare: il beneficio sarebbe quindi sintomatico e indiretto, non risolutivo.

Le due pubblicazioni disponibili (uno studio del 2003 su pazienti critici e un rapporto del 2004 in lingua non inglese su stadi precoci della malattia da reflusso gastroduodenale con famotidina 20 mg due volte al giorno) sono insufficienti per confermare l'ipotesi.

---

## Evidenze da Studi Clinici

Attualmente non risultano studi clinici registrati correlati al reflusso duodeno-gastrico.

*Nota: per la malattia ulcerosa peptica (indicazione già nell'etichetta) sono presenti 8 studi registrati, tra cui NCT00229424 (fase 3, n=325, lafutidina vs famotidina nell'esofagite da reflusso lieve), NCT01180179 (fase 4, n=228, prevenzione del sanguinamento ulceroso ricorrente) e NCT00843063 (fase 4, n=161, famotidina vs pantoprazolo). Sono riportati solo a titolo di contesto.*

---

## Evidenze dalla Letteratura

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [12532466](https://pubmed.ncbi.nlm.nih.gov/12532466/) | 2003 | Studio clinico (pazienti critici, disegno non chiaro) | World J Gastroenterol | Valuta l'effetto della famotidina sul reflusso gastroesofageo e duodeno-gastro-esofageo in pazienti critici e ne esplora i possibili meccanismi |
| [16259441](https://pubmed.ncbi.nlm.nih.gov/16259441/) | 2004 | Rapporto clinico (non in inglese) | Eksp Klin Gastroenterol | Efficacia di famotidina 20 mg due volte al giorno nelle fasi iniziali della malattia da reflusso gastroduodenale (gradi 0 e 1 della scala di Savary-Miller modificata) |

---

## Informazioni sul Mercato Italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 034433122 | FAMOTIDINA\*20 cpr rivestite 40 mg | EG SpA | Autorizzata |
| 034433096 | FAMOTIDINA\*10 cpr rivestite 40 mg | EG SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla Sicurezza

- **Controindicazioni (da relazioni del grafo di conoscenza, non da testo di scheda tecnica)**: il grafo associa il farmaco a patologie come malattia renale e insufficienza renale, malattia epatica, malattia della colecisti, nefrolitiasi, ipercalcemia, iperparatiroidismo, sarcoidosi, diarrea, stipsi e varie forme di tumore gastrico (carcinoma gastrico, linite plastica, adenocarcinoma diffuso). Si tratta di indicazioni da verificare, non di controindicazioni ufficiali.
- **Interazioni**: l'analisi non ha evidenziato interazioni farmacologiche cliniche; sono emersi solo i bersagli farmacologici noti, il recettore H2 (HRH2) e il recettore del gusto amaro TAS2R31.

Per le avvertenze ufficiali, fare riferimento alla scheda tecnica.

---

## Conclusioni e Prossimi Passi

**Decisione: Hold**

**Motivazione:**
Per il reflusso duodeno-gastrico l'evidenza è di livello L4: nessuno studio clinico registrato e solo due pubblicazioni deboli, con un meccanismo solo indiretto.

<!-- review:begin it-lic-20261106-famotidine-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Per il reflusso duodeno-gastrico l'evidenza è di livello L4: nessuno studio clinico registrato e solo due pubblicazioni deboli, con un meccanismo solo indiretto. Inoltre in Italia risultano solo autorizzazioni cancellate, il che limita la fattibilità pratica.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-famotidine-1 -->

**Per procedere sono necessari:**
- Studi clinici controllati sul reflusso duodeno-gastrico con endpoint chiari
- Dati dettagliati sul meccanismo d'azione
- Acquisizione e analisi delle avvertenze e controindicazioni dalla scheda tecnica AIFA (lacuna bloccante per lo screening di sicurezza)
- Verifica della disponibilità del prodotto sul mercato italiano e di eventuali formulazioni alternative

*Nota sulle altre predizioni: la malattia ulcerosa peptica (L1, "Proceed with Guardrails") coincide con un'indicazione già approvata, e la famotidina risulta in genere meno efficace degli inibitori di pompa protonica nella prevenzione delle recidive in utilizzatori di aspirina o tienopiridine. Il gastrojejunal ulcer e la gastroduodenite (L3) sono questioni di ricerca; le restanti predizioni (ostruzione duodenale, alterazione della secrezione di glucagone, acne) hanno evidenza scarsa o assente.*

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Inoltre in Italia risultano solo autorizzazioni cancellate, il che limita la fattibilità pratica» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Pepcid (famotidine) prescribing information, Bausch Health US LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=a06502d9-7903-4f37-833e-e5763d502def) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

