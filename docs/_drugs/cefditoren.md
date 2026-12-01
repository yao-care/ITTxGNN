---
layout: default
title: Cefditoren
parent: Solo previsione del modello (L5)
nav_order: 94
evidence_level: L5
indication_count: 1
monitor_inn: "CEFDITOREN"
predicted_indications: ["rheumatoid arthritis"]
last_modified_at: 2026-11-24
description: "Cefditoren: nuova indicazione prevista, Artrite reumatoide (livello di evidenza L5). Indicazione originale: Non disponibile nei dati compilati (il testo dell'indicazione autoriz…"
---

# Cefditoren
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

## Cefditoren: dall'infezione batterica all'artrite reumatoide
{: .text-alpha }

## Sintesi in una frase

Cefditoren è una cefalosporina orale di terza generazione (somministrata come profarmaco cefditoren pivoxil), autorizzata in Italia come antibatterico. Il modello TxGNN prevede una possibile efficacia nell'**artrite reumatoide**, ma al momento **non risultano studi clinici né pubblicazioni** a sostegno di questa direzione: la previsione si basa solo sul modello.

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non disponibile nei dati compilati (il testo dell'indicazione autorizzata è vuoto in tutte le autorizzazioni) |
| Nuova indicazione prevista | Artrite reumatoide |
| Punteggio di previsione TxGNN | 0,9902 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 3 su 3) |
| Numero di autorizzazioni | 3 (valide: 3) |
| Decisione raccomandata | Hold (sospendere) |

## Perché questa previsione potrebbe essere ragionevole?

I dati compilati non riportano il meccanismo d'azione registrato. In base alle conoscenze generali, cefditoren agisce inibendo la sintesi della parete cellulare batterica attraverso il legame con le proteine che legano la penicillina (PBP). È un'azione antibatterica.

L'artrite reumatoide è invece una malattia autoimmune, guidata da infiammazione sinoviale con coinvolgimento di TNF, IL-6 e vie dei linfociti T e B. Non esiste un meccanismo consolidato che colleghi l'azione antibatterica di cefditoren a questa fisiopatologia.

Il punteggio elevato (0,9902) proviene dal modello TxGNN (deep learning) e potrebbe riflettere similarità apprese dal modello tra malattie correlate, non un'evidenza biologica. Ipotesi come un effetto indiretto tramite modulazione del microbioma o riacutizzazioni innescate da infezioni sono puramente speculative e non supportate dai dati disponibili. Anche il livello di evidenza è L5 perché nessuno studio citato riguarda direttamente l'artrite reumatoide.

## Evidenza dagli studi clinici

Attualmente non risultano studi clinici correlati registrati.

## Evidenza dalla letteratura

Attualmente non è disponibile letteratura correlata.

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 037146040 | GIASION\*10 cpr rivestite 400 mg | ZAMBON ITALIA Srl | Autorizzata |
| 037147028 | REDEGUAN\*20 cpr rivestite 200 mg | ZAMBON ITALIA Srl | Autorizzata |
| 037146026 | GIASION\*20 cpr rivestite 200 mg | ZAMBON ITALIA Srl | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

Le autorizzazioni riguardano il principio attivo singolo; lo stato aggiornato di ciascuna è nella tabella qui sopra.

<!-- review:begin it-lic-20261201s-cefditoren-1 -->

> **Correzione di verifica (2026-12-01)**: Testo originale: «Tutte e tre le autorizzazioni sono valide e riguardano il principio attivo singolo.» Rimossi i numeri e gli stati fissi delle autorizzazioni (verifica del 2026-12-01), perché cambiano con i dati AIFA aggiornati ogni settimana; i numeri e lo stato aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261201s-cefditoren-1 -->

## Considerazioni sulla sicurezza

**Interazioni farmacologiche** (27 interazioni registrate; di seguito le principali, tutte di livello moderato):

- **Antiacidi e sali di alluminio, calcio, magnesio e sodio:** idrossido di alluminio, carbonato di calcio, magaldrato, carbonato/idrossido/ossido di magnesio, citrato di sodio, bicarbonato di sodio
- **Antagonisti dei recettori H2:** famotidina, ranitidina (anche come bismuto citrato), cimetidina, nizatidina
- **Inibitori di pompa protonica:** omeprazolo, esomeprazolo, lansoprazolo, dexlansoprazolo, pantoprazolo, rabeprazolo
- **Anticoagulanti:** dicumarolo

Per avvertenze e controindicazioni si rimanda al foglio illustrativo.

## Conclusione e prossimi passi

**Decisione: Hold (sospendere)**

**Motivazione:**
La previsione per l'artrite reumatoide poggia solo sul punteggio del modello, senza studi clinici, pubblicazioni o un meccanismo plausibile che colleghi un antibiotico a una malattia autoimmune. L'evidenza è di livello L5.

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (MOA) e analisi di un'eventuale correlazione biologica con l'artrite reumatoide
- Testo delle indicazioni autorizzate AIFA, per chiarire l'indicazione originale
- Avvertenze e controindicazioni dal foglio illustrativo AIFA, necessarie per lo screening di sicurezza
- Studi preclinici o clinici che valutino direttamente cefditoren nell'artrite reumatoide
- Valutazione della compatibilità delle vie di somministrazione e della similarità con l'indicazione originale

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti.

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-12-01 | „Tutte e tre le autorizzazioni sono valide e riguardano il principio attivo singolo.“ → „Le autorizzazioni riguardano il principio attivo singolo; lo stato aggiornato di ciascuna …“ | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

