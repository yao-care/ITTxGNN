---
layout: default
title: Ibuprofen
parent: Solo previsione del modello (L5)
nav_order: 230
evidence_level: L5
indication_count: 7
last_modified_at: 2026-12-08
monitor_inn: "ibuprofen"
predicted_indications: ["acromesomelic dysplasia, Hunter-Thompson type", "brachyolmia-amelogenesis imperfecta syndrome", "myosclerosis", "brachyolmia", "brachydactyly-syndactyly syndrome", "pseudoachondroplasia", "colobomatous microphthalmia-rhizomelic dysplasia syndrome"]
description: "Ibuprofen: nuova indicazione prevista, Displasia acromesomelica, tipo Hunter-Thompson (acromesomelic dysplasia, Hunter-Thompson type) (livello di evidenza L5). Indicazione originale: Non riportata ne…"
---

# Ibuprofen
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

## Ibuprofen: Displasia acromesomelica, tipo Hunter-Thompson (acromesomelic dysplasia, Hunter-Thompson type)
{: .text-alpha }

## Riepilogo in una frase

L'ibuprofene è un farmaco antinfiammatorio non steroideo (FANS), utilizzato originariamente per artrite reumatoide, artrosi, cefalea, artrite idiopatica giovanile e, in ambito neonatale, per la chiusura del dotto arterioso pervio.
Il modello TxGNN prevede che possa essere efficace per la **displasia acromesomelica di tipo Hunter-Thompson**, ma al momento **non risulta alcuno studio clinico né alcuna pubblicazione** a sostegno di questa ipotesi: la previsione si basa solo sul modello computazionale.

---

## Quadro di sintesi

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Displasia acromesomelica, tipo Hunter-Thompson (acromesomelic dysplasia, Hunter-Thompson type) |
| Punteggio di predizione TxGNN | 0.9974 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: almeno 18) |
| Numero di autorizzazioni | almeno 20 |
| Decisione raccomandata | Hold |

---

## Perché questa previsione può essere ragionevole (o no)?

Secondo la sezione «Mechanism of Action» delle informazioni di prescrizione approvate dalla FDA statunitense (Prescribing Information) per Ibuprofen (traduzione non ufficiale): «Ibuprofene possiede proprietà analgesiche, antinfiammatorie e antipiretiche. Il meccanismo d'azione di CALDOLOR, come quello degli altri FANS, non è completamente compreso, ma comporta l'inibizione della cicloossigenasi (COX-1 e COX-2).» Testo originale in inglese: "Ibuprofen has analgesic, anti-inflammatory, and antipyretic properties. The mechanism of action of CALDOLOR, like that of other NSAIDs, is not completely understood but involves inhibition of cyclooxygenase (COX-1 and COX-2)." ([DailyMed: Caldolor (ibuprofen) prescribing information, Cumberland Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1eaa7790-f1a1-4f51-b10a-cbbaf033f684), versione del 2026-01-29; consultato il 2026-11-19). In base alle conoscenze generali, l'ibuprofene è un inibitore delle ciclossigenasi COX-1 e COX-2, con effetto antinfiammatorio e analgesico, la cui efficacia nelle patologie articolari infiammatorie e degenerative è nota.

La displasia acromesomelica di tipo Hunter-Thompson è una rara displasia scheletrica causata da varianti con perdita di funzione del gene CDMP1/GDF5, che alterano lo sviluppo della cartilagine (condrogenesi). Si tratta di un difetto strutturale dello sviluppo, che l'inibizione delle COX non può plausibilmente correggere. Nel migliore dei casi, l'ibuprofene potrebbe offrire un sollievo sintomatico dal dolore, che non equivale a una modifica della malattia.

È probabile che l'alta posizione del punteggio, calcolato dal modello TxGNN (deep learning), rifletta somiglianze apprese dal modello tra malattie correlate (termini muscoloscheletrici e artropatici tra le indicazioni originali), più che un reale legame biologico.

**Altre previsioni nella lista (tutte senza studi o pubblicazioni, livello L5, decisione Hold):**

