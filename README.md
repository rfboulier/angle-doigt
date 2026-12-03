# Site Angle Doigt

    npm install
    npm run dev                 # sur l'ordinateur : http://localhost:4321
    npm run dev -- --host       # aussi sur un téléphone du même Wi-Fi

## Où modifier quoi
- `src/layouts/Base.astro` : en-tête, pied de page, commun à toutes les pages
- `src/pages/` : une page par fichier, le nom du fichier donne l'adresse
- `src/styles/global.css` : couleurs et typographies

## Un fichier .astro
En haut, entre les `---`, du TypeScript exécuté à la construction du site.
En dessous, du HTML ; `{...}` affiche une valeur, comme `{{ }}` en Angular.

## À faire avant la mise en ligne
- Retirer la balise `noindex` dans `Base.astro`.
- Faire valider les textes par Serge Boulier.
