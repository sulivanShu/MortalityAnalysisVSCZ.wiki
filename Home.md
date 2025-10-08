# Esquisse du protocole
## Introduction
Diviser la population totale en deux groupes disjoints:

- ceux qui se sont faits vacciner au moins une fois à la fin de la période d'observation,
- ceux qui ne se sont pas faits vacciner à la fin de la période d'observation.

Diviser chacun de ces groupes en autant de sous-groupes homogènes par catégories de date de naissance et de sexe.

## Dans le groupe des vaccinés
Diviser chacun des sous-groupes en autant de semaine-groupes, réunissant tous les individus ayant été premièrement vaccinés une semaine et pouvant être suivis pendant un an à partir du milieu de cette semaine (ou du dimanche 27 décembre pour la toute première semaine, [puisque c'est le début de la campagne de vaccination en République Tchèque](https://www.reuters.com/business/healthcare-pharmaceuticals/czech-republic-starts-rollout-coronavirus-vaccine-2020-12-27/)).

Calculer la mortalité pour chacun de ces semaine-groupes.

Calculer la mortalité moyenne pour l'ensemble de ces semaine-groupes, pondérée par la population moyenne de chacun des semaine-groupes.

## Dans le groupe des non-vaccinés
Construire des semaine-groupes de première non-vaccination dans les sous-groupes de non-vaccinés, dont les populations sont proportionnelles à celles des semaines-groupes de première vaccination des sous-groupes de vaccinés correspondants.

Calculer la mortalité pour chacun de ces semaine-groupes.

Calculer la mortalité moyenne pour l'ensemble de ces semaine-groupes, pondérée par la population moyenne de chacun des semaine-groupes *des vaccinés* (car étant plus nombreux, ils servent de référence pour les vaccinés et les non-vaccinés).

## Comparaison
La mortalité moyenne de chaque sous-groupe vacciné peut être comparée à celle de son sous-groupe correspondant non-vacciné.

Une mortalité standardisée moyenne peut être calculée pour les groupes vaccinés vs non-vaccinés, sur la base de la structure de population des vaccinés.

## Biais de la première semaine
Un vacciné ne peut mourir qu'après sa première vaccination, et s'il est vacciné un dimanche, il a alors beaucoup moins de chance de mourir dans la semaine qu'un non-vacciné, dont la mort est comptée même le lundi (et il peut même être mort avant à cause du retard de déclaration).

En moyenne, approximativement, les vaccinés se vaccinent jeudi à 00h00, et ne peuvent mourir qu'après ce moment (en moyenne).

Donc il faut faire commencer la semaine à ce moment-là pour les non-vaccinés, et donc retrancher 3/7e de décès à leur semaine de "première non-vaccination".

On récupère ensuite les 3 jours manquant sur la semaine suivante en fin d'année.

Ce biais n'existe que pour la toute première semaine de vaccination (ou de non-vaccination) de chaque sous-groupe.

La toute première semaine de la campagne de vaccination nécessite un traitement particulier, puisqu'elle a commencé le dimanche 27 décembre 2020 en République Tchèque.

```mermaid
gantt
    title Groupes disjoints et homogènes des vaccinés (par catégorie de date de naissance & sexe)
    dateFormat  YYYY-MM-DD

    section vaccinés
    Population moyenne et décès de la semaine de vaccination 2020-52 :2020-12-21, 1y
    Population moyenne et décès de la semaine de vaccination 2020-53 :2020-12-28, 1y
    Population moyenne et décès de la semaine de vaccination 2021-01 :2021-01-04, 1y
    Etc. :2021-01-11, 1y

    section vaccinés (moyenne pondérée)
    Taux de mortalité moyen pondéré par la population moyenne vaccinée des semaines :2020-12-21, 1y
```
```mermaid
gantt
    title Groupes disjoints et homogènes des non-vaccinés (par catégorie de date de naissance & sexe)
    dateFormat  YYYY-MM-DD

    section non-vaccinés
    Population moyenne et décès de la semaine de non-vaccination 2020-52 :2020-12-21, 1y
    Population moyenne et décès de la semaine de non-vaccination 2020-53 :2020-12-28, 1y
    Population moyenne et décès de la semaine de non-vaccination 2021-01 :2021-01-04, 1y
    Etc. :2021-01-11, 1y

    section non-vaccinés (moyenne pondérée)
    Taux de mortalité moyen pondéré par la population moyenne vaccinée des semaines :2020-12-21, 1y
```

Pseudo-code:
```R
vac_mortalities = c(a_1, a_2, a_3...)
vac_weighted_average = (A_1*a_1 + A_2*a_2 + A_3*a_3...)/(A_1 + A_2 + A_3...)
novac_mortalities = (b_1, b_2, b_3...)
novac_weighted_average = (A_1*b_1 + A_2*b_2 + A_3*b_3...)/(A_1 + A_2 + A_3...)
```

# Examen de la documentation
## Colonnes pertinentes et non-pertinentes pour l'examen de la mortalité TTC en fonction du statut vaccinal
### Pertinentes
- Infekce (ordre d'infection du patient)

en effet, selon la documentation:

> Jeden záznam (řádek) hodnotí jednu infekci pacienta. [...] Osoba má v datové sadě tolik záznamů, kolikrát prodělala infekci COVID-19. Pakliže infekci neprodělala ani jednou, je uveden, a právě na jednom řádku. ([Source](https://www.nzip.cz/data/2135-covid-19-prehled-populace))

(Un enregistrement (ligne) évalue une infection à un patient. [...] La personne a autant d'enregistrements dans l'ensemble de données qu'elle a connu une infection par le COVID-19. Si elle n'a pas eu l'infection une fois, elle est inscrite sur la liste, et juste sur une ligne.)

en outre:

> Pokud osoba neprodělala COVID-19 a ani nebyla očkována její řádek obsahuje pouze základní informace jako je pohlaví, kategorie let narození, případné úmrtí a DCCI. ([Source](https://www.nzip.cz/data/2135-covid-19-prehled-populace))

(Si une personne n'a pas connu la COVID-19 et n'a pas été vaccinée, sa ligne ne contient que des informations de base telles que le sexe, la catégorie des années de naissance, le décès éventuel et l'DCCI.)

Pour identifier tous les individus de la cohorte, et non des infections qui peuvent se répéter, il ne faut donc ne retenir que les personnes jamais infectées et les infections dont l'ordinal est 1.

- Pohlavi (sexe)
- RokNarozeni (catégorie de l'année de naissance)

pour la standardisation.

- Datum_Prvni_davka (année et semaine de la première vaccination)
- DatumUmrtiLPZ (année et semaine de décès inscrite sur le certificat de décès)

### Non-pertinentes
- Umrti (année et semaine de décès)

Il s'agit vraisemblablement des décès covid, et non des décès TCC, car les non-infectés n'ont jamais de valeur renseignée dans cette colonne, et le nombre de décès dans cette catégorie est anormalement faible.

- DCCI (Deyo-Charlson Comorbidity Index)

Il s'agit de la modification du DCCI en cas de positivité: cela ne concerne donc que les personnes infectées, et même seulement une partie d'entre eux, et non toutes la population.

## Format de données


# Examen des données
## Exclusion des données invalides
- Exclusion des individus nés avant 1920 (est-ce nécessaire? Problème d'erreur de saisie?)
- exclusion des individus dont le sexe est inconnu

## Exclusion des données non-pertinentes
- exclusion des individus qui sont décédés avant la semaine du début de la campagne de vaccination.

# Biais à contrôler
## Biais d'immortalité
Si le groupe des vaccinés et celui des non-vaccinés se recoupent partiellement, par exemple en faisant passer un individu du groupe des non-vaccinés à celui des vaccinés, cela introduit un biais d'immortalité, parce que pour se faire vacciner, il faut être vivant, ce qui signifie que les individus transférés dans le groupe des vaccinés ont nécessairement survécu dans celui des non-vaccinés, ce qui est un biais en faveur des non-vaccinés.

De même, le retirage de personnes vaccinées dans un groupe vacciné ultérieur favorise les vaccinés.

Par conséquent, les groupes des vaccinés et ceux des non-vaccinés doivent être strictement disjoints.
