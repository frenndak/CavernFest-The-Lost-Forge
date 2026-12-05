# Cavernfest: The Lost Forge — Roadmap maître v0.2
**Consolidation : 5 décembre 2026 · État : préproduction et propositions testables.**
**Suivi :** https://linear.app/frenndak/project/cavernfest-the-lost-forge-4b382d9a4119

> Cette roadmap étend la v0.1. Elle décrit des **choix de conception et des preuves exigées**, pas des systèmes Unity déjà implantés. Le dépôt public de jeu, le laboratoire privé de recherche et l'ancien prototype CavernFest sont **trois périmètres distincts**. Aucune archive, donnée, scène ou ressource tierce n'est importée automatiquement.

## 1. Identité : une aventure, pas deux jeux juxtaposés

Bram, aventurier bourru et cupide, explore **en 2D de profil** des cavernes reliées à une gare et à une forge abandonnées. Le cœur du jeu combine :
- **Plateforme/exploration physique :** saut, terrain dangereux, lanternes et creusement **ponctuel** de passages choisis. Les galeries ont des silhouettes irrégulières ; pas de minage libre de cubes.
- **Sac spatial manuel :** chaque forme, position, voisinage, poche étanche et objet préparé compte. Aucun assistant ne range automatiquement le sac du joueur, ni ne dévoile toutes les combinaisons secrètes.
- **Combat d'équipement à cadences :** petits affrontements fluides et majoritairement résolus par la préparation ; interventions tactiques possibles dans le sac pour les rencontres marquantes. Craft limité et volontaire en combat ; usure reliée à l'impact réellement subi.
- **Retour et ateliers :** butin → coffre explicite → laboratoire / forge / marchand → nouveaux choix d'expédition. L'automate aide sur les travaux répétitifs **autorisés**, sans prélever arbitrairement dans le sac.
- **Récit par les lieux et les gestes :** héritage d'un oncle inconnu, Cadillac, gare et wagon chargé, réouverture progressive de la forge, rapport ambigu entre Bram et « l'Avidité ». Indices subtils et réactions brèves, pas d'arrêts sur image explicatifs.

**Boucle du joueur à défendre :**
`préparer le sac → choisir un chemin → explorer et affronter une situation → jauger le détour / le retour → rentrer au quai → exploiter le résultat → repartir`.

Les scores, bombes et combinaisons arcade de l'ancien CavernFest sont **un patrimoine à étudier**, pas une structure qui supplante les expéditions, le sac et la forge du nouveau jeu.

## 2. Décisions acquises et paramètres à éprouver

| Domaine | Base de conception | À éprouver / ne pas présumer |
|---|---|---|
| Sac | Placement **manuel**, contacts locaux, zones réellement exposées, réactions naturelles à échéance selon SRTS | Aperçu non mutatif, coûts et notifications ; aucune fusion inconnue révélée |
| Terrain | Galeries persistantes, chemins alternatifs et retour praticable ; creusement local sans tuiles carrées visibles | Portée de la pioche, ruptures animées, performance, validation des itinéraires |
| Biomes | Chaleur, froid, humidité et lumière avec signal avant sanction ; Bram réagit physiquement | Timers / seuils exacts, effets sur protections et équipements |
| **Endurance** | **Une jauge visible dès la première sortie** ; elle remplace toute seconde jauge de fatigue | Seuil d'alerte 10 % **non figé** ; à zéro, le joueur doit pouvoir rentrer sans softlock |
| Combat | Équipement à cadence et interventions choisies ; consommables conservables | Pause tactique, fréquence d'usure, premier ennemi et première récompense |
| Bombes / charges | Une charge préparée peut servir **en combat ou sur un obstacle pré-identifié**, choix facultatif | Maquette du pont de schiste ; pas de terraformage universel ni de combats résolus systématiquement par explosif |
| Quai et repos | Clôture d'expédition → une nuit et passage au lendemain ; chambre du quai réhabilitable | Une seule clôture, un seul débit/recette, pas de nuit productive dupliquée |
| Narration | Lettre, arrivée en voiture, prise en main au quai, wagon/registre, désir de fortune | Raison exacte de l'abandon et origine de l'idole **ouvertes** ; cinématique facultativement passée |
| Progression | Branches stables, renouvellement local volontaire **après** jalon ; quai et acquis uniques persistants | Coût et signal du renouvellement ; matériel laissé sur place ; pas de reset forcé à chaque sortie |
| Interface | État du sac et exposition compréhensibles, carnet Combat/Aventure, voix expressive de Bram | **Un signal par incident**, détail sur demande ; pas de tutoriel interrompant l'action |

