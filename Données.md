# Les données

## Données au formats officiels (MINEF)

[Sur data.gouv.fr](https://www.data.gouv.fr/datasets/donnees-essentielles-de-la-commande-publique-fichiers-consolides)

Ces fichiers se basent sur le format officiel défini dans 
la [réglementation](https://github.com/ColinMaudry/decp-processing/wiki/Règlementation) et 
les [schémas de données associés](https://github.com/139bercy/format-commande-publique). Le code source qui procède à la consolidation est maintenu par la Direction des Affaires Juridiques et se trouve [ici](https://github.com/139bercy/decp-arr2022).

Ces données ont malheureusement historiquement une qualité technique très variable, ce projet ne s'appuie donc pas dessus et récupère les données à la source directement via l'Open Data des producteurs ou via un scraping. La liste des sources utilisées est [ici](https://decp.info/a-propos#sources).


Ces données devraient réglementairement rassembler l'ensemble des marchés publics passés en France depuis 2018, et dont le montant est inférieur à 25 000 euros puis 40 000 euros.

Mais ce n'est pas le cas, car :

- le MINEF ne rassemble pas les données de toutes les plateformes de marchés ("profils d'acheteurs") 
([détails](https://github.com/ColinMaudry/decp-processing/wiki/Profils-dacheteurs)), quand bien même elles publieraient des données
- au début, toutes les plateformes n'ont pas joué le jeu, certaines ont pas ou mal publié (Atexo en tête)
- la réglementation autorise la non-publication des 
marchés "dont la divulgation violerait un secret protégé par la loi ou porterait 
atteinte à la sureté de l'Etat ou à la sécurité publique"

Ces données sont publiées dans deux formats différents appelés 2019 et 2022, en rapport avec l'année de publication de 
l'arrêté qui définit leur format (liste des arrêtés).

- le fichier `decp-2019.json`, au format 2019, rassemble toutes les données publiées depuis le début des DECP (~ 2018)
- les fichiers `decp-2024*.json` et postérieurs sont au format 2022, et leur nom indique la date de notification des marchés

Au sein de ces fichiers, la présence et le format des champs fluctuent, d'où l'important de retraiter et redresser les 
données avant de les exploiter.

Enfin, ici on parle quasiment que de marchés publics, mais les DECP c'est aussi les données 
des [contrats de concession](https://fr.wikipedia.org/wiki/Concession_de_service_public_en_France). 
Un jour il faudra s'y atteler aussi !


➡️ [Données essentielles de la commande publique - fichiers consolidés](https://www.data.gouv.fr/fr/datasets/donnees-essentielles-de-la-commande-publique-fichiers-consolides/)

Le schéma souffre de plusieurs petites et grosses anomalies listées [ici](https://github.com/ColinMaudry/decp-processing/issues/4).

## Données retraitées et publiées sur data.economie.gouv.fr (MINEF)

Le Ministères des Finances (MINEF) retraite les données officielles et les publient sur son 
portail Open Data [data.economie.gouv.fr](https://data.economie.gouv.fr).

- ➡️ [Marchés publics version arrêté 2019](https://data.economie.gouv.fr/explore/dataset/decp-v3-marches-valides/table/?sort=datenotification)
- ➡️ [Marchés publics version arrêté 2022](https://data.economie.gouv.fr/explore/dataset/decp-2022-marches-valides/table/)

### Traitements appliqués aux données officielles

Ces données sont publiées suite à un traitement par le MINEF. Le code source de ce traitement pour 
les données au format 2022 est fermé, mais pour les données au format 2019 [il est ouvert](https://github.com/139bercy/decp-augmente). En voici quelques caractéristiques :

Les [parties encadrées] sont les morceaux avec lesquels je (Colin) ne suis pas d'accord, et qui
justifient l'utilisation des données aux formats officiels et non de ces données pour decp-processing.

Dédoublonnage des marchés publics par un combinaison de ces champs :
	- id
	- date notification
	- montant
	- id acheteur
	- id titulaire

Un marché est considéré comme invalide si un de ces champs est vide :
	- id
	- acheteur id
	- titulaire id
	- montant
	- [durée mois]
- [seuls les trois premiers titulaires sont conservés, les autres sont supprimés]
- séparation des marchés invalides des marchés valides
- redressement des codes CPV à partir de [la nomenclature européenne](https://ted.europa.eu/fr/simap/cpv)
- redressement de la date de notification (format puis [copie de la date de publication] si la date de notification est irrécupérable)
- le montant est considéré comme invalide si
	- supérieur à 3 milliards d'euros ou inférieur à un euro
	- [s'il est supérieur à 100 millions et qu'il est constitué d'une suite de même chiffres autres que 0 (ex : 8 888 888)]
	- s'il commence par "123456789"
- l'identifiant du marché est invalide si le format réglementaire n'est pas respecté
	- 4 caractères pour l'année de notification
	- 1 à 10 caractères pour le numéro interne
	- 2 caractères pour le numéro d'ordre de la modification
	- regex de validation `^\d{4}[A-Z0-9]{1,10}\d{2}$`
- le siret de l'acheteur et du premier titulaire ([pas les autres]) est invalide si le format officiel n'est pas respecté: 14 [chiffres] (il y a quelques SIRET avec des lettres, pour les bureaux de poste par exemple)
- la durée du marché, en mois, est invalide si elle est supérieure à [180 mois] (15 ans) ou égale à 0
- **les marchés comportant au moins un champ invalide sont ajoutés aux marchés invalides et retirés des données valides**

## Données publiées par moi via decp-processing

➡️ [Données essentielles de la commande publique consolidées (format tabulaire)](https://www.data.gouv.fr/fr/datasets/donnees-essentielles-de-la-commande-publique-consolidees-format-tabulaire/)

Déployer chaque ressource (fichier de données) pour consulter sa documentation.

## Données de la base SIRENE publiées par l'INSEE

La base SIRENE, gérée et publiée par l'INSEE, répertorie toutes les entreprises et administrations publiques, avec pas mal de données publiques le concernant :
adresse, typologie, taille, etc. Ces données sont très utiles pour enrichir les données sur les marchés publics grâce  à la clé commune : le SIRET.

La base SIRENE décrit deux types d'objets : les unités légales, identifiées par un SIREN (9 chiffres), et les établissements (SIREN + 5 caractères) :

- une **unité légale**, c'est la grosse maille, l'entreprise ou l'administration dans son ensemble : Commune de Rennes, Ministère de l'intérieur, Orange SA, etc.
- un **établissement**, c'est une implantation géographique ou un service lié à une unité légale : le siège, des bureaux, une usine, un entrepôt, etc.

Les DECP utilisant des SIRET pour identifier les acheteurs et les titulaires de marchés publics, nous pouvons récupérer à la fois les données de
l'unité légale et de l'établissement pour chacun de ces acteurs.

➡️ [Base Sirene des entreprises et de leurs établissements (SIREN, SIRET)](https://www.data.gouv.fr/fr/datasets/base-sirene-des-entreprises-et-de-leurs-etablissements-siren-siret/)

### Données de la base SIRENE publiées par Etalab

La mission Etalab, dépendant des services du Premier Ministre, republie les données des établissements avec des données de 
géolocalisation et avec une découpe par département.

➡️ [Base SIRENE des établissements (SIRET) - géolocalisée avec la Base d'Adresse Nationale (BAN)](https://www.data.gouv.fr/fr/datasets/base-sirene-des-etablissements-siret-geolocalisee-avec-la-base-dadresse-nationale-ban/)
