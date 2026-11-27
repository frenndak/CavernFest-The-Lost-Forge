# CF-R00 — Registre des sources externes

27 novembre 2026. Les cinq archives utilisateur ont été ouvertes et dénombrées ; le commentaire ZIP identifie le commit. Le SHA-256 porte sur le ZIP entier et ne certifie pas à lui seul la correspondance de chaque fichier avec GitHub. Aucun code tiers n'est publié ici. Les archives restent locales. Les chemins sont des cibles de recherche, pas une qualification de leurs algorithmes.

## Backpack Battles
- Source : https://github.com/yovanoc/backpack-battles/tree/7e807ee12666118cf76af2ba2cf3035878970fd7
- État : 216
- SHA-256 ZIP : 26ef6037c15e26181bd48f883ad635a434ca9bc6526c287d7a724e99504d0c78
- Licence / décision provisoire : Pas de LICENSE racine ; référence conceptuelle uniquement
- Cibles : src/bag.rs, geometry.rs, effect.rs, resolver.rs, battle.rs, balance/

## Cholopol
- Source : https://github.com/Cholopol/Cholopol-Tetris-Inventory-System/tree/15fe2605a6f981664e386c7dc16a227a0ea1a46c
- État : 324
- SHA-256 ZIP : 26f126e93a30302c72dd1519ecd33700f12633c306714509acd2c44c9016dd88
- Licence / décision provisoire : Apache-2.0 + NOTICE ; version Godot C#
- Cibles : addons/ctis/Core/Logic/, Core/Shape/, Core/ViewModels/, Core/Services/

## Pokémon Showdown
- Source : https://github.com/smogon/pokemon-showdown/tree/c7fa6f16503de510c319239b5b2d29d4f7abd8c4
- État : 1051
- SHA-256 ZIP : b403cbd8f023fb58f7236960497a32c61aec198f57787384c64ebd9c9c07fb0e
- Licence / décision provisoire : MIT (code serveur) ; exclure contenus Pokémon
- Cibles : sim/battle.ts, battle-queue.ts, battle-actions.ts, prng.ts, state.ts

## Progressia
- Source : https://github.com/darrylvankampen/Progressia/tree/c30ff4f463a8234f3afaf155f430de851b4a6432
- État : 202
- SHA-256 ZIP : 390186ae9c1a7f08b0a5b4e1119a87bb4bbf6e16a0ebe74d2f6127faa381e8fc
- Licence / décision provisoire : MIT annoncé README, pas de LICENSE racine ; vérifier périmètre
- Cibles : src/game/state/, skillEngine.js, modifierEngine.js, crafting/, prestiges/

## Shattered Pixel Dungeon
- Source : https://github.com/00-Evan/shattered-pixel-dungeon/tree/0fbf411d7e785c4cd99e2459d5361e2c534d65f6
- État : 1957
- SHA-256 ZIP : f276af590dd7cfe3968f03034d281fa2625c4dca53c96903cd593c94db48f940
- Licence / décision provisoire : GPL-3.0 ; principes généraux uniquement pour notre socle MIT
- Cibles : core/src/main/java/com/shatteredpixel/shatteredpixeldungeon/items/Recipe.java, items/, actors/

## Unity Crafting
- Source : https://github.com/ahmedAwedni/Unity-Crafting-System/tree/88c111b49f880cad78a0f728698bdf5afdd5516f
- État : 3 sources + licence (kit précédent)
- SHA-256 ZIP : —
- Licence / décision provisoire : MIT
- Cibles : CraftingRecipe.cs, CraftingManager.cs, CraftingStationTrigger.cs

## Factorio Calculator
- Source : https://github.com/KirkMcDonald/kirkmcdonald.github.io/tree/349ebfb5f0fe09145169b4b47bc1771f55c1a896
- État : À récupérer
- SHA-256 ZIP : —
- Licence / décision provisoire : Apache-2.0 à confirmer au commit
- Cibles : graph.js, solve.js, recipe.js, factory.js, matrix.js

## FsCheck
- Source : https://github.com/fscheck/FsCheck/tree/1ef52cfc65d5c318f5ee4da467df9087ad03e34c
- État : À récupérer
- SHA-256 ZIP : —
- Licence / décision provisoire : BSD-3-Clause à confirmer au commit
- Cibles : docs/, examples/, tests/ ; package de tests

## Ink
- Source : https://github.com/inkle/ink/tree/4011b8c0a01828c61dd2331613c1038a3a5f294b
- État : À récupérer
- SHA-256 ZIP : —
- Licence / décision provisoire : MIT à confirmer au commit
- Cibles : ink-engine-runtime/, tests/

## OR-Tools
- Source : https://github.com/google/or-tools/tree/100f66e6242ab8bf8d32feb8f3bf086db66ae2b5
- État : À récupérer
- SHA-256 ZIP : —
- Licence / décision provisoire : Apache-2.0 à confirmer au commit
- Cibles : ortools/sat/csharp/, ortools/sat/samples/

## Critères de qualification
Pour chaque composant : chemin précis, contrat fonctionnel original, dépendances, limites, licence et notices, tests de propriétés, comparaison coût/valeur, décision d’adaptation ou abandon. Ne pas confondre disponibilité et validation.