## 3. Première tranche jouable — deux sorties, pas un catalogue

**Démonstrateur « quai → galerie → retour → lendemain → deuxième sortie » :**

1. **Ouverture courte :** Bram arrive au domaine, le joueur reprend la main près de la Cadillac, découvre librement la gare et un premier indice du wagon. Les séquences d'arrivée peuvent être passées, sans perdre les repères utiles.
2. **Préparation :** sac de départ limité et entièrement manipulable. Contrôle du placement, annulation et conservation des objets ; aucun rangement automatique.
3. **Sortie A :** itinéraire sûr, courte scène de plateforme, scarabée de schiste ou autre ennemi identifiable, filon facultatif, retour ordinaire possible même à endurance nulle. Un incident d'usure au plus dans les scénarios de test ; aucun objet rare requis.
4. **Retour A :** un butin reçu une fois, même après rechargement ; bilan court ; dépôt / réparation **sur action explicite**, puis clôture une seule fois et passage au lendemain. Le joueur peut repartir sans faire le tour de chaque poste.
5. **Sortie B :** même secteur et un choix lisible entre passage humide/chaud et détour plus sûr. Tester protection locale d'un compartiment, temps d'exposition et réaction de Bram. Aucun didacticiel qui fige le jeu.
6. **Variante expérimentale, non obligatoire :** charge unique consommable en combat **ou** pour basculer une passerelle de schiste facultative au retour. Route normale inchangée ; pont persistant ; même dépense atomique avant/après sauvegarde.

**À ne pas intégrer au premier build :** génération complète de biomes, centaines d'objets, rangs de recettes, prestige, ligues, IA temps réel d'édition de salles, simulation complète de fluides, inventaire autonome, variété massive de bombes. Ces éléments exigent une démonstration de valeur après la tranche.

## 4. Lots de production et liens de suivi