| Rango | Malattia prevista | Punteggio TxGNN | Considerazione |
|---|---|---|---|
| 2 | Sindrome brachiolmia-amelogenesi imperfetta | 0,9971 | Nessun legame meccanicistico; al massimo analgesia sintomatica |
| 3 | Miosclerosi | 0,9968 | Legame debole e speculativo (componente infiammatoria/dolore); la più plausibile biologicamente tra le candidate |
| 4 | Brachiolmia | 0,9967 | Nessun legame meccanicistico |
| 5 | Sindrome brachidattilia-sindattilia | 0,9966 | Malformazione congenita; il punteggio del modello TxGNN (deep learning) può riflettere somiglianze apprese tra malattie correlate, non evidenza biologica |
| 6 | Pseudoacondroplasia | 0,9966 | Legame indiretto: possibile sollievo sintomatico del dolore articolare secondario |
| 7 | Sindrome microftalmia colobomatosa-displasia rizomelica | 0,9960 | Nessun legame meccanicistico |

---

## Evidenza dagli studi clinici

Al momento non risultano studi clinici correlati registrati.

---

## Evidenza dalla letteratura

Al momento non risulta alcuna letteratura correlata.

---

## Informazioni sul mercato italiano

Il testo delle indicazioni approvate e la forma farmaceutica non sono disponibili nei dati compilati.

<!-- review:begin it-lic-20261106-ibuprofen-1 -->

> **Correzione di verifica (2026-11-06)**: Testo originale: «Tutte le 20 autorizzazioni risultano cancellate; non vi sono autorizzazioni valide. Il testo delle indicazioni approvate e la forma farmaceutica non sono disponibili nei dati compilati.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-ibuprofen-1 -->

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 022593103 | BRUFEN\*orale grat 30 bust 600 mg | VIATRIS ITALIA Srl | Autorizzata |
| 043890045 | BRUFEN\*30 cpr rivestite 600 mg | NEW PHARMASHOP Srl | Autorizzata |
| 042859064 | BRUFEN\*30 cpr rivestite 600 mg | GMM FARMA Srl | Autorizzata |
| 043890021 | BRUFEN\*30 cpr rivestite 600 mg | NEW PHARMASHOP Srl | Autorizzata |
| 050198023 | BRUFEN\*30 cpr rivestite 600 mg | SM PHARMA Srl | Autorizzata |
| 043521018 | ALGOPIRINDOL\*30 cpr rivestite 600 mg | SO.SE.PHARM Srl | Autorizzata |
| 041312036 | IBUPROFENE\*30 bust grat eff 600 mg | DOC GENERICI Srl | Autorizzata |
| 043890033 | BRUFEN\*30 cpr rivestite 400 mg | NEW PHARMASHOP Srl | Autorizzata |
| 026916142 | SPIDIFEN\*orale grat 30 bust 600 mg aroma cola limone | ZAMBON ITALIA Srl | Autorizzata |
| 022593216 | BRUFEN\*30 cpr rivestite 600 mg | VIATRIS ITALIA Srl | Autorizzata |
| 039693039 | BRUFEN\*30 cpr rivestite 400 mg | PROGRAMMI SANIT.INTEGRATI Srl | Autorizzata |
| 043525017 | IBUMAL\*30 cpr rivestite 600 mg | EPIFARMA Srl | Autorizzata |
| 042859013 | BRUFEN\*30 cpr rivestite 600 mg | GMM FARMA Srl | Autorizzata |
| 040576011 | IBUPROFENE\*orale grat 30 bust 600 mg | ANGELINI SpA | Autorizzata |
| 041238039 | BRUFEN\*30 cpr rivestite 600 mg | BB FARMA Srl | Autorizzata |
| 043526019 | IBUPROFENE\*30 cpr rivestite 600 mg | FG Srl | Autorizzata |
| 049980028 | IBUPROFENE\*30 cpr rivestite 600 mg | TOWA PHARMACEUTICAL SpA | Autorizzata |
| 022593115 | BRUFEN\*20 cpr rivestite 800 mg rilascio prolungato | VIATRIS ITALIA Srl | Autorizzata |
| 039693066 | BRUFEN\*30 cpr rivestite 600 mg | PROGRAMMI SANIT.INTEGRATI Srl | Non più autorizzata |
| 039693041 | BRUFEN\*30 cpr rivestite 600 mg | PROGRAMMI SANIT.INTEGRATI Srl | Non più autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.
«Non più autorizzata»: la confezione non figura più nell'elenco AIFA delle confezioni autorizzate.
I dati contengono solo una parte delle autorizzazioni; l'elenco può essere incompleto.

