# Suivi des profils d'acheteurs

⚠️ mise à jour en cours, recensement sur data.gouv.fr des [données des plateformes Atexo](https://www.data.gouv.fr/organizations/atexo-decp/datasets)

Un profil d'acheteur, aussi appelé plateforme de marché, est une application Web qui permet aux acheteurs publics de publier leurs appels d'offres, de recueillir des candidatures et de gérer l'attribution des marchés publics. Certains profils d'acheteurs proposent davantage de fonctionnalités, comme la gestion de la planification (avant l'appel d'offres) et de l'exécution du marché (après l'attribution).

Jusqu'au 1er janvier 2024 et l'entrée en vigueur de l'arrêté de 2022, la publication des données devait se faire sur les profils d'acheteurs. Depuis le 1er janvier 2024, les acheteurs doivent se débrouiller pour que leur profil d'acheteur publie leurs données sur data.gouv.fr (exemple : [les données publiées par l'éditeur Atexo](https://www.data.gouv.fr/fr/organizations/atexo-decp/)).

### Profils d'acheteur dont les données sont consolidées par l'État

- [x] https://www.e-marchespublics.com/
- [x] https://www.xmarches.fr

L'État récupère l'essentiel des données consolidées via la DGFiP et son [protocole PESv2](https://www.collectivites-locales.gouv.fr/finances-locales/le-protocole-dechange-standard-pes), via une initiative individuelle des acheteurs. Ces données sont également présentes sur des profils d'acheteur, mais on ne peut pas savoir lesquels.


➡️ [Statistiques par source](https://139bercy.github.io/decp-monitoring/) (hors ligne)

### Profils d'acheteur qui permettent le téléchargement en masse des DECP de leurs clients/membres, et dont les données ne sont pas encore consolidées par l'État

- [ ] https://klekoon.com (voir #31 #32) ([512 acheteurs en 2019](https://www.data.gouv.fr/fr/datasets/declaration-profil-dacheteur-de-la-plateforme-klekoon/#resource-bce75f03-ba1a-476d-bcef-fb6805e104da))

### Profils d'acheteurs dont les données sont sur data.gouv.fr mais qui ne sont pas consolidées par l'État

- [ ] [Plateformes ATEXO](https://www.data.gouv.fr/organizations/atexo-decp/datasets)

### Profils d'acheteurs qui ne semblent pas permettre le téléchargement en masse des DECP de leurs clients/membres, et dont les données ne sont plus consolidées, ou pas encore consolidées par l'État

- [ ] https://marches-publics.info (AWS, (https://github.com/139bercy/decp-rama/pull/75)). Les marchés des plateforme suivantes sont agrégés par https://marches-publics.info, et donc potentiellement dans les DECP :
  - [ ] https://agysoft.marches-publics.info
  - [ ] http://commandepublique.ha-py.fr
  - [ ] http://www.pro-marchespublics.com
  - [ ] http://achats.regioncentre-valdeloire.fr
  - [ ] http://ladepeche-marchespublics.fr
- [ ] https://achatpublic.com (via le service DUME de l'AIFE)
  - [ ] [Plateforme de la région Auvergne-Rhône-Alpes](https://marchespublics.auvergnerhonealpes.eu) (achatpublic.com, vérifié ✅ )
- [ ] https://www.marches-publics.gouv.fr (PLACE, via le service DUME de l'AIFE)

Seule une partie des données des portails PLACE, achatpublic.com et AWS est récupérée, la plus ancienne. Les données récentes ne sont pas récupérées car AWS et l'AIFE ne les publie pas.

- ~~https://centraledesmarches.com~~ (aggrégateur, pas profil d'acheteur)
- [ ] https://www.marches-securises.fr/
- [ ] https://e-marches06.fr/
- [ ] https://www.amf28.org/
- [ ] https://centreofficielles.com
- [ ] http://marchespublics.cdg43.fr (Dematis)
- [ ] http://buyer.safetender.com (https://www.e-occitanie.fr/fr/marches-publics)
- [ ] http://agglo-heraultmediterranee.marches-publics.info (AWS)
- [ ] https://agglo-limoges.e-marchespublics.com (Dematis)
- [ ] http://cde12.e-marchespublics.com (Dematis)
- [ ] https://dce.groupe-ada.com
- [ ] [Plateforme de la région Occitanie](https://marchespublics.laregion.fr) (AWS, à vérifier)
- [ ] [Plateforme du départment du Nord](https://lenord.marches-publics.info/) (AWS)