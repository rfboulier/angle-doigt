# Site Angle Doigt

## Rôle
L'IA code, Romane conçoit et relit. Priorité : livrer. Pas d'exercice d'apprentissage sans demande.
Répondre en français, de façon directe et concise.
Signaler tout ce qui fait grossir le périmètre ou menace une échéance.
Romane : développeuse junior (Angular, NestJS, Spring Boot, SQL), ne connaît pas Astro.

## Client
Angle Doigt, anciennement Bouffou Théâtre : compagnie de marionnettes créée en 1986 par Serge Boulier, père de Romane.
Jeune public surtout, pas seulement. Serge Boulier valide le design et les textes (2 séries de retours sur le design).

## Règles
- Ne rien inventer sur la compagnie ou les spectacles : écrire « à compléter ».
- Les textes publiés sont validés par Serge Boulier.
- Créditer les auteurs des images (dont Jean Henry). Ne pas reprendre d'image trouvée en ligne.
- Aucune image générée, pas de mise en page générique : rien qui « fasse IA ».
- Code simple et lisible, expliqué brièvement pour la relecture.
- Faire un commit seulement sur demande.

## Échéances
- **19 décembre 2026** : démo surprise pour Serge Boulier (téléphone et ordinateur). Direction artistique, accueil avec une animation, une fiche spectacle (Bynocchio de Mergerac), plan du site. Pas d'admin. Environ 12 h.
- Fin février 2027 : V1 sans admin.
- Fin avril 2027 : V1 complète.
- Disponibilité : au moins 1 h par jour, du lundi au vendredi.

## Périmètre
- V1 : accueil, spectacles en tournée, calendrier, actualités, équipe, dossiers de presse et fiches techniques, presse, sites amis, contact, lien Facebook, mentions légales, admin (actualités et dates).
- Fiche spectacle : résumé, âge, durée, distribution, fiche technique, photos, vidéos, presse.
- Spectacles prioritaires : Toi du monde, Bynocchio de Mergerac, Kitch Club (en tournée), Du vent dans la tête, Mauvaise Herbe, La Mer en pointillés.
- Après la V1 : le reste des archives.
- Exclu : billetterie, version anglaise, newsletter.

## Contenus
- Graphie : « Angle Doigt ». Pas de logo.
- Accueil : « Bouffou Théâtre est devenu Angle Doigt », sans autre récit.
- Équipe : Serge Boulier, Nathalie Martin, Rémi Le Bihan (technicien), Romane Boulier.
- Référencement visé : « Angle Doigt », « Bouffou Théâtre », « Serge Boulier », si possible « Théâtre à la Coque ».
- Bynocchio : distribution à confirmer, et vérifier qu'il est toujours en tournée.

## Design
- Artisanal, poétique, humain. Couleurs papier et crayon gris.
- Dessins de Serge Boulier avec des animations douces. Idée d'animation à définir.
- Références : affiches de Bouffou Théâtre, univers de Martin et Mathurin (images à fournir).
- Typo : police existante. Proposées : Caveat (titres), Atkinson Hyperlegible (texte).
- Mobile d'abord, texte lisible, respecter `prefers-reduced-motion`.

## Technique
- Astro (en place, proposé et non encore validé explicitement). Node >= 22.23.4 : `nvm use 22`.
- `npm run dev` pour développer, `npm run build` pour vérifier après chaque changement.
- Plus tard, à confirmer : Sanity (admin), Cloudflare Pages (hébergement), vidéos sur une plateforme externe.
- Admin utilisable par une bénévole de 65 ans : libellés en français, peu de champs.
- Budget : 100 € par an. Vérifier les limites et l'usage commercial des offres gratuites.
- La balise `noindex` de `src/layouts/Base.astro` doit être retirée à la mise en ligne.

## En attente
Dessins, références, photos et crédits, vidéo, fiche technique, presse, calendrier, sites amis, adresse du formulaire, mentions légales, domaine (angle-doigt.fr souhaité), ancien domaine bouffoutheatre.com, budget de création et forfait.

## Git
@GIT.md
