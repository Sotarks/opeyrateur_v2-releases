# L'Opeyrateur — Releases

Ce dépôt n'héberge **aucun code source**. Il ne sert qu'à distribuer les
installateurs signés de [L'Opeyrateur](https://github.com/Sotarks/opeyrateur_v2)
(dépôt privé) et le manifeste de mise à jour (`latest.json`) que l'application
interroge automatiquement pour proposer ses mises à jour.

Chaque installateur est signé (clé Ed25519) : l'application refuse toute
mise à jour dont la signature ne correspond pas à la clé publique embarquée
au build. Publier une release ici sans la clé privée correspondante est
donc sans effet — les utilisateurs de l'app ne l'installeront jamais.
