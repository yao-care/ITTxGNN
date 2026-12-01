---
layout: default
title: Norfloxacin
parent: Solo previsione del modello (L5)
nav_order: 322
evidence_level: L5
indication_count: 10
last_modified_at: 2026-11-24
monitor_inn: "Norfloxacin"
predicted_indications: ["polyclonal hyperviscosity syndrome", "hyperamylasemia", "congenital analbuminemia", "blood group incompatibility", "punctate epithelial keratoconjunctivitis", "premalignant hematological system disease", "diffuse scleroderma", "monoclonal gammopathy", "hematological disease associated with an acquired peripheral neuropathy", "septicemic plague"]
description: "Norfloxacin: nuova indicazione prevista, Sindrome da iperviscosità policlonale (polyclonal hyperviscosity syndrome) (livello di evidenza L5). In Italia, confezioni AIFA: 3 (autorizzate: 3)"
---

# Norfloxacin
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

## Norfloxacin: Sindrome da iperviscosità policlonale (polyclonal hyperviscosity syndrome)
{: .text-alpha }

## Sintesi in una frase

La norfloxacina è un fluorochinolone antibatterico, impiegato in origine per infezioni delle vie urinarie, infezioni gastrointestinali (dissenteria, malattie diarroiche, salmonellosi, febbre tifoide) e altre infezioni batteriche.
Il modello TxGNN le attribuisce un punteggio molto alto per la **sindrome da iperviscosità policlonale**, ma questa previsione ha **0 studi clinici** e **0 pubblicazioni** a supporto ed è priva di una base meccanicistica plausibile.

---

## Panoramica rapida

| Voce | Contenuto |
|------|------|
| Indicazione originale | Non riportata nei dati locali |
| Nuova indicazione prevista | Sindrome da iperviscosità policlonale (polyclonal hyperviscosity syndrome) |
| Punteggio di previsione TxGNN | 0.9970 |
| Livello di evidenza | L5 |
| Stato di mercato in Italia | In commercio (autorizzazioni valide: 3 su 3) |
| Numero di autorizzazioni | 3 (valide: 3) |
| Decisione raccomandata | Hold |

---

## Perché questa previsione è ragionevole?

Secondo ChEMBL (EMBL-EBI), il meccanismo d'azione registrato per Norfloxacin è (traduzione non ufficiale): «Inibitore della topoisomerasi IV; inibitore della DNA girasi batterica». Testo originale in inglese: "Topoisomerase IV inhibitor; Bacterial DNA gyrase inhibitor" ([ChEMBL CHEMBL9 (norfloxacin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL9), CC BY-SA 3.0; consultato il 2026-11-19). Per conoscenza generale, la norfloxacina inibisce la DNA girasi e la topoisomerasi IV batteriche, e la sua efficacia nelle infezioni batteriche (soprattutto urinarie e intestinali) è consolidata.

**Non esiste un legame meccanicistico plausibile** con la sindrome da iperviscosità policlonale: il farmaco non ha alcun effetto noto sui livelli di immunoglobuline sieriche né sulla viscosità del sangue.

Anche le altre previsioni con punteggio elevato risultano deboli o prive di fondamento:

| Rango | Malattia prevista | Punteggio | Livello | Valutazione |
|---|---|---|---|---|
| 2 | Iperamilasemia | 0,9970 | L5 | Nessun meccanismo terapeutico; i fluorochinoloni sono rari cause di pancreatite, quindi il segnale è più di sicurezza che di beneficio |
| 3 | Analbuminemia congenita | 0,9967 | L5 | Nessun legame con la sintesi dell'albumina |
| 4 | Incompatibilità di gruppo sanguigno | 0,9955 | L5 | Nessuna azione immunomodulante rilevante |
| 5 | Cheratocongiuntivite epiteliale puntata | 0,9954 | L4 | Evidenza indiretta (2 serie di casi su cheratocongiuntivite microsporidica); il beneficio sembra derivare dal debridement meccanico, non dalla norfloxacina |
| 6 | Malattia ematologica premaligna | 0,9948 | L5 | Nessun legame identificato |
| 7 | Sclerodermia diffusa | 0,9944 | L5 | Nessun meccanismo; gli effetti avversi su tendini e tessuto connettivo suggeriscono cautela |
| 8 | Gammopatia monoclonale | 0,9942 | L4 | Un solo studio, su resistenza e profilassi antibatterica, non sul trattamento della gammopatia |
| 9 | Malattia ematologica con neuropatia periferica acquisita | 0,9938 | L5 | La neuropatia periferica è un effetto avverso dei fluorochinoloni: possibile problema di sicurezza |
| 10 | Peste setticemica | 0,9937 | L4 | Plausibile a livello di classe (fluorochinoloni attivi su *Yersinia pestis*), ma dati solo preclinici e non specifici per la norfloxacina; scarso assorbimento sistemico, inadatta alla setticemia |

