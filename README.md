# Groupe Valmont – Sujet 9 (Datamining)

Projet de fin de module Datamining. Le Groupe Valmont exploite 32 hôtels (3 à 5 étoiles) et veut remplacer l'intuition de son revenue manager par des règles : prix, annulations, surréservation, types de séjours, réservations anormales.

Membres : Abdessaleme Doublani, Nour El Houda Boulkenater, Maya Taieb, Samia Belhadj, Khalil Bouamama, Idir Kheniche.

## Organisation du dépôt

```
data/raw/        fichiers fournis (Valmont_reservations.csv, Valmont_hotels.csv)
data/clean/      fichiers produits par le nettoyage, utilisés par toutes les questions
notebooks/       un notebook par bloc de questions
figures/         graphiques exportés
slides/          PDF de la soutenance
```

| Notebook | Questions |
|---|---|
| `01_nettoyage.ipynb` | préparation des données |
| `annulations_Q1_Q2.ipynb` | Q1, Q2, Q5 |
| `prix_Q3_Q4.ipynb` | Q3, Q4 |
| `prediction_Q5_Q6.ipynb` | Q6 (recalcule les probabilités de la Q5 puis simule la surréservation) |
| `typologie_Q7.ipynb` | Q7 |
| `politique_Q8.ipynb` | Q8 |
| `anomalies_Q9.ipynb` | Q9 |

Ordre d'exécution : `01_nettoyage` d'abord, puis `typologie_Q7` avant `politique_Q8`. Les autres sont indépendants. Dépendances dans `requirements.txt`.

## Nettoyage

Les fichiers ne sont pas propres. Ce qu'on a trouvé et ce qu'on en a fait :

| Problème | Nombre | Décision |
|---|---|---|
| Doublons exacts (même identifiant, ligne identique) | 140 | supprimés : 940 → 800 lignes |
| `nb_personnes` manquant | 20 | remplacé par la médiane du segment déclaré (groupe 11, loisir 2, affaires 1), car une médiane globale (1) sous-estimerait les groupes. Une colonne `nb_personnes_impute` garde la trace |
| `petit_dejeuner` manquant | 20 | modalité `inconnu`, on n'invente pas de valeur |
| Prix de la nuit à 0 € | 3 | mis à part dans `anomalies_a_part.csv`, exclus de la modélisation, réutilisés en Q9 |
| Séjours de 365 nuits | 3 | même traitement |
| `nuitees_cumulees_client` plus petit que le séjour en cours | 78 | colonne marquée `cumul_incoherent`, et exclue du modèle de prédiction (risque que la valeur soit calculée après coup) |

