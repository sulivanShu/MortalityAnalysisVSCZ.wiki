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

Pour identifier tous les individus de la cohorte, et non des infections qui peuvent se répéter, il ne faut retenir que les personnes jamais infectées et les infections dont l'ordinal est 1. 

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

# Biais
## Biais de la première semaine
Pour décéder vacciné il faut être vacciné. Or les personnes vaccinées ne se vaccinent pas toutes ensemble le première jour de la semaine. Il ont donc en réalité 3 à 4 jours, en moyenne, pour décéder la première semaine, alors que les personnes non-vaccinées ont la semaine entière. Il faut donc retrancher 3 à 4 jours d'observation chez les non-vaccinés la première semaine, et rajouter ces jours chez les vaccinés et les non-vaccinés en fin d'année, sur le début de l'année suivante, pour avoir une année complète.

Ce biais est d'autant plus important qu'il y a un excédant de mortalité apparent en début de semaine, dû au retard de déclaration des décès du weekend de la semaine précédente; ce qui ne pourrait jamais arriver dans le groupe des personnes vaccinées, dont le décès ne peut arriver qu'après la vaccination de la première semaine.

Ce biais n'existe que pour la toute première semaine de vaccination (ou de non-vaccination) de chaque sous-groupe.

## Biais d'immortalité
Si le groupe des vaccinés et celui des non-vaccinés se recoupent partiellement, par exemple en faisant passer un individu du groupe des non-vaccinés au groupe des vaccinés parce qu'il se vaccine, cela introduit un biais d'immortalité, parce que pour se vacciner, il faut être vivant, ce qui signifie que les individus transféré dans le groupe des vaccinés ont nécessairement survécu dans celui des non-vaccinés, ce qui est un biais en faveur des non-vaccinés.

De même, le retirage de personnes vaccinées dans un groupe vacciné ultérieur favorise les vaccinés.

Par conséquent, les groupes des vaccinés et ceux des non-vaccinés doivent être strictement disjoints.
