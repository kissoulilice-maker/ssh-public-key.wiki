
# Configuration de SSH avec GitHub

## 1. Ajouter la clé publique

1. Se connecter à GitHub.
2. Ouvrir Settings.
3. Sélectionner SSH and GPG keys.
4. Cliquer sur New SSH key.
5. Donner un titre à la clé.
6. Choisir le type de clé adapté à l'authentification.
7. Coller le contenu du fichier `id_ed25519.pub`.
8. Enregistrer la clé.

Ne jamais coller la clé privée dans GitHub.

## 2. Tester l'authentification

Dans Git Bash :

```bash
ssh -T git@github.com
```

Si l'authentification fonctionne, GitHub affiche un message indiquant que l'utilisateur a été authentifié.

Le message précisant que GitHub ne fournit pas d'accès shell est normal.

## 3. Configurer l'adresse SSH du dépôt

Dans le dossier du projet :

```bash
git remote -v
```

Pour ajouter une adresse distante si le dépôt n'en possède pas :

```bash
git remote add origin git@github.com:UTILISATEUR/DEPOT.git
```

Remplacer `UTILISATEUR` et `DEPOT` par les bonnes valeurs.

Pour modifier l'adresse d'un dépôt distant existant :

```bash
git remote set-url origin git@github.com:UTILISATEUR/DEPOT.git
```

## 4. Envoyer le code

```bash
git add .
git commit -m "Mise à jour du projet"
git push
```

Ces commandes doivent être exécutées depuis le dossier du projet, jamais depuis le dossier personnel Windows.

## Conclusion

La clé publique enregistrée sur GitHub permet à mon ordinateur de s'authentifier avec sa clé privée lors des opérations Git.