Vérifications sans problème trouvé : modalités des colonnes texte (pas de faute de frappe ni d'espace parasite), mois entre 1 et 12, délais positifs, tous les `hotel_id` présents dans la table hôtels. `prix_nuit_eur` est bien un prix par nuit : il n'a aucun lien avec le nombre de nuits (corrélation −0,03).

Fichiers produits :
- `reservations_modelisation_794.csv` : 794 réservations, sans les 6 impossibles. Utilisé pour Q1 à Q8.
- `reservations_propres_800.csv` et `anomalies_a_part.csv` : utilisés pour Q9.

La dernière section du notebook relit les fichiers écrits et vérifie automatiquement les comptes de lignes, les doublons, les manquants, les plages de valeurs et la jointure.

## Q1 – Qu'est-ce qui distingue une réservation annulée ?

**Ce qu'on a compris.** Deux hypothèses s'opposent : les plateformes (revenue manager) ou la clientèle loisir (directeurs). On les a écrites avant de regarder les données.

**Méthode.** Taux d'annulation par canal et par segment, comparé au taux global (26 %), avec l'effectif à côté de chaque taux. Puis les mêmes taux à segment égal et à délai égal.

**Pourquoi.** Si les plateformes avaient surtout des clients loisir, elles paraîtraient mauvaises à cause de leurs clients. Le croisement permet de ne pas confondre les deux effets.

**Résultat.** Les OTA annulent à 28 %, à peine au-dessus de la moyenne, et le canal direct à 27 %. À segment égal, les OTA annulent même moins chez les clients affaires (15 % contre 20 %). Le segment fait un vrai écart (affaires 16 %, loisir 32 %, groupe 33 %), mais il s'explique par le délai : loisir et groupe réservent environ 55 jours avant, affaires 9. Les annulées ont été réservées 52 jours avant l'arrivée (médiane), les honorées 22.

**Conclusion.** Ce n'est pas le canal qui compte, c'est le délai de réservation.

## Q2 – Un client qui réserve tôt est-il un client sûr ?

**Méthode.** Taux d'annulation par tranche de délai (0-7, 8-30, 31-60, 61-120, plus de 120 jours), puis par tranche et par segment.

**Pourquoi.** Un taux par tranche montre la forme du lien, une corrélation ne la montre pas. Le croisement avec le segment vérifie que l'effet ne vient pas seulement du type de client.

**Résultat.** C'est l'inverse de l'idée reçue : 16 % d'annulation à moins d'une semaine, 20 %, 27 %, 32 %, puis 67 % au-delà de 4 mois. La dernière tranche n'a que 46 réservations, mais la hausse est régulière. On la retrouve chez les loisirs et les groupes pris séparément. Chez les clients affaires, on ne peut pas tester, presque tous réservent moins d'un mois avant.

**Recommandation.** Au-delà de 60 jours : acompte ou tarif non remboursable avec une petite remise, annulation gratuite seulement jusqu'à 30 jours avant l'arrivée.

## Q3 – Un prix de nuitée défendable

**Méthode.** Exploration (prix selon catégorie, mois, week-end, canal, délai, matrice de corrélation), puis régression linéaire sur le logarithme du prix, avec catégorie, haute saison, week-end, canal OTA et délai. Comparée à un modèle qui prédit la moyenne, à une régression sur le prix brut et à un kNN.

**Pourquoi.** Le prix est une valeur continue, donc c'est une régression. La régression linéaire donne des coefficients qu'un directeur peut lire. Le log a été choisi après avoir regardé les résidus : sur le prix brut, l'erreur grossissait avec le prix et les 5 étoiles les plus chers étaient sous-estimés. Avec le log, les résidus sont plus réguliers et chaque effet se lit en pourcentage.

**Vérifications.** Séparation 70 % apprentissage / 30 % test. L'erreur est la même sur les deux (le modèle ne mémorise pas). Pour le kNN, k = 10 a été choisi par validation croisée à 5 blocs, avec standardisation dans un pipeline. Ajouter l'hôtel (32 colonnes) n'améliore pas l'erreur en validation croisée : chaque hôtel n'a que 14 à 39 réservations.

| Modèle | Erreur typique (RMSE test) | R² |
|---|---|---|
| Moyenne pour tous | 106 € | 0 |
| Régression sur le prix | 23 € | 0,953 |
| kNN (k = 10) | 20,6 € | 0,962 |
| Régression sur le log du prix (retenue) | 20,1 € | 0,964 |

On garde la régression sur le log : aussi précise que le kNN, et explicable.

**Saisons.** Les prix par mois montrent trois courbes parallèles (une par catégorie), plus hautes en juin, juillet, août et décembre. On retient donc deux saisons. Ce découpage vient des données, pas de l'entreprise.

**Résultat.** 4 étoiles +54 %, 5 étoiles +225 % par rapport au 3 étoiles, haute saison +23 %, week-end +14 %, plateformes −7 %. La grille complète (canal direct, réservation à 30 jours) est dans `notebooks/grille_tarifaire.csv`. La fourchette correspond aux 10e et 90e percentiles des prix réels dans chaque case.

| Catégorie | Basse, semaine | Basse, week-end | Haute, semaine | Haute, week-end |
|---|---|---|---|---|
| 3 étoiles | 100 € | 114 € | 124 € | 141 € |
| 4 étoiles | 154 € | 176 € | 190 € | 217 € |
| 5 étoiles | 325 € | 371 € | 401 € | 458 € |

## Q4 – Sur quelles périodes la grille tient-elle ?

**Méthode.** Chaque prix est prédit par un modèle qui n'a pas vu la réservation (`cross_val_predict`, 5 blocs). On mesure par mois, par catégorie et saison, et par hôtel : le biais (erreur avec son signe), l'erreur moyenne et la part d'erreurs de plus de 20 %.

**Pourquoi.** Juger la grille sur les données qui ont servi à la construire la ferait paraître meilleure qu'elle n'est.

**Résultat.** Le biais reste entre −1 % et +3 % tous les mois : la grille ne penche dans aucun sens. Elle est la plus précise en haute saison (erreur de 8 à 9 %, 2 à 4 % de grosses erreurs en juin et juillet). Avril et mai sont les mois les moins fiables (17 % de grosses erreurs). Par catégorie : 0 % de grosses erreurs pour les 5 étoiles en haute saison, 25 % pour les 3 étoiles en basse saison. Par hôtel, les biais vont de −4 % à +7 %, trop peu de réservations pour corriger hôtel par hôtel.

**Recommandation.** Grille telle quelle en 4 et 5 étoiles et en haute saison. Fourchette plutôt que prix fixe pour les 3 étoiles en basse saison et en avril-mai.

**Limites.** Le modèle reproduit les prix pratiqués, pas le prix qui maximise le revenu. Le surcoût du week-end est le même quelle que soit la saison, alors qu'il est plus faible en haute saison pour les 3 étoiles.

## Q5 – Prévoir l'annulation au moment de la réservation

**Méthode.** Classification par kNN, à partir des informations connues à la réservation. Séparation 70/30 stratifiée. k choisi par AUC en validation croisée (5 blocs) sur l'apprentissage seulement, puis choix du seuil.

**Pourquoi.** On prédit oui ou non, donc c'est une classification. Le kNN donne une probabilité, qui sert ensuite à compter les annulations attendues (Q6). L'AUC est utilisée pour choisir k parce qu'elle ne dépend d'aucun seuil.

**Vérifications.** L'AUC monte de 0,57 (k = 5) à environ 0,63 (k = 71 à 101). Au-delà de 51, les écarts sont plus petits que l'écart-type entre blocs (≈ 0,06) : on garde k = 51. Ajouter le nombre de nuits, de personnes ou le prix fait baisser l'AUC : seul le délai est gardé. Avec ou sans `nuitees_cumulees_client`, le résultat ne change pas, on l'exclut par prudence. Par quart de probabilité, la probabilité prédite est proche du taux réel (17 % prévu pour 15 % réel, 42 % pour 46 %).

**Résultat.** AUC de 0,67 sur le test (0,62 ± 0,06 en validation croisée). Au seuil par défaut de 0,50, le modèle ne trouve que 3 annulations sur 62. Au seuil de 0,30, il en trouve 33, et une alerte est juste 38 % du temps (26 % au hasard). Une règle simple, délai supérieur à 45 jours, fait aussi bien (F1 0,46 contre 0,44).

**Recommandation.** Ne pas juger un client seul, le modèle se trompe trop sur un cas individuel. Utiliser les probabilités pour estimer le nombre d'annulations attendues par catégorie d'hôtel. Si on veut repérer les réservations à risque, prendre un seuil bas (0,20 à 0,30) : rater une annulation laisse une chambre vide, une fausse alerte coûte peu.

## Q6 – Surréservation

**Ce qu'on a compris.** On veut accepter plus de réservations qu'il n'y a de chambres pour compenser les annulations, sans trop risquer de refuser un client à l'arrivée. Un refus coûte bien plus cher qu'une chambre vide.

**Méthode.** On se place une nuit où l'hôtel est complet. Pour chaque hôtel, on teste de 0 à 40 % de réservations en plus de la capacité. Pour chaque niveau, on simule 10 000 fois les annulations : chaque réservation reçoit une probabilité tirée parmi celles de l'hôtel (kNN de la Q5) et s'annule ou non. On compte les clients refusés et les chambres vides. On garde le niveau qui coûte le moins, à condition que le risque de refuser au moins un client reste sous 5 %. Coût d'un refus : 5 chambres vides, avec 10 et 20 testés en sensibilité.

**Pourquoi.** La Q5 a montré que le modèle se trompe sur un client seul mais que ses probabilités sont justes par groupe : c'est ce qu'il faut pour compter les annulations d'un hôtel. La simulation donne toute la distribution des annulations, donc le risque de refus, pas seulement la moyenne. Le plafond de 5 % traduit la consigne de la direction (« sans risquer de refuser un client »).

**Vérifications.** Le notebook recalcule les probabilités de la Q5 à partir des 794 réservations nettoyées (même découpage, même k) : 26,0 % prédit pour 26,1 % réel. On n'utilise pas le fichier brut, qui contient encore les doublons et les réservations impossibles. Le coût d'un refus change très peu le résultat (1 639 réservations en plus pour 5 et 10, 1 620 pour 20) : c'est le plafond de risque qui décide.

**Résultat.** 10 à 111 réservations en plus selon l'hôtel, soit 16 à 33 % de sa capacité, 26 % en moyenne. Sur une nuit où les 32 hôtels sont complets (6 003 chambres), les chambres vides attendues passent de 1 548 à 340, pour environ 4 clients refusés sur tout le groupe. Les hôtels qui annulent le plus (H54 à Nantes, 29,9 % estimé) surréservent davantage que ceux qui annulent le moins (H53 à Marseille, 21,3 %).

**Recommandation.** Pour une nuit donnée, accepter jusqu'à la capacité plus le supplément calculé pour chaque hôtel (environ un quart des chambres), et refaire le calcul quand le taux d'annulation change, par exemple après la mise en place des acomptes de la Q2.

**Limite.** Les données n'ont ni date d'arrivée ni date de départ : la simulation suppose un hôtel complet et des annulations indépendantes. Les probabilités d'un hôtel viennent de 14 à 39 réservations seulement.

## Q7 – Combien de types de séjours a-t-on réellement ?

**Méthode.** k-means sur nombre de nuits, nombre de personnes, délai, week-end et prix relatif (prix divisé par la médiane de la catégorie). Standardisation, `n_init=10`, k choisi avec la méthode du coude et le score de silhouette.

**Pourquoi.** Il n'y a pas de colonne cible : c'est un problème non supervisé. Le prix est pris relativement à la catégorie, sinon k-means séparerait juste les 3, 4 et 5 étoiles et on décrirait l'hôtel, pas le séjour. L'annulation et le segment déclaré sont laissés dehors : on les compare aux groupes après coup. La standardisation évite que le délai (0 à 235) écrase le week-end (0 ou 1).

**Vérifications.** Silhouette maximale à k = 4 (0,31), et le gain d'inertie chute ensuite. Même inertie et mêmes tailles de groupes sur 5 graines différentes. 4 % des séjours ont une silhouette négative.

**Résultat.** Quatre types : courts séjours de semaine (38 %), week-ends (26 %), groupes (18 %), longs séjours anticipés (18 %). Le segment déclaré ne les recoupe qu'en partie : « groupe » est fiable (93 % dans un seul type), « loisir » se répartit sur 3 types et « affaires » sur 2.

**Limite.** Avec une silhouette de 0,31, les types se chevauchent en partie.

## Q8 – Quelle politique pour chaque type ?

**Méthode.** Analyse exploratoire des types de Q7 : moyenne et médiane, taux d'annulation par type avec effectif, taux par tranche de délai, vérification par catégorie d'hôtel, effet du petit-déjeuner, chambres-nuits de semaine honorées. Hypothèses écrites avant de conclure.

**Pourquoi.** Un cluster n'a pas d'autre identité que ses membres : il faut le décrire. La médiane est donnée à côté de la moyenne parce que les délais sont étirés par quelques réservations très anticipées.

**Résultat.** Groupes (35 %) et longs séjours anticipés (33 %) annulent plus que les courts séjours de semaine (21 %) et les week-ends (23 %). L'écart est significatif (khi-deux, p = 0,0014). Ils réservent aussi plus tôt (médiane 58 et 84 jours) : type et délai sont liés, on ne sépare pas les deux effets. En 5 étoiles, les week-ends annulent aussi à 33 %. Le petit-déjeuner ne change rien en moyenne (25,8 % contre 25,6 %), sauf peut-être pour les longs séjours (26 % contre 34 %, sur 50 et 87 réservations).

Les courts séjours de semaine fournissent 51 % des chambres-nuits de semaine honorées, devant les longs séjours anticipés (34 %) et les groupes (15 %). Hypothèse : une chambre par réservation, ce qui sous-estime les groupes.

| Type | Tarif | Annulation | Services |
|---|---|---|---|
| Courts séjours de semaine | pas de remise | gratuite jusqu'à 48 h avant | petit-déjeuner en option, accords entreprise |
| Week-ends | garder la prime de week-end | souple, acompte à tester en 5 étoiles | — |
| Groupes | remise seulement contre acompte | acompte non remboursable, date butoir | forfait avec petit-déjeuner |
| Longs séjours anticipés | non remboursable −5 à −10 % ou flexible plus cher | acompte au-delà de 60 jours | petit-déjeuner à tester en pilote |

## Q9 – Réservations anormales

**Méthode.** Statistiques descriptives et boîtes à moustaches, règle des valeurs impossibles, puis trois méthodes de détection : IQR et Z-score calculés par groupe (prix par catégorie, nuits et personnes par segment), et DBSCAN sur nuits, personnes, prix et étoiles. Décision : bloquer les valeurs impossibles, vérifier ce qui est signalé par au moins 2 méthodes sur 3, confirmer le reste.

**Pourquoi.** Un prix normal en 5 étoiles serait aberrant en 3 étoiles, d'où des seuils par groupe. DBSCAN regarde toutes les variables en même temps. eps = 0,5 a été choisi au coude de la courbe des distances au 8e voisin, min_samples = 8 (2 × 4 variables).

**Vérifications.** IQR et Z-score retrouvent les 6 erreurs de saisie, DBSCAN en rate une (0 €, ressemble sinon à une réservation 3 étoiles bon marché) : c'est pourquoi la règle des valeurs impossibles est gardée en plus. On a comparé le taux d'annulation des réservations signalées à celui de toutes les réservations.

**Résultat.** 6 réservations à bloquer (3 à 0 €, 3 de 365 nuits) et 2 à vérifier (un groupe de 16 personnes sur 6 nuits, un séjour loisir de 7 personnes en 5 étoiles). Les séjours seulement longs pour leur segment annulent comme les autres (24 % contre 26 %) : ce sont de vrais clients. Le bruit de DBSCAN, surtout de grands groupes, annule à 45 %.

**Recommandation.** Le fichier n'a pas d'année : on suppose qu'il couvre 12 mois. Cela fait 0,5 dossier à bloquer et 0,2 à vérifier par mois. Un contrôle automatique à la saisie suffit (prix supérieur à 0 €, 30 nuits maximum). Pour les grands groupes atypiques, un acompte plutôt qu'un blocage.

## Synthèse : la nouvelle politique commerciale

- **Grille tarifaire** : 12 prix par catégorie, saison et jour, avec fourchette. Erreur typique de 20 € au lieu de 106 € pour un prix unique. Fourchette seule pour les 3 étoiles en basse saison et en avril-mai.
- **Surréservation par hôtel** : accepter la capacité plus 16 à 33 % selon l'hôtel (26 % en moyenne), avec moins de 5 % de risque de refuser un client.
- **Conditions par type de séjour** : acompte pour les groupes et pour toute réservation à plus de 60 jours, tarif non remboursable proposé aux longs séjours, souplesse pour les courts séjours de semaine qui remplissent la semaine.
- **Contrôle des réservations** : blocage automatique des prix à 0 € et des séjours de plus de 30 nuits.
- **Gain estimé sur les chambres vides** : sur une nuit où les 32 hôtels sont complets, 1 548 chambres vides attendues sans surréservation, 340 avec, pour environ 4 clients refusés.

## Limites

- Pas d'année ni de date de réservation : on suppose que les données couvrent 12 mois.
- 14 à 39 réservations par hôtel : les règles sont faites par catégorie, pas par hôtel.
- La grille reproduit les prix pratiqués, pas le prix qui maximise le revenu.
- Type de séjour et délai sont liés, on ne sait pas lequel des deux explique l'annulation.
- L'imputation de `nb_personnes` est faite avant la séparation apprentissage/test (20 lignes sur 800, effet négligeable).
- La surréservation suppose une nuit où l'hôtel est complet, faute de dates d'arrivée et de départ.
- L'effet d'un acompte sur le volume de réservations n'est pas mesuré : à tester en pilote.
