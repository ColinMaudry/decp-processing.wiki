Descriptions récupérées ici : https://data.economie.gouv.fr/api/explore/v2.1/catalog/datasets/decp-2022-marches-valides

| Nom du champ                                           | Type de champ                | Type de donnée  | Description |
|--------------------------------------------------------|------------------------------|-----------------|-------------|
| titulaire_id_1                                         | Pas de type de champ         | Text           | Identifiant du titulaire |
| titulaire_typeIdentifiant_1                            | Catégorie                    | Text           | Type d'identifiant |
| titulaire_id_2                                         | Pas de type de champ         | Text           | Identifiant du titulaire |
| titulaire_typeIdentifiant_2                            | Catégorie                    | Text           | Type d'identifiant |
| titulaire_id_3                                         | Pas de type de champ         | Text           | Identifiant du titulaire |
| titulaire_typeIdentifiant_3                            | Catégorie                    | Text           | Type d'identifiant |
| procedure                                             | Catégorie                    | Text           | Procédure de passation du marché public |
| nature                                               | Catégorie                    | Text           | Nature du marché public |
| codeCPV                                              | Pas de type de champ         | Text           | Code CPV principal |
| dureeMois                                            | Pas de type de champ         | BigInteger     | Durée totale du marché public en nombre de mois |
| datePublicationDonnees                               | Pas de type de champ         | Date          | Date de publication des données essentielles du marché public |
| id                                                  | Clé d'entité (PK)            | Text          | Numéro d'identification unique de marché public |
| formePrix                                           | Catégorie                    | Text          | Forme du prix |
| dateNotification                                    | Pas de type de champ         | Date          | Date de notification |
| objet                                              | Pas de type de champ         | Text          | Objet du marché public ou du lot |
| montant                                            | Pas de type de champ         | Float         | Montant HT forfaitaire ou estimé maximum en euros |
| acheteur.id                                        | Pas de type de champ         | Text          | Identification de l'acheteur |
| source                                             | Origine                      | Text          | Source des données |
| lieuExecution.code                                 | Pas de type de champ         | Text          | Code du lieu principal d'exécution |
| lieuExecution.typeCode                             | Catégorie                    | Text          | Type de code du lieu principal d'exécution |
| considerationsSociales                             | Catégorie                    | Text          | Considérations sociales |
| considerationsEnvironnementales                    | Catégorie                    | Text          | Considérations environnementales |
| marcheInnovant                                     | Catégorie                    | Text          | Marché comportant des travaux, services ou fournitures innovants |
| ccag                                              | Catégorie                    | Text          | CCAG de référence |
| offresRecues                                      | Catégorie                    | BigInteger    | Nombre d'offres reçues |
| attributionAvance                                 | Catégorie                    | Text          | Attribution d'une avance |
| typeGroupementOperateurs                          | Catégorie                    | Text          | Type de groupement d'opérateurs économiques |
| sousTraitanceDeclaree                             | Catégorie                    | Text          | Sous-traitance déclarée pendant la phase de passation |
| idAccordCadre                                     | Catégorie                    | Text          | id Accord Cadre |
| techniques                                        | Catégorie                    | Text          | Technique d'achat |
| modalitesExecution                                | Catégorie                    | Text          | Modalité d'exécution du marché public |
| tauxAvance                                       | Pas de type de champ         | Float         | Taux de l'avance attribuée |
| origineUE                                        | Catégorie                    | Text          | Part des produits issus de l'Union européenne |
| origineFrance                                    | Catégorie                    | Text          | Part des produits fabriqués en France |
| typesPrix                                        | Catégorie                    | Text          | Type de prix |
| typePrix                                         | Catégorie                    | Text          |  |
| dureeMoisModification                            | Pas de type de champ         | BigInteger    | Durée modifiée du marché public en nombre de mois |
| datePublicationDonneesModification               | Pas de type de champ         | Text          | Date de publication des données essentielles de la modification |
| montantModification                              | Pas de type de champ         | Float         | Montant modifié en euros HT |
| dateNotificationModification                     | Pas de type de champ         | Text          | Date de la notification de la modification apportée au marché public |
| idModification                                   | Catégorie                    | Text          | Numéro d'identification de la modification |
| source_open_data                                 | Origine                      | Text          |  |
| idActeSousTraitance                              | Catégorie                    | Text          | Numéro d'identification de l'acte spécial de sous-traitance |
| dureeMoisActeSousTraitance                       | Catégorie                    | BigInteger    | Durée du contrat de sous-traitance en nombre de mois |
| dateNotificationActeSousTraitance                | Pas de type de champ         | Date          | Date de notification de l'acte spécial de sous-traitance |
| datePublicationDonneesActeSousTraitance         | Pas de type de champ         | Date          | Date de publication des données essentielles de l'acte spécial de sous-traitance |
| montantActeSousTraitance                         | Pas de type de champ         | Float         | Montant en euros HT attribué au sous-traitant |
| variationPrixActeSousTraitance                   | Pas de type de champ         | Float         | Modalités de variation du prix du contrat de sous-traitance |
| idSousTraitant                                   | Catégorie                    | Text          | Identifiant du sous-traitant |
| typeIdentifiantSousTraitant                      | Catégorie                    | Text          | Type d'identifiant |
| idTitulaireModification                          | Catégorie                    | Text          | Identifiant du titulaire modifié |
| typeIdentifiantTitulaireModification             | Catégorie                    | Text          | Type d'identifiant du titulaire modifié |
| dateNotificationModificationModification         | Pas de type de champ         | Date          | Date de la notification de la modification apportée au marché public |
| datePublicationDonneesModificationModification   | Pas de type de champ         | Date          | Date de publication des données essentielles de la modification |
| idModificationActeSousTraitance                  | Catégorie                    | Text          | Numéro d'identification de l'acte spécial de sous-traitance modifié |
| dureeMoisModificationActeSousTraitance           | Catégorie                    | BigInteger    | Durée modifiée du contrat de sous-traitance en nombre de mois |
| dateNotificationModificationSousTraitanceModificationActeSousTraitance | Pas de type de champ | Date | Date de notification de la modification de l'acte spécial de sous-traitance |
| montantModificationActeSousTraitance             | Pas de type de champ         | Float         | Montant en euros HT modifié attribué au sous-traitant |
| datePublicationDonneesModificationActeSousTraitance | Pas de type de champ      | Date          | Date de publication des données essentielles de la modification de l'acte spécial de sous-traitance |
| uid                                              | Pas de type de champ         | Text          |  |
