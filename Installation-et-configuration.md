
# Installation et configuration SSH sous Windows

## 1. Environnement utilisé

- Windows
- Git Bash
- OpenSSH
- Git et GitHub

## 2. Vérifier que SSH est installé

Dans Git Bash ou PowerShell, exécuter :

```bash
ssh -V
```

Cette commande affiche la version du client SSH.

## 3. Générer une paire de clés

Pour créer une nouvelle paire de clés Ed25519 :

```bash
ssh-keygen -t ed25519 -C "mon-adresse-email"
```

Remplacer l'adresse d'exemple par son adresse e-mail.

Suivre les instructions du terminal et définir une phrase secrète pour protéger la clé privée.

Attention : si une clé existe déjà, ne pas l'écraser sans vérifier son contenu et son utilisation.

## 4. Emplacement des clés

Sous Windows, les clés se trouvent généralement dans :

```text
C:\Users\MonUtilisateur\.ssh\
```

Les fichiers habituels sont :

- `id_ed25519` : clé privée.
- `id_ed25519.pub` : clé publique.

## 5. Afficher la clé publique

Dans Git Bash :

```bash
cat ~/.ssh/id_ed25519.pub
```

Seule la clé publique doit être copiée dans les paramètres GitHub.

## Conclusion

La paire de clés permet de mettre en place l'authentification SSH. La clé privée doit rester protégée.