| Lot | Linear | Résultat concret et porte de sortie |
|---|---|---|
| **CF-R00** Recherche, droits et spécifications | [FRE-158](https://linear.app/frenndak/issue/FRE-158) | Registre de sources, décisions originales, inventaire des assets, provenance et contrat de retour/terrain. Ne pas confondre recherche et code produit. |
| **CF-R01** Noyau du sac | [FRE-159](https://linear.app/frenndak/issue/FRE-159) | Rotation, empreintes, échanges, transactions atomiques et annulation ; tests d'invariants. Le joueur garde le contrôle du rangement. |
| **CF-R02** Synergies / SRTS | [FRE-160](https://linear.app/frenndak/issue/FRE-160) | Contacts uniques, compteurs d'exposition, réactions à échéance, déterminisme et aperçu limité aux effets connus. |
| **CF-R03** Forge / alchimie | [FRE-161](https://linear.app/frenndak/issue/FRE-161) | Préparation volontaire, recette cohérente, réservations, aucune consommation double, refus sans mutation. |
| **CF-R04** Tranche de jeu et expéditions | [FRE-162](https://linear.app/frenndak/issue/FRE-162) | **Deux sorties réellement jouées** (terrain, combat, sac, choix climatique, retour, sauvegarde/reprise) ; pas seulement deux JSON. |
| **CF-R05** Quai / activités | [FRE-163](https://linear.app/frenndak/issue/FRE-163) | Une clôture → un lendemain ; dépôt/achat/réparation explicites ; premiers rôles de Brok/automate sans passage imposé par tous les postes. |
| **CF-R06** Récit et progression | [FRE-164](https://linear.app/frenndak/issue/FRE-164) | Prologue cohérent, indices rejouables, jalons stables et renouvellement volontaire local, idole/Avidité sans révélation prématurée. |
| **CF-R07** Contrôle qualité et équilibrage | [FRE-165](https://linear.app/frenndak/issue/FRE-165) | Seeds déterministes, rejouabilité, profils de performance, tests avant/après, petit groupe de retours d'usage. |

Les lots ne sont **pas** des jalons calendaires ni des murs rigides. Les tâches indépendantes peuvent avancer parallèlement, mais une démonstration complète de la boucle est indispensable avant de multiplier le contenu. Horizon de travail indicatif : jusqu'à un an, sans promesse de date.

## 5. Contrats de qualité pour la tranche

- **Sac :** annuler un dépôt laisse formes/quantités/identités/effets identiques ; aucune réaction doublée aux contacts multiples ; une poche étanche protège seulement son contenu réellement couvert.
- **Combat :** un impact = au plus une décision d'usure ; un déplacement d'objet n'accorde pas une recharge gratuite ; un consommable n'est dépensé qu'au moment de l'action validée.
- **Retour :** l'aller **et** le retour sont praticables avec le profil de référence ; à zéro endurance pas de blocage/longue punition. Un secret ou raccourci facultatif ne verrouille pas le retour normal.
- **Pont de schiste :** ouvrir un pont déjà ouvert ou utiliser une charge déjà dépensée est refusé sans débit ; après rechargement, pont toujours franchissable et charge toujours consommée une seule fois.
- **Quai :** dépôt, réparation, reçu, bilan et nuit sont **idempotents** ; aucun second lendemain après une même clôture. Il doit être possible de repartir sans forcer une succession de menus.
- **Joueur :** Bram et son sac réagissent visiblement, le HUD ne montre qu'un signal principal par incident et reste utilisable quand il est replié. Un test sans son doit conserver les indices essentiels.
- **Unity :** commits/versions de scènes, prefabs, GUID, assets d'origine et droits enregistrés. Une validation C# ou une simulation ne prouve ni le rendu, ni la prise en main.

**Niveaux de preuve :** D0 = spécification ; D1 = tests statiques et invariants ; D2 = Unity Editor/PlayMode sur commit exact ; D3 = build joué sur machine cible ; D4 = prépublication/UX/droits. Ne pas inscrire « livré » sur une idée simplement trouvée dans le laboratoire.

## 6. Reprise de l'ancien CavernFest — bibliothèque d'idées, pas migration brute

L'ancien prototype Unity `frenndak/CavernFest` possède des travaux documentés sur bombe, déplacement, score, salles et outils. Son architecture, ses données et sa roadmap sont **différentes**. Étudier seulement ce qui accélère un besoin confirmé du nouveau jeu :
- télégraphie/retour de l'explosion et cohérence de collisions ;
- objet explosif à **double usage volontaire**, pas solution universelle ;
- réactions physiques de Bram et petites scènes rejouables ;
- outillage d'audit Unity et génération de salles **adapté aux galeries irrégulières**.

**Aucune copie automatique** de `Assets`, `.meta`, personnages, scores, HUD, catalogue ou scripts de l'ancien runtime vers The Lost Forge. Exiger une revue de droits/provenance, un portage isolé, un test, puis une décision explicite. Le laboratoire de recherche reste privé ; seules les spécifications originales validées et les ressources dont les droits sont qualifiés peuvent être publiées ici.

## 7. Gouvernance et prochaine porte

**Priorité immédiate :** confronter les contrats des deux sorties à la base C# disponible et à l'état réel du projet Unity, identifier les scènes/animations manquantes, puis livrer le plus petit parcours réel sans forcer la construction du Maker Studio ou d'un moteur indépendant.

Pour toute PR de développement : fichier/commit source identifié, règle de gameplay préservée, test positif et **test qui échoue sur le bug recherché**, démonstration D2/D3 quand pertinente, sauvegarde/rollback des assets. Une passe de recherche sans exécution doit être déclarée comme telle.