<!-- licenses:end -->

---

## Considerazioni sulla sicurezza

Le informazioni del foglio illustrativo AIFA (avvertenze e controindicazioni) non sono disponibili; si rimanda al foglio illustrativo.

- **Controindicazioni/condizioni a rischio dal grafo di conoscenza** (non provengono dal testo dell'etichetta): ipertensione, insufficienza epatica e malattie epatiche, malattia renale, ulcera peptica, malattie infiammatorie intestinali, BPCO, epilessia, trombocitopenia, disturbi della coagulazione, ictus e disturbi cerebrovascolari, infarto miocardico, diabete mellito e chetoacidosi diabetica, lupus eritematoso sistemico, ipotiroidismo, ipertrofia prostatica benigna, ipotensione, deficit di potassio, malattie della colecisti, abuso/dipendenza da sostanze.
- **Interazioni farmacologiche**: sono state rilevate 687 interazioni complessive. Tra quelle visibili:
  - **Maggiore**: acido acetilsalicilico.
  - **Moderate**: corticosteroidi (betametasone, budesonide, desametasone, idrocortisone), sulfoniluree e antidiabetici (acetoesamide, clorpropamide, glimepiride, glipizide, gliburide, exenatide), balsalazide, aprepitant, fenfluramina e dexfenfluramina, kanamicina, levofloxacina.
  - **Minori**: famotidina, ranitidina, cimetidina.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione si basa solo sul punteggio del modello (livello L5), senza studi clinici né pubblicazioni, e non c'è un meccanismo plausibile per cui un inibitore delle COX possa modificare una displasia scheletrica genetica.

<!-- review:begin it-lic-20261106-ibuprofen-2 -->

> **Correzione di verifica (2026-11-06)**: Testo originale: «La previsione si basa solo sul punteggio del modello (livello L5), senza studi clinici né pubblicazioni, e non c'è un meccanismo plausibile per cui un inibitore delle COX possa modificare una displasia scheletrica genetica. In Italia, inoltre, tutte le autorizzazioni sono cancellate.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-ibuprofen-2 -->

**Per procedere sono necessari:**
- Dati sul meccanismo d'azione (ad esempio da DrugBank) e un'analisi dei legami meccanicistici.
- Testo delle avvertenze e delle controindicazioni dal foglio illustrativo AIFA, indispensabile per lo screening di sicurezza.
- Studi preclinici o case report che valutino un beneficio sintomatico (dolore articolare) nelle displasie scheletriche.
- Chiarimento dello stato regolatorio attuale in Italia.
- Se si intende proseguire, valutare in via prioritaria candidate biologicamente più plausibili, come la miosclerosi o la pseudoacondroplasia, limitatamente alla gestione sintomatica.

<!-- review:begin it-lic-20261106-ibuprofen-3 -->

> **Correzione di verifica (2026-11-06)**: Testo originale: «Chiarimento dello stato regolatorio attuale in Italia, dato che non vi sono autorizzazioni valide.» Rimosso: il numero o lo stato delle autorizzazioni indicato non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-ibuprofen-3 -->

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-06 | Rimosso: «Tutte le 20 autorizzazioni risultano cancellate; non vi sono autorizzazioni valide» | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-06 | Rimosso: «In Italia, inoltre, tutte le autorizzazioni sono cancellate» | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-06 | Rimosso: «dato che non vi sono autorizzazioni valide» | Corretto | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto del foglietto statunitense | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte | [DailyMed: Caldolor (ibuprofen) prescribing information, Cumberland Pharmaceuticals Inc.](https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=1eaa7790-f1a1-4f51-b10a-cbbaf033f684) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

