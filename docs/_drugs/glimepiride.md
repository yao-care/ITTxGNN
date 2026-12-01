---
layout: default
title: Glimepiride
parent: Solo previsione del modello (L5)
nav_order: 223
evidence_level: L5
indication_count: 9
last_modified_at: 2026-11-24
description: "Glimepiride: nuova indicazione prevista, Sindrome della persona rigida classica (classic stiff person syndrome) (livello di evidenza L5). Indicazione originale: Diabete mellito di tipo 2"
monitor_inn: "GLIMEPIRIDE"
predicted_indications: ["classic stiff person syndrome", "focal stiff limb syndrome", "opsismodysplasia", "thiamine-responsive dysfunction syndrome", "drug-induced localized lipodystrophy", "centrifugal lipodystrophy", "pressure-induced localized lipoatrophy", "idiopathic localized lipodystrophy", "pancreatic agenesis"]
---

# Glimepiride
{: .fs-9 }

Livello di evidenza: **L5** | Indicazioni previste: **9** 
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

## Glimepiride: dal diabete mellito di tipo 2 alla sindrome della persona rigida classica
{: .text-alpha }

## Sintesi in una frase

Glimepiride è una sulfonilurea usata per il trattamento del diabete mellito di tipo 2.
Il modello TxGNN ne prevede una possibile efficacia nella **sindrome della persona rigida classica**,
ma per questa direzione **non risulta alcuno studio clinico né alcuna pubblicazione** nei dati compilati per questo report: la previsione è puramente computazionale.

---

## Quadro generale

| Voce | Contenuto |
|------|------|
| Indicazione originale | Diabete mellito di tipo 2 |
| Nuova indicazione prevista | Sindrome della persona rigida classica (classic stiff person syndrome) |
| Punteggio di predizione TxGNN | 0,9975 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 15 su 16) |
| Numero di autorizzazioni | 16 (valide: 15) |
| Decisione raccomandata | Hold |

---

## Perché questa previsione potrebbe (o non potrebbe) essere ragionevole

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Glimepiride (traduzione non ufficiale): «Glimepiride abbassa la glicemia principalmente stimolando il rilascio di insulina dalle cellule beta pancreatiche. Le sulfoniluree si legano al recettore delle sulfoniluree nella membrana plasmatica delle cellule beta pancreatiche, determinando la chiusura del canale del potassio ATP-sensibile e stimolando così il rilascio di insulina.» Testo originale in inglese: "Glimepiride primarily lowers blood glucose by stimulating the release of insulin from pancreatic beta cells. Sulfonylureas bind to the sulfonylurea receptor in the pancreatic beta-cell plasma membrane, leading to closure of the ATP-sensitive potassium channel, thereby stimulating the release of insulin." ([DailyMed: Glimepiride 3 Mg (glimepiride) prescribing information, Lifsa Drugs LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=51157849-7990-4a8b-ae50-eda1baf93cfa), versione del 2024-08-20; consultato il 2026-11-19). In base alle informazioni note, glimepiride appartiene alla classe delle sulfonuree: agisce chiudendo i canali del potassio ATP-dipendenti (K-ATP) delle cellule beta pancreatiche, stimolando la secrezione di insulina. Questo meccanismo è ben consolidato nel diabete di tipo 2, ma non ha un legame noto con la neurotrasmissione GABAergica né con la rigidità neuromuscolare di origine autoimmune.

L'unico collegamento ipotizzabile è indiretto: la sindrome della persona rigida è associata agli anticorpi anti-GAD65 e si presenta spesso insieme al diabete di tipo 1. È probabile che il punteggio elevato rifletta questa vicinanza nella rete di conoscenza (associazioni con il diabete) più che un reale razionale terapeutico. Questo legame non può essere verificato con i dati attuali.

