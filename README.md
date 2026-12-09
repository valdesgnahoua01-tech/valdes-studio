# valdes-studio

Marketplace de plugins Claude pour créer des sites 3D, des vidéos et des animations.

## Installation (Claude Code)

```
/plugin marketplace add valdesgnahoua01-tech/valdes-studio
/plugin install web3d@valdes-studio
/plugin install video-maker@valdes-studio
/plugin install gsap-skills@valdes-studio
```

## Plugins

| Plugin | Contenu | Origine |
|---|---|---|
| `web3d` | Commande `/new-3d-site`, gabarit landing 3D, 13 skills Three.js, MCP Playwright + Context7 | CloudAI-X (MIT), Microsoft, Upstash |
| `video-maker` | Skills vidéo Remotion : video-producer, gsap-animation, spring-animation, react-animation | notedit (MIT) |
| `gsap-skills` | Skills officiels GSAP (référence directe, non copiés) | GreenSock (MIT) |

## À installer en plus (officiels Anthropic)

```
/plugin install frontend-design@claude-plugins-official
/plugin install feature-dev@claude-plugins-official
```

## Recommandé : Impeccable (design d'interfaces)

Plugin de Paul Bakaus, licence Apache-2.0 : 24 commandes pour critiquer, auditer et améliorer le design des pages (`/impeccable critique`, `polish`, `bolder`, `audit`…). À installer depuis son propre marketplace :

```
/plugin marketplace add pbakaus/impeccable
/plugin install impeccable@impeccable
```

Note : ses hooks lancent un petit programme à chaque modification de fichier ; au premier lancement, il le télécharge depuis les releases GitHub du projet (vérifié par somme de contrôle).

## Skills Remotion officiels

Le dépôt `remotion-dev/skills` n'a pas de fichier de licence : il n'est pas copié ici. Installation directe :

```
npx skills add remotion-dev/skills
```

Remotion lui-même demande une licence payante pour certaines entreprises : https://www.remotion.dev/docs/license

## Sécurité

Chaque skill tiers a été lu avant ajout. Détails et licences dans `THIRD_PARTY/` de chaque plugin.

## Gabarits 3D

| Gabarit | Contenu |
|---|---|
| `plugins/web3d/templates/landing/` | Base simple : objet 3D, souris, scroll |
| `plugins/web3d/templates/orb/` | Démo avancée : sphère shader (bruit 3D), bloom, particules, GSAP ScrollTrigger, mobile |

Ouvrir le `index.html` d'un gabarit dans un navigateur.
