---
layout: default
title: Notizie sulla salute
nav_order: 30
permalink: /news/
has_children: true
description: "Notizie sulla salute raccolte automaticamente sui farmaci e sulle indicazioni previste di ITTxGNN"
---

# Notizie sulla salute

<div class="key-takeaway">
Notizie sulla salute raccolte automaticamente sui farmaci e sulle indicazioni previste di ITTxGNN. Ogni pagina rimanda al rapporto del farmaco e indica perché la notizia è stata collegata.
</div>

---

## Tutte le notizie

{% assign items = site.news | where_exp: "n", "n.layout != 'id_redirect'" | sort: 'title' %}
{% if items.size == 0 %}
Ancora nessuna notizia correlata.
{% else %}
{% for item in items %}- [{{ item.title }}]({{ item.url | relative_url }})
{% endfor %}
{% endif %}

---

<div class="disclaimer">
<strong>Avvertenza</strong><br>
Le notizie di questa pagina sono raccolte automaticamente e hanno solo valore di riferimento per la ricerca; non costituiscono un parere medico.
</div>
