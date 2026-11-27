# Roadmap maître — proposition v0.1

Suivi : https://linear.app/frenndak/project/cavernfest-the-lost-forge-4b382d9a4119

| Lot | Linear | Objectif / preuve de passage |
|---|---|---|
| CF-R00 | FRE-158 | Registre, licences, analyse et spécifications indépendantes |
| CF-R01 | FRE-159 | Sac : placement, rotation, transactions et tests d'invariants |
| CF-R02 | FRE-160 | Synergies, événements et déterminisme |
| CF-R03 | FRE-161 | Fusions, alchimie et forge transactionnelles |
| CF-R04 | FRE-162 | Tranche jouable PvE : départ, combat, butin, retour |
| CF-R05 | FRE-163 | Marchand, trésor, bourse, automate et idle |
| CF-R06 | FRE-164 | Histoire, prestige, contenu et sauvegardes |
| CF-R07 | FRE-165 | Balance Lab, performances, finitions |

Horizon indicatif : jusqu'à un an. Les lots ne sont pas des barrières globales ; travailler en parallèle sur les tâches indépendantes. Sauvegarde et tests dès R01. Architecture cible C# métier indépendant du rendu Unity, à valider par prototype. Première tranche : sac → fusion → combat → butin → forge. Aucun gain de temps ni date de sortie garantis.

## Gouvernance
GitHub porte spécifications, code, preuves et décisions ; Linear porte les objectifs et statuts. Ne marquer Done qu'avec preuve. Éviter les doublons, l'abstraction prématurée et les imports de code non autorisés. Pas de nouvelles automatisations activées par cette initialisation.