Anche la seconda previsione (sindrome dell'arto rigido focale) ha lo stesso identico punteggio e deriva probabilmente dalla vicinanza alla sindrome della persona rigida, non da evidenze indipendenti.

### Altre indicazioni previste (sintesi)

Per tutte le altre previsioni di alto rango non sono disponibili studi clinici e le evidenze sono di livello L5. Il razionale è, nel migliore dei casi, debole:

| Rango | Indicazione prevista | Punteggio | Considerazioni |
|------|------|------|------|
| 2 | Sindrome dell'arto rigido focale | 0,9975 | Vicinanza di rete alla sindrome della persona rigida; nessun razionale farmacologico plausibile |
| 3 | Opsismodisplasia | 0,9974 | Displasia scheletrica legata a INPPL1 (via PI3K/insulina); legame solo ipotetico |
| 4 | Sindrome da disfunzione responsiva alla tiamina | 0,9973 | Il diabete è una caratteristica della malattia; eventuale gestione solo sintomatica della glicemia |
| 5 | Lipodistrofia localizzata indotta da farmaci | 0,9962 | Probabile associazione con il trattamento del diabete; nessun ruolo terapeutico noto |
| 6 | Lipodistrofia centrifuga | 0,9960 | Punteggio del modello TxGNN (deep learning); può riflettere somiglianze apprese tra malattie correlate, non evidenze biologiche; nessun razionale |
| 7 | Lipoatrofia localizzata da pressione | 0,9959 | Atrofia adiposa meccanica; nessuna via plausibile |
| 8 | Lipodistrofia localizzata idiopatica | 0,9956 | Possibile debole legame con gli effetti extrapancreatici di sensibilizzazione all'insulina |
| 9 | Agenesia pancreatica | 0,9955 | In linea di principio inefficace: senza massa beta-cellulare residua la sulfonilurea non agisce; servono insulina |

---

## Evidenze da studi clinici

Attualmente non risulta alcuno studio clinico registrato correlato.

---

## Evidenze dalla letteratura

Per la sindrome della persona rigida classica attualmente non è disponibile alcuna letteratura correlata.

Per completezza, tra le altre previsioni è stata individuata una sola pubblicazione, relativa all'agenesia pancreatica (rango 9) e non pertinente alla terapia:

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [12720536](https://pubmed.ncbi.nlm.nih.gov/12720536/) | 2003 | Revisione / studio di imaging diagnostico | European Journal of Endocrinology | Insidie dell'ecoendoscopia nella diagnosi di sospetti insulinomi (noduli pancreatici di natura incerta); non riguarda il trattamento dell'agenesia pancreatica |

---

## Informazioni sul mercato italiano

Il testo dell'indicazione approvata e la forma farmaceutica non sono riportati nei dati disponibili (le confezioni sono compresse).

<!-- review:begin it-lic-20261106-glimepiride-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Tutte le 16 autorizzazioni risultano cancellate; non esistono autorizzazioni attualmente valide. Il testo dell'indicazione approvata e la forma farmaceutica non sono riportati nei dati disponibili (le confezioni sono compresse).» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-glimepiride-1 -->

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 032845226 | AMARYL\*30 cpr 4 mg | SANOFI Srl | Autorizzata |
| 032117222 | SOLOSA\*30 cpr 4 mg | LABORATORI GUIDOTTI SpA | Autorizzata |
| 032117018 | SOLOSA\*30 cpr 2 mg | LABORATORI GUIDOTTI SpA | Autorizzata |
| 045365020 | GLIMEPIRIDE\*30 cpr 2 mg | AUROBINDO PHARMA ITALIA Srl | Autorizzata |
| 032845164 | AMARYL\*30 cpr 3 mg | SANOFI Srl | Autorizzata |
| 032845012 | AMARYL\*30 cpr 2 mg | SANOFI Srl | Autorizzata |
| 038724249 | GLIMEPIRIDE\*30 cpr 2 mg | SANDOZ GMBH | Autorizzata |
| 039162146 | GLIMEPIRIDE\*30 cpr 4 mg | ACCORD HEALTHCARE SLU | Autorizzata |
| 045365160 | GLIMEPIRIDE\*30 cpr 4 mg | AUROBINDO PHARMA ITALIA Srl | Autorizzata |
| 045365095 | GLIMEPIRIDE\*30 cpr 3 mg | AUROBINDO PHARMA ITALIA Srl | Autorizzata |
| 039162060 | GLIMEPIRIDE\*30 cpr 2 mg | ACCORD HEALTHCARE SLU | Autorizzata |
| 038724581 | GLIMEPIRIDE\*30 cpr 4 mg | SANDOZ GMBH | Autorizzata |
| 038724415 | GLIMEPIRIDE\*30 cpr 3 mg | SANDOZ GMBH | Autorizzata |
| 039162108 | GLIMEPIRIDE\*30 cpr 3 mg | ACCORD HEALTHCARE SLU | Autorizzata |
| 032117160 | SOLOSA\*30 cpr 3 mg | LABORATORI GUIDOTTI SpA | Autorizzata |
| 036962037 | GLIMEPIRIDE\*30 cpr 2 mg | EG SpA | Non più autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.
«Non più autorizzata»: la confezione non figura più nell'elenco AIFA delle confezioni autorizzate.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

- **Controindicazioni suggerite dal grafo di conoscenza** (non derivate dal foglio illustrativo): malattie renali, malattie epatiche, malattie della colecisti, insufficienza cardiaca congestizia, ipopituitarismo e deficit di ormoni ipofisari (inclusi deficit isolato dell'ormone della crescita, sindrome di Sheehan, sindrome di Kallmann, ipogonadismo ipogonadotropo), malattie del timo, osteoporosi (anche postmenopausale) e malattie infettive.
- **Interazioni farmacologiche**: sono state identificate 100 interazioni; tra quelle di livello moderato rientrano fenilefrina, acebutololo, acetazolamide, famotidina, ranitidina, acitretina, formoterolo, pseudoefedrina, ketorolac, adrenalina, ibuprofene, etinilestradiolo, idrocortisone, albiglutide, salbutamolo, etanolo, nitazoxanide e idroclorotiazide. Le interazioni di livello minore includono idrocortisone e alclometasone per uso topico.

Per avvertenze e controindicazioni ufficiali si rimanda al foglio illustrativo, non disponibile nei dati compilati.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per la sindrome della persona rigida classica si basa solo sul punteggio del modello (livello L5), senza studi clinici né letteratura, e non esiste un razionale farmacologico plausibile per una sulfonilurea.

<!-- review:begin it-lic-20261106-glimepiride-2 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione per la sindrome della persona rigida classica si basa solo sul punteggio del modello (livello L5), senza studi clinici né letteratura, e non esiste un razionale farmacologico plausibile per una sulfonilurea. Inoltre, tutte le autorizzazioni italiane del prodotto risultano cancellate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-glimepiride-2 -->

**Per procedere sarebbe necessario:**
- Reperire i dati sul meccanismo d'azione (DrugBank) e verificare un eventuale legame con la fisiopatologia della sindrome (anti-GAD65, neurotrasmissione GABAergica)
- Scaricare e analizzare il foglio illustrativo AIFA per avvertenze e controindicazioni (lacuna bloccante per la valutazione di sicurezza)
- Condurre una revisione sistematica della letteratura e, se giustificato, studi preclinici
- Chiarire la situazione regolatoria e di disponibilità del farmaco in Italia

<!-- review:begin it-lic-20261106-glimepiride-3 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «Chiarire la situazione regolatoria e di disponibilità del farmaco in Italia, dato che non vi sono autorizzazioni valide» Rimosso: il numero o lo stato delle autorizzazioni indicato non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-glimepiride-3 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Tutte le 16 autorizzazioni risultano cancellate; non esistono autorizzazioni attualmente valide» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «Inoltre, tutte le autorizzazioni italiane del prodotto risultano cancellate» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-24 | Rimosso: «dato che non vi sono autorizzazioni valide» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Glimepiride 3 Mg (glimepiride) prescribing information, Lifsa Drugs LLC](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=51157849-7990-4a8b-ae50-eda1baf93cfa) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

