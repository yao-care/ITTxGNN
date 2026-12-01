---
layout: default
title: Fluocinolone Acetonide
parent: Solo previsione del modello (L5)
nav_order: 203
evidence_level: L5
indication_count: 1
last_modified_at: 2026-11-24
monitor_inn: "FLUOCINOLONE ACETONIDE"
predicted_indications: ["lichen planus pemphigoides"]
description: "Fluocinolone Acetonide: nuova indicazione prevista, Lichen planus pemphigoides (livello di evidenza L5). In Italia, confezioni AIFA: 1 (autorizzate: 1)"
---

# Fluocinolone Acetonide
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **1** 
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

## Fluocinolone Acetonide: Lichen planus pemphigoides
{: .text-alpha }

## Sintesi in una frase

Il fluocinolone acetonide è un corticosteroide topico, originariamente impiegato per dermatiti, eczemi e altre dermatosi infiammatorie e pruriginose. Il modello TxGNN prevede che possa essere efficace per il **lichen planus ipertrofico**, ma al momento **non risultano studi clinici né pubblicazioni** nei dati compilati per questo report: il supporto è esclusivamente computazionale.

## Quadro d'insieme

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Lichen planus pemphigoides |
| Punteggio di predizione TxGNN | 0.9934 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

## Perché questa predizione è ragionevole?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Fluocinolone Acetonide (traduzione non ufficiale): «I corticosteroidi svolgono un ruolo nella segnalazione cellulare, nella funzione immunitaria, nell'infiammazione e nella regolazione proteica; tuttavia, il preciso meccanismo d'azione nella psoriasi del cuoio capelluto non è noto.» Testo originale in inglese: "Corticosteroids play a role in cellular signaling, immune function, inflammation, and protein regulation; however, the precise mechanism of action in psoriasis of the scalp is unknown." ([DailyMed: Derma-Smoothe/Fs (fluocinolone acetonide) prescribing information, Royal Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=113e167a-a9fe-440e-9446-d6d87963ef46), versione del 2026-10-27; consultato il 2026-11-19). Dai dati di farmacologia compilati risulta comunque che il fluocinolone acetonide agisce sul **recettore dei glucocorticoidi (NR3C1)**, con effetti antinfiammatori e immunosoppressori tipici della classe dei corticosteroidi.

Tra le indicazioni originali figura la categoria generale "lichen disease". Il lichen planus ipertrofico è una dermatosi infiammatoria mediata dai linfociti T, e i corticosteroidi topici potenti sono un trattamento standard di prima linea per le varianti di lichen planus. Il punteggio elevato di TxGNN riflette verosimilmente la vicinanza con questa indicazione già esistente.

Il razionale biologico è dunque plausibile, ma si basa su conoscenze di classe e non su dati specifici presenti in questo report.

## Evidenze da studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenze dalla letteratura

Attualmente non risulta letteratura correlata disponibile.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 021822010 | FLUOVITEF\*crema derm 30 g 0,025% | TEOFARMA Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

## Considerazioni di sicurezza

- **Controindicazioni (dalle relazioni del grafo di conoscenza, non dal foglio illustrativo)**: scottature solari, cheratite da herpes simplex, insufficienza surrenalica / morbo di Addison, infezioni da herpes simplex, glaucoma, atrofia cutanea, teleangectasie e malattie capillari, teleangectasia emorragica ereditaria, malattia vascolare periferica / arteriopatia periferica / claudicatio intermittens, herpes zoster del ganglio genicolato, dermatite, infezioni fungine oculari, tubercolosi oculare, ulcera corneale micotica.
- **Interazioni farmacologiche**: sono state identificate 9 interazioni con farmaci quali desametasone, cetirizina, citalopram, acido valproico, paracetamolo, digossina, levotiroxina, acido alendronico e clonazepam; per tutte il livello di gravità non è classificato. È inoltre registrata l'interazione farmacologica con il recettore dei glucocorticoidi, che è il bersaglio del farmaco.
- Le avvertenze e le controindicazioni del foglio illustrativo AIFA non sono state reperite: fare riferimento al foglio illustrativo per le informazioni complete.

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La predizione si basa solo sul modello TxGNN e su un razionale di classe, senza studi clinici né letteratura nei dati compilati.

<!-- review:begin it-lic-20261106-fluocinolone_acetonide-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La predizione si basa solo sul modello TxGNN e su un razionale di classe, senza studi clinici né letteratura nei dati compilati. In più, l'unica autorizzazione italiana è cancellata, il che limita la disponibilità pratica a breve termine.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-fluocinolone_acetonide-1 -->

**Per procedere sono necessari:**
- Una ricerca mirata di letteratura e studi clinici sui corticosteroidi topici nel lichen planus ipertrofico
- I dati sul meccanismo d'azione da DrugBank
- Il foglio illustrativo AIFA con avvertenze e controindicazioni (lacuna bloccante per lo screening di sicurezza)
- La verifica della disponibilità in Italia di prodotti topici a base di fluocinolone acetonide e della compatibilità di via di somministrazione
- Una valutazione del rischio di atrofia cutanea, in particolare per la variante atrofica anulare

<!-- review:begin it-lic-20261201s-fluocinolone_acetonide-1 -->

> **Correzione di verifica (2026-12-01)**: Testo originale: «La verifica della disponibilità di prodotti topici a base di fluocinolone acetonide attualmente in commercio in Italia e della compatibilità di via di somministrazione» Rimossi i numeri e gli stati fissi delle autorizzazioni (verifica del 2026-12-01), perché cambiano con i dati AIFA aggiornati ogni settimana; i numeri e lo stato aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261201s-fluocinolone_acetonide-1 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «In più, l'unica autorizzazione italiana è cancellata, il che limita la disponibilità pratica a breve termine» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Derma-Smoothe/Fs (fluocinolone acetonide) prescribing information, Royal Pharmaceuticals](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=113e167a-a9fe-440e-9446-d6d87963ef46) |
| 2026-12-01 | „- La verifica della disponibilità di prodotti topici a base di fluocinolone acetonide attu…“ → „- La verifica della disponibilità in Italia di prodotti topici a base di fluocinolone acet…“ | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

