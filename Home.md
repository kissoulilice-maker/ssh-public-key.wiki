
# Wiki — Projet SSH et GitHub

## Présentation

Ce Wiki documente la mise en place d'une authentification SSH entre un ordinateur Windows et GitHub.

Le projet a été réalisé dans le cadre de la formation CIEL (Cybersécurité, Informatique et réseaux, Électronique).

## Objectifs pédagogiques

- Comprendre le fonctionnement du protocole SSH.
- Découvrir le client OpenSSH sous Windows.
- Générer une paire de clés SSH avec Ed25519.
- Configurer une clé publique sur GitHub.
- Tester une connexion SSH.
- Utiliser Git pour envoyer du code vers un dépôt distant.
- Appliquer les bonnes pratiques de sécurité.

## Environnement technique

- Système d'exploitation : Windows
- Terminal : Git Bash
- Client SSH : OpenSSH
- Gestion de versions : Git
- Hébergement du code : GitHub

## Fonctionnement général

1. Générer une paire de clés SSH sur l'ordinateur.
2. Enregistrer la clé publique dans les paramètres GitHub.
3. Conserver la clé privée sur l'ordinateur.
4. Tester l'authentification avec SSH.
5. Utiliser Git pour communiquer avec le dépôt distant.

## Règle de sécurité essentielle

La clé publique peut être partagée. La clé privée doit rester secrète et ne doit jamais être publiée dans le dépôt GitHub.

## Pages du Wiki

- Comprendre SSH
- Installation et configuration
- Configuration de GitHub
- Commandes utiles
- Sécurité et dépannage