---

## Evidenza clinica (studi clinici)

Attualmente non risultano studi clinici correlati registrati per la sindrome da iperviscosità policlonale.

---

## Evidenza dalla letteratura

Attualmente non è disponibile letteratura correlata per la sindrome da iperviscosità policlonale.

Per le previsioni di rango inferiore sono state individuate alcune pubblicazioni, tutte indirette o precliniche:

| PMID | Anno | Tipo | Rivista | Risultati principali |
|------|-----|------|------|---------|
| [12867402](https://pubmed.ncbi.nlm.nih.gov/12867402/) | 2003 | Serie di casi | Ophthalmology | 6 casi di cheratocongiuntivite microsporidica in individui sani (previsione: cheratocongiuntivite epiteliale puntata) |
| [22959880](https://pubmed.ncbi.nlm.nih.gov/22959880/) | 2012 | Serie di casi | American Journal of Ophthalmology | Effetto dello scraping corneale ripetuto nella cheratocongiuntivite microsporidica |
| [8834911](https://pubmed.ncbi.nlm.nih.gov/8834911/) | 1996 | Coorte/osservazionale | Antimicrobial Agents and Chemotherapy | Comparsa di *E. coli* resistente ai fluorochinoloni nella flora fecale di pazienti oncologici in profilassi con norfloxacina (122 campioni, 25 pazienti; resistenza nel 40%) |
| [10987101](https://pubmed.ncbi.nlm.nih.gov/10987101/) | 2000 | Preclinico (animale) | Antibiotiki i Khimioterapiya | Profilassi d'emergenza della peste con fluorochinoloni combinata a vaccino nel topo; effetto della norfloxacina inferiore a quello di altri fluorochinoloni |
| [11057367](https://pubmed.ncbi.nlm.nih.gov/11057367/) | 2000 | Preclinico/in vitro | Antibiotiki i Khimioterapiya | Resistenza sperimentale di *Vibrio cholerae* El Tor ad acido nalidixico e fluorochinoloni (fuori tema) |

---

## Informazioni sul mercato italiano

<!-- licenses:begin -->

| Numero di autorizzazione | Nome del prodotto | Titolare | Stato |
|------|------|------|------|
| 034401024 | NORFLOXACINA\*14 cpr rivestite 400 mg | EG SpA | Autorizzata |
| 034941043 | NORFLOXACINA\*14 cpr rivestite 400 mg | SANDOZ SpA | Autorizzata |
| 025000023 | NORFLOXACINA\*14 cps 400 mg | ABC FARMACEUTICI SpA | Autorizzata |

Fonte: AIFA, elenco delle confezioni autorizzate (open data), stato amministrativo; confezioni autorizzate per prime.

<!-- licenses:end -->

---

## Citotossicità

Non applicabile: la norfloxacina è un antibatterico e non un farmaco antineoplastico.

---

## Considerazioni sulla sicurezza

I dati di sicurezza provengono dal grafo della conoscenza e non dal testo del foglio illustrativo.

- **Interazioni farmacologiche**: sono state rilevate 100 interazioni; tra le principali di gravità **maggiore** figurano corticosteroidi (idrocortisone, triamcinolone, desametasone, betametasone), bupropione e clorpropamide. Tra quelle di gravità moderata: antidiabetici (acarbosio, metformina, pioglitazone, alogliptin, albiglutide, canagliflozin), famotidina, loperamide, acido acetilsalicilico, balsalazide, bisacodile e sali di calcio o potassio.

Per le avvertenze complete fare riferimento al foglio illustrativo.

---

## Conclusione e prossimi passi

**Decisione: Hold**

**Motivazione:**
La previsione per la sindrome da iperviscosità policlonale si basa solo sul modello (L5), senza studi clinici né letteratura e senza un meccanismo plausibile.

<!-- review:begin it-lic-20261106-norfloxacin-1 -->

> **Correzione di verifica (2026-11-24)**: Testo originale: «La previsione per la sindrome da iperviscosità policlonale si basa solo sul modello (L5), senza studi clinici né letteratura e senza un meccanismo plausibile. Le autorizzazioni italiane sono tutte revocate e il profilo di sicurezza (QT, tendini, neuropatia) rende sfavorevole la ricerca di nuove indicazioni non infettive.» Rimosso: l'affermazione che le autorizzazioni fossero revocate, annullate o non valide non corrispondeva ai dati delle autorizzazioni (AIFA, elenco delle confezioni autorizzate, al 2026-11-06). I numeri aggiornati delle autorizzazioni sono nella panoramica rapida e nella tabella delle informazioni sul mercato. Fonte: [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv).

<!-- review:end it-lic-20261106-norfloxacin-1 -->

**Per procedere sarebbe necessario:**
- Dati sul meccanismo d'azione e una giustificazione biologica per l'indicazione prevista
- Il foglio illustrativo AIFA (avvertenze e controindicazioni), oggi mancante e bloccante per lo screening di sicurezza
- Se si vuole esplorare un'ipotesi, valutare le previsioni di tipo infettivo (es. peste) con fluorochinoloni meglio caratterizzati, dato che la norfloxacina è poco adatta alle infezioni sistemiche
- Verificare nei testi completi il ruolo eventuale della norfloxacina nella cheratocongiuntivite epiteliale puntata

<!-- review:begin log -->

## Registro delle verifiche

Di seguito il registro delle verifiche di questa pagina: affermazioni controllate sui dati ufficiali delle autorizzazioni (AIFA, elenco delle confezioni autorizzate). Le correzioni riguardano solo dati di base; le previsioni del modello, i livelli di evidenza e le conclusioni non sono stati riscritti. La frase secondo cui non erano disponibili dati sul meccanismo d'azione è stata sostituita da un estratto delle informazioni di prescrizione ufficiali o della banca dati citate (con traduzione non ufficiale).

| Data di verifica | Voce | Intervento | Fonte |
|------|------|------|------|
| 2026-11-24 | Rimosso: «Le autorizzazioni italiane sono tutte revocate e il profilo di sicurezza (QT, tendini, neuropatia) rende sfavorevole la ricerca di nuove ind» | Corretto (rivisto il 2026-11-24; versione precedente conservata nel registro) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-12 | Tabella: le confezioni 034401024, 034941043, 025000023 sono autorizzate, non revocate | Sostituito dalla tabella delle autorizzazioni generata dal programma (prima: Corretto) | [AIFA – Elenco confezioni (open data)](https://drive.aifa.gov.it/farmaci/confezioni.csv) |
| 2026-11-19 | Frase «dati sul meccanismo d'azione non disponibili» sostituita da un estratto della banca dati ChEMBL | Frase sull'assenza di dati sul meccanismo d'azione sostituita da un estratto con fonte (rivisto il 2026-11-20; versione precedente conservata nel registro) | [ChEMBL CHEMBL9 (norfloxacin): drug mechanism](https://www.ebi.ac.uk/chembl/explore/compound/CHEMBL9) |

<!-- review:end log -->

## Avvertenza

Questo contenuto è solo a scopo di ricerca e non costituisce un parere medico.
È necessaria una validazione clinica prima di qualsiasi applicazione clinica.

---

