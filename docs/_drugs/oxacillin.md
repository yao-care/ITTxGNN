---
layout: default
title: Oxacillin
parent: Solo previsione del modello (L5)
nav_order: 332
evidence_level: L5
indication_count: 4
last_modified_at: 2026-11-24
description: "Oxacillin: nuova indicazione prevista, Epiglottite (livello di evidenza L5). Indicazione originale: Infezioni da Staphylococcus aureus e infezioni stafilococciche (farin…"
monitor_inn: "oxacillin"
predicted_indications: ["epiglottitis", "laryngitis", "bacterial arthritis", "urinary tract infection (disease)"]
---

# Oxacillin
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

## Oxacillina: da infezioni stafilococciche a epiglottite
{: .text-alpha }

## Sintesi in una frase

L'oxacillina è una penicillina resistente alle penicillinasi, utilizzata originariamente per le infezioni da *Staphylococcus aureus* e altre infezioni stafilococciche (faringite, polmonite stafilococcica, sinusite).
Il modello TxGNN prevede che possa essere efficace per l'**epiglottite**, con un punteggio molto alto (0,9990), ma finora **non sono disponibili studi clinici né pubblicazioni** a sostegno di questa indicazione specifica.
Si tratta quindi di una previsione puramente computazionale.

---

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Infezioni da *Staphylococcus aureus* e infezioni stafilococciche (faringite, polmonite stafilococcica, sinusite); il testo dell'indicazione approvata AIFA non è disponibile |
| Nuova indicazione prevista | Epiglottite |
| Punteggio di previsione TxGNN | 0,9990 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 1 su 1) |
| Numero di autorizzazioni | 1 (valide: 1) |
| Decisione raccomandata | Hold |

---

## Perché questa previsione è plausibile?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Oxacillin (traduzione non ufficiale): «Le penicilline resistenti alle penicillinasi esercitano un'azione battericida nei confronti dei microrganismi sensibili alla penicillina durante la fase di moltiplicazione attiva. Tutte le penicilline inibiscono la biosintesi della parete cellulare batterica.» Testo originale in inglese: "Penicillinase-resistant penicillins exert a bactericidal action against penicillin susceptible microorganisms during the state of active multiplication. All penicillins inhibit the biosynthesis of the bacterial cell wall." ([DailyMed: oxacillin prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d893e45b-7f18-4c67-b10c-1e2e52a6b3ef), versione del 2026-08-31; consultato il 2026-11-19). L'oxacillina è una beta-lattamina resistente alle penicillinasi: inibisce la sintesi della parete cellulare batterica legandosi alle proteine leganti le penicilline (PBP). La sua efficacia nelle infezioni da stafilococco sensibile alla meticillina è consolidata.

L'epiglottite è un'infezione batterica della regione sopraglottica. La causa classica è *Haemophilus influenzae* di tipo b, ma possono essere coinvolti anche *S. aureus* e gli streptococchi. Il punteggio elevato proviene dal modello TxGNN (deep learning) e può riflettere somiglianze che il modello ha appreso tra malattie correlate, non evidenze biologiche.

Vi sono però limiti importanti: l'oxacillina ha scarsa attività su *H. La rilevanza pratica di questa previsione è quindi limitata.

<!-- review:begin it-lic-20261106-oxacillin-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Vi sono però limiti importanti: l'oxacillina ha scarsa attività su *H. influenzae* e il prodotto non è più in commercio in Italia (autorizzazione revocata).» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-oxacillin-1 -->

Per completezza, le altre previsioni del modello sono:

| Posizione | Indicazione prevista | Punteggio | Evidenza | Note |
|------|------|------|------|------|
| 2 | Laringite | 0,9973 | L5 | Spesso virale e autolimitante; razionale debole |
| 3 | Artrite batterica | 0,9950 | L5 | *S. aureus* è la prima causa; estensione dell'indicazione stafilococcica esistente |
| 4 | Infezione delle vie urinarie | 0,9903 | L4 | Gli uropatogeni dominanti sono Gram-negativi, non coperti dall'oxacillina |

---

## Evidenze da studi clinici

Al momento non risultano studi clinici correlati registrati.

---

## Evidenze dalla letteratura

Al momento non è disponibile letteratura correlata all'epiglottite.

A titolo informativo, per la seconda previsione per evidenza (artrite batterica) sono state reperite 20 pubblicazioni, in gran parte indirette: revisioni sul trattamento delle infezioni da *S. aureus* e sulla gestione delle infezioni osteoarticolari (che indicano nafcillina/oxacillina o cefazolina come scelta per i ceppi MSSA), studi epidemiologici e casistiche. Non vi sono studi specifici sull'oxacillina; è presente anche una segnalazione di sindrome DRESS indotta da oxacillina (PMID [29129411](https://pubmed.ncbi.nlm.nih.gov/29129411/)) e una di leucopenia e granulocitopenia dopo terapia ad alte dosi (PMID [860144](https://pubmed.ncbi.nlm.nih.gov/860144/)).

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 020711065 | PENSTAPHO\*1 fiala IM EV 1 g + 1 fiala solv | LABORATOIRES DELBERT | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

- **Controindicazioni (da grafo di conoscenza, non da scheda tecnica):** malattia renale, piureter, colite da *Clostridium difficile*, enterocolite necrotizzante perinatale, mononucleosi infettiva, sindrome da infezione cronica da virus di Epstein-Barr.
- **Interazioni farmacologiche:** rilevate 41 interazioni; tra le principali di livello moderato figurano doxiciclina, tetraciclina, minociclina, picosolfato e iodio I-131. Claritromicina è di livello minore. Per altre (ad es. morfina, omeprazolo, vancomicina, metronidazolo, prednisone) il livello non è classificato.
- **Segnali di sicurezza dalla letteratura:** reazioni da ipersensibilità (DRESS) e leucopenia/granulocitopenia con terapia ad alte dosi.

Per le avvertenze complete fare riferimento al foglietto illustrativo.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per l'epiglottite si basa solo sul modello (L5), senza studi né pubblicazioni, e l'oxacillina ha scarsa attività sull'agente classico (*H. influenzae*). Per le infezioni stafilococciche esistono alternative consolidate.

<!-- review:begin it-lic-20261106-oxacillin-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Il prodotto è inoltre revocato in Italia, e per le infezioni stafilococciche esistono alternative consolidate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-oxacillin-2 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione dettagliati (ad es. da DrugBank)
- Avvertenze e controindicazioni dal foglietto illustrativo AIFA (lacuna bloccante per lo screening di sicurezza)
- Evidenze cliniche o microbiologiche specifiche sull'oxacillina nell'epiglottite
- Valutazione di fattibilità regolatoria
- Se si vuole un'opzione più solida, valutare l'artrite batterica da MSSA, che è un'estensione dell'indicazione stafilococcica esistente (livello L4), previa revisione sistematica di dati specifici sull'oxacillina

<!-- review:begin it-lic-20261106-oxacillin-3 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Valutazione di fattibilità regolatoria, dato lo stato di autorizzazione revocata» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-oxacillin-3 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «influenzae* e il prodotto non è più in commercio in Italia (autorizzazione revocata)» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Il prodotto è inoltre revocato in Italia, e p» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «dato lo stato di autorizzazione revocata» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: oxacillin prescribing information, Baxter Healthcare Corporation](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=d893e45b-7f18-4c67-b10c-1e2e52a6b3ef) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

