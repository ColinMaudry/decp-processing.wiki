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

- [ ] https://marches.ternum-bfc.fr/ (ARNIA BFC, profil d'acheteur principal de Bourgogne Franche Comté)
- [ ] [marches.maximilien.fr](http://marches.maximilien.fr/?page=entreprise.EntrepriseRechercherListeMarches)  (Profil d'acheteur principal d'Ile-de-France)
- [ ] [marches.megalisbretagne.org](http://marches.megalisbretagne.org/?page=entreprise.EntrepriseRechercherListeMarches) (Profil d'acheteur principal de Bretagne)

### Profils d'acheteurs qui ne semblent pas permettre le téléchargement en masse des DECP de leurs clients/membres, et dont les données ne sont pas encore consolidées par l'État

J'ai un temps collecté les données d'une bonne partie de ces plateformes et les ai publiées [sur data.gouv.fr](https://www.data.gouv.fr/fr/datasets/donnees-essentielles-des-marches-publics-des-plateformes-atexo/) .

- ~~https://centraledesmarches.com~~ (aggrégateur, pas profil d'acheteur)
- [ ] https://www.marches-securises.fr/
- [ ] https://e-marches06.fr/
- [ ] [marches.cnes.fr](http:///?page=entreprise.EntrepriseRechercherListeMarches) (Atexo)
- [ ] [marchespublics.paysdelaloire.fr](http://marchespublics.paysdelaloire.fr/?page=entreprise.EntrepriseRechercherListeMarches) (Atexo)
- [ ] [marchespublics596280.fr](http://marchespublics596280.fr/?page=entreprise.EntrepriseRechercherListeMarches) (Atexo) 
- [ ] [marchespublics.grandest.fr](http://marchespublics.grandest.fr/?page=entreprise.EntrepriseRechercherListeMarches) (Atexo)
- [ ] [marches.departement13.fr](http://marches.departement13.fr/?page=entreprise.EntrepriseRechercherListeMarches) (Atexo)
- [ ] [marchespublics.lenord.fr](http://marchespublics.lenord.fr/?page=entreprise.EntrepriseRechercherListeMarches) (Atexo)
- [ ] [alsacemarchespublics.eu](http://alsacemarchespublics.eu/?page=entreprise.EntrepriseRechercherListeMarches) (Atexo)
- [ ] [mpe-marseille.local-trust.com](http://mpe-marseille.local-trust.com/?page=entreprise.EntrepriseRechercherListeMarches) (Atexo)
- [ ] https://www.amf28.org/
- [ ] https://centreofficielles.com
- [ ] http://marchespublics.cdg43.fr (Dematis)
- [ ] http://buyer.safetender.com (https://www.e-occitanie.fr/fr/marches-publics)
- [ ] http://agglo-heraultmediterranee.marches-publics.info (AWS)
- [ ] https://agglo-limoges.e-marchespublics.com (Dematis)
- [ ] http://cde12.e-marchespublics.com (Dematis)
- [ ] https://dce.groupe-ada.com
- [ ] [Achat Hopital](https://plateforme.achat-hopital.com) (Atexo)
- [ ] [ADM 76](https://marchespublics.adm76.com) (Atexo)
- [ ] [Adullact](https://webmarche.adullact.org) (Atexo)
- [ ] [AMPA](https://demat-ampa.fr) (Atexo)
- [ ] [ANFH](https://plateforme-achats.anfh.fr) (Atexo)
- [ ] [CAS Marseille](https://cas-marseille.local-trust.com) (Atexo)
- [ ] [CDL](https://mpe-cdl-prod.local-trust.com) (Atexo)
- [ ] [CINOR](https://marches.cinor.fr) (Atexo)
- [ ] [CNFPT](https://www.marchespublics.cnfpt.fr) (Atexo)
- [ ] [CPRDLL](https://aof-crpdll-prod.local-trust.com) (Atexo)
- [ ] [France Televisions](https://www.appel-offres.francetelevisions.fr) (Atexo)
- [ ] [GAMA](https://mpe-gama-prod.local-trust.com) (Atexo)
- [ ] [Gestion des appels d'offres de formation professionnelle de Haute-Normandie](https://aof-formpro.hautenormandie.fr) (Atexo)
- [ ] [Grand Angouleme](https://marchespublics.grandangouleme.fr) (Atexo)
- [ ] [Grand Nancy](https://marchespublics.grand-nancy.org) (Atexo)
- [ ] [Habitat Toulouse](https://marches-habitatoulouse.local-trust.com) (Atexo)
- [ ] [Intermed](https://marchespublics.intermed-portail.net) (Atexo)
- [ ] [MRS AERO](https://marches.mrs.aero) (Atexo)
- [ ] [Plateforme du département des Vosges](https://marches.smic-vosges.fr) (Atexo)
- [ ] [Partenord](https://marches-partenord.local-trust.com) (Atexo)
- [ ] [Plateforme de formation de la région Occitanie](https://marchesformation.laregion.fr) (Atexo)
- [ ] [Plateforme de la Banque de France](https://achats-consultations.banque-france.fr) (Atexo)
- [ ] [Plateforme de la Guadeloupe](https://www.eguadeloupe.com) (Atexo)
- [ ] [Plateforme de la métropole Aix-Marseille-Provence](https://marchespublics.ampmetropole.fr) (Atexo)
- [ ] [Plateforme de la métropole de Nantes](https://marchespublics.nantesmetropole.fr) (Atexo)
- [ ] [Plateforme de la métropole Grand Reims](https://marches.grandreims.fr) (Atexo)
- [ ] [Plateforme de la métropole Montpellier 3M](https://marches.montpellier3m.fr) (Atexo)
- [ ] [Plateforme de la Nouvelle-Calédonie](https://portail.marchespublics.nc) (Atexo)
- [ ] [Plateforme de la région Occitanie](https://marchespublics.laregion.fr) (AWS, à vérifier)
- [ ] [Plateforme de la région Pays de la Loire](https://marchespublics.paysdelaloire.fr) (Atexo)
- [ ] [Plateforme de la Région Réunion](https://marches-publics.regionreunion.com) (Atexo)
- [ ] [Plateforme de la ville de St-Pierre](http://ville-saintpierre.local-trust.com) (Atexo)
- [ ] [Plateforme du département de l'Ain](http://marchespublics.ain.fr) (Atexo)
- [ ] [Plateforme du département de l'Eure](https://marchespublics.eure.fr) (Atexo)
- [ ] [Plateforme du département de la Manche](https://marches-publics-manche.fr) (Atexo)
- [ ] [Plateforme du département de la Moselle](https://marches57.local-trust.com) (Atexo)
- [ ] [Plateforme du département de la Meuse](https://profilacheteur.meuse.fr) (Atexo)
- [ ] [Plateforme du département de la Vienne](https://marches.departement86.fr) (Atexo)
- [ ] [Plateforme du département de Loire Atlantique](https://marches.loire-atlantique.fr) (Atexo)
- [ ] [Plateforme du département des Landes](https://marchespublics.landespublic.org) (Atexo)
- [ ] [Plateforme du département des Pyrénnées-Atlantiques](https://www.eadministration64.fr) (Atexo)
- [ ] [Plateforme du département du Gard](https://marchespublics.gard.fr) (Atexo)
- [ ] ~~[Plateforme du département du Nord](https://marchespublics.lenord.fr) (Atexo)~~
- [ ] [Plateforme du départment du Nord](https://lenord.marches-publics.info/) (AWS)
- [ ] [Plateforme Ordiges](https://www.webmarche.eu) (Atexo)
- [ ] [Plateforme RVVN](https://marches.rvvn.org) (Atexo)
- [ ] [Plateforme du département des Bouches-du-Rhône](https://marches.local-trust.com) (Atexo) ([données sur datasud](https://trouver.datasud.fr/dataset/donnees-essentielles-marches) ?)
- [ ] [Porte du Hainaut](https://marchespublics.agglo-porteduhainaut.fr) (Atexo)
- [ ] [Recia](https://webmarche.solaere.recia.fr) (Atexo)
- [ ] [Sydne](https://marchespublics.sydne.fr) (Atexo)
- [ ] [TCO](https://mp.tco.re) (Atexo)
- [ ] [Vendée Habitat](https://marches-vendeehabitat.local-trust.com) (Atexo)
- [ ] [Plateforme de Bordeaux Métropole](https://marchespublics.bordeaux-metropole.fr/) (Atexo, merci @raphaelmerx)