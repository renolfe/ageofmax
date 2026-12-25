# Age of Max

Jeu de stratégie en temps réel (RTS) dans le navigateur, inspiré des jeux de stratégie
des années 90 et du début des années 2000. Carte isométrique, brouillard de guerre,
minimap, IA, multijoueur direct entre navigateurs (sans serveur) et plus.

**Jouer : https://renolfe.github.io/ageofmax/**
(version de test : https://renolfe.github.io/ageofmax/test/)

*Browser real-time strategy game. Play it at the link above; multiplayer works directly
between browsers (WebRTC, copy-paste codes, no server). Best in Chrome.*

## Multijoueur

L'hôte clique sur « Créer une partie » et reçoit un **lien d'invitation** à envoyer à ses amis.
Chaque ami ouvre le lien : la connexion se fait toute seule. Un service public gratuit (PeerJS)
sert seulement à mettre les joueurs en relation ; la partie passe ensuite par une connexion
directe entre les navigateurs. Une connexion par codes (copier-coller) reste disponible en
mode « avancé ». Chrome est recommandé. Certains réseaux (entreprise, certains forfaits mobiles)
bloquent les connexions directes entre navigateurs.

## Contenu du dépôt

- `index.html` : le jeu (version publiée) ; `assets/` : images (WebP) et musique.
- `test/` : la version de test, publiée avant la version principale.
- `peerjs.min.js` : bibliothèque PeerJS (MIT) pour les liens d'invitation.

## Licence

Tous droits réservés, voir [LICENSE](LICENSE). Crédits : [CREDITS.md](CREDITS.md).
