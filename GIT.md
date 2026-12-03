# Mémo Git

Dépôt : https://github.com/rfboulier/angle-doigt.git

## Branches
| Branche | Rôle | Part de | Fusionne dans |
|---|---|---|---|
| `main` | version montrable ou en ligne | | |
| `dev` | travail intégré | `main` | `main`, quand c'est stable |
| `feature/nom-court` | une nouveauté | `dev` | `dev` |
| `fix/nom-court` | une correction | `dev` | `dev` |

Noms en minuscules, mots séparés par des tirets : `feature/animation-accueil`, `fix/titre-mobile`.

## Règles pour Claude
- Avant de modifier un fichier, vérifier la branche (`git status`). Si c'est `main` ou `dev`, proposer une branche `feature/` ou `fix/`.
- Jamais de commit direct sur `main`.
- Commit, fusion, push et suppression de branche seulement sur demande.
- Pas de `push --force`, de `reset --hard` ni de réécriture d'historique sans accord explicite.
- Lancer `npm run build` avant un commit. S'il échoue, ne pas committer.
- Un commit par changement cohérent, message court en français : « Ajoute l'animation d'accueil ».
- Ne jamais committer `node_modules`, `dist`, `.idea` ni un secret.
- Pas de pull requests ni de protection de branches avant le 19 décembre 2026.

## Commencer une tâche
    git switch dev
    git pull
    git switch -c feature/nom-court

## Terminer une tâche
    git switch dev
    git pull
    git merge --no-ff feature/nom-court
    git push
    git branch -d feature/nom-court

## Publier une version
    git switch main
    git pull
    git merge --no-ff dev
    git push
    git switch dev

## Correction urgente de la version publiée
Une `fix/` suit le chemin normal par `dev`. Si `dev` contient du travail non publiable, partir de `main`, fusionner dans `main`, puis reporter dans `dev`.
