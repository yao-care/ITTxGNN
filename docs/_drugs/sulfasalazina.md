---
layout: default
title: Sulfasalazina
parent: Solo previsione del modello (L5)
nav_order: 512
evidence_level: L5
indication_count: 8
drugbank_id: DB00795
monitor_inn: "Sulfasalazine"
predicted_indications: ["brachydactyly-syndactyly syndrome", "colobomatous microphthalmia-rhizomelic dysplasia syndrome", "congenital hypotrichosis with juvenile macular dystrophy", "osteoarthritis", "WHIM syndrome", "acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis"]
last_modified_at: 2026-12-22
description: "Sulfasalazina: nuova indicazione prevista, Sindrome brachidattilia-sindattilia (brachydactyly-syndactyly syndrome) (livello di evidenza L5). In Italia, confezioni AIFA: 1 (autorizzate: 1)"
---

# Sulfasalazina
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **8** 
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

## Sulfasalazina: Sindrome brachidattilia-sindattilia (brachydactyly-syndactyly syndrome)
{: .text-alpha }

## Riepilogo in una frase

La sulfasalazina è un farmaco antinfiammatorio autorizzato in Italia, per il quale i dati locali non riportano il testo dell'indicazione approvata.
Il modello TxGNN prevede una possibile efficacia per la **sindrome brachidattilia-sindattilia (brachydactyly-syndactyly syndrome)**, ma la previsione si basa **solo sul modello**: nei dati compilati per questo report non risultano **né sperimentazioni cliniche né pubblicazioni** su questa malattia.

---

## Quadro di sintesi

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Sindrome brachidattilia-sindattilia (brachydactyly-syndactyly syndrome) |
| Punteggio di previsione TxGNN | 0.9994 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold (sospendere) |

---

## Perché questa previsione è (o non è) ragionevole?

Secondo la sezione «Clinical Pharmacology» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Sulfasalazina (traduzione non ufficiale): «Il meccanismo d'azione della sulfasalazina (SSZ) o dei suoi metaboliti, l'acido 5-aminosalicilico (5-ASA) e la sulfapiridina (SP), può essere correlato alle proprietà antinfiammatorie e/o immunomodulatorie osservate in modelli animali e in vitro, alla sua affinità per il tessuto connettivo e/o alla concentrazione relativamente elevata che raggiunge nei liquidi sierosi, nel fegato e nelle pareti intestinali, come dimostrato in studi autoradiografici sugli animali. Nella colite ulcerosa, studi clinici che hanno utilizzato la somministrazione rettale di SSZ, SP e 5-ASA hanno indicato che l'azione terapeutica principale potrebbe risiedere nella frazione 5-ASA.» Testo originale in inglese: "The mode of action of sulfasalazine (SSZ) or its metabolites, 5-aminosalicylic acid (5-ASA) and sulfapyridine (SP), may be related to the anti-inflammatory and/or immunomodulatory properties that have been observed in animal and in vitro models, to its affinity for connective tissue, and/or to the relatively high concentration it reaches in serous fluids, the liver and intestinal walls, as demonstrated in autoradiographic studies in animals. In ulcerative colitis, clinical studies utilizing rectal administration of SSZ, SP and 5-ASA have indicated that the major therapeutic action may reside in the 5-ASA moiety." ([DailyMed: Azulfidine En-Tabs (sulfasalazine) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b9ef541a-93c8-4428-ba45-398aa0b327d1), versione del 2026-10-27; consultato il 2026-12-21). Sulla base delle conoscenze generali, la sulfasalazina e i suoi metaboliti hanno un'attività antinfiammatoria, legata all'inibizione della via di segnalazione NF-κB e dell'antiporto cistina/glutammato xCT (SLC7A11).

La sindrome brachidattilia-sindattilia è una rara malformazione scheletrica congenita con una base genetica legata allo sviluppo. Non è stato stabilito alcun legame meccanicistico: non c'è una motivazione plausibile per cui un'attività antinfiammatoria possa modificare una condizione di questo tipo. L'alto punteggio del modello sembra riflettere più la struttura delle relazioni nei dati di addestramento che una reale base biologica.

---

## Evidenze da studi clinici

Attualmente non risultano studi clinici registrati correlati.

---

## Evidenze dalla letteratura

Attualmente non risulta letteratura correlata disponibile.

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 012048043 | SALAZOPYRIN EN\*100 cpr gastrores 500 mg flacone | PFIZER ITALIA Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

Per le informazioni di sicurezza si rimanda al foglio illustrativo.

---

## Conclusione e prossimi passi

**Decisione: Hold (sospendere)**

**Motivazione:**
La previsione per la sindrome brachidattilia-sindattilia è priva di qualsiasi studio clinico o pubblicazione di supporto e di un razionale meccanicistico plausibile. Il livello di evidenza è quindi L5.

**Per procedere sarebbe necessario:**
- Dati sul meccanismo d'azione della sulfasalazina e un'analisi del possibile legame con la biologia della malattia
- Evidenze precstudiate (in vitro o su modelli animali) che indichino un effetto sulla patogenesi di questa sindrome
- Acquisizione e analisi del foglio illustrativo AIFA (avvertenze, controindicazioni, interazioni) per la valutazione di sicurezza
- Valutazione della compatibilità della via di somministrazione e della rilevanza per una popolazione pediatrica/congenita

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale); le predizioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-12-21 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Azulfidine En-Tabs (sulfasalazine) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b9ef541a-93c8-4428-ba45-398aa0b327d1) |
| 2026-12-21 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Azulfidine En-Tabs (sulfasalazine) prescribing information, Pfizer Laboratories Div Pfizer Inc](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=b9ef541a-93c8-4428-ba45-398aa0b327d1) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

