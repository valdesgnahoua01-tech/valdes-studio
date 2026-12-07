---
name: web3d-site
description: Crée un site web 3D dynamique (Three.js, animations au scroll, effets visuels). À utiliser quand l'utilisateur veut un site 3D, une landing page animée, un portfolio immersif ou un effet 3D sur une page.
---

# Site 3D dynamique

## Méthode

1. Demander en une question : le sujet du site, l'ambiance (sombre, lumineux, futuriste, luxe) et la couleur principale. Si l'utilisateur ne précise pas, choisir et l'annoncer.
2. Partir d'un gabarit de ce plugin (copier, ne pas modifier l'original) :
   - `templates/landing/index.html` : base simple et légère ;
   - `templates/orb/index.html` : version avancée (shader, bloom, GSAP ScrollTrigger).
3. Adapter : textes, couleurs (variables CSS en haut), forme 3D (voir la fonction `createHero`), sections.
4. Tester dans un navigateur : le canvas doit s'afficher, l'objet doit réagir à la souris et au scroll, aucune erreur dans la console.
5. Livrer un seul fichier `index.html` autonome, plus un court message expliquant comment l'ouvrir ou le publier.

## Règles techniques

- Three.js chargé via importmap depuis un CDN (`cdn.jsdelivr.net`), pas de build nécessaire.
- Rendu : `devicePixelRatio` limité à 2, `antialias` activé, redimensionnement géré.
- Animation : `requestAnimationFrame`, mouvement lié au scroll (progression 0 à 1) et à la souris (parallaxe).
- Respecter `prefers-reduced-motion` : réduire ou couper les animations.
- Mobile : texte lisible, canvas en `position: fixed` derrière le contenu, pas de dépendance au survol.
- Pas de ressource externe lourde sans demande (modèles .glb, vidéos).

## Idées d'effets

- Particules (champ d'étoiles) qui bougent avec la souris
- Objet qui se transforme d'une section à l'autre (rotation, échelle, couleur)
- Matériaux : `MeshStandardMaterial` avec métal et rugosité, ou `MeshNormalMaterial` pour un rendu rapide et coloré
- Fond en dégradé animé derrière le canvas transparent
