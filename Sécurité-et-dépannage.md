
# Sécurité SSH et dépannage

## 1. Protéger la clé privée

La clé privée `id_ed25519` doit rester secrète.

Ne pas :
- la publier sur GitHub ;
- l'envoyer par e-mail ;
- la placer dans un dépôt ;
- la partager avec une autre personne.

La clé publique `id_ed25519.pub` peut être ajoutée aux paramètres SSH de GitHub.

## 2. Erreur : Permission denied (publickey)

Causes possibles :
- la clé publique n'est pas enregistrée sur le bon compte GitHub ;
- le client SSH utilise une autre clé ;
- la clé privée est inaccessible.

Vérifier la connexion :

```bash
ssh -T git@github.com
```

Afficher les fichiers de clés :

```bash
ls -la ~/.ssh
```

## 3. Erreur : No configured push destination

Cette erreur signifie qu'aucune destination distante n'est configurée pour l'envoi.

Vérifier :

```bash
git remote -v
```

Si nécessaire, ajouter l'adresse du dépôt :

```bash
git remote add origin git@github.com:UTILISATEUR/DEPOT.git
```

## 4. Mauvais dossier Git

Avant d'utiliser Git, vérifier :

```bash
pwd
git rev-parse --show-toplevel
git status
```

Le dossier racine affiché doit correspondre au projet voulu.

Ne pas initialiser un dépôt Git dans le dossier personnel Windows sans raison : cela pourrait exposer des fichiers personnels.

## 5. Phrase secrète demandée

La phrase secrète protège la clé privée. Sa demande n'indique pas nécessairement une erreur.

Un agent SSH peut aider à éviter de la saisir à chaque utilisation.

## 6. Que faire si la clé privée est exposée ?

Si la clé privée a été publiée ou transmise par erreur :

1. Supprimer son accès du compte GitHub concerné.
2. Générer une nouvelle paire de clés.
3. Ajouter la nouvelle clé publique à GitHub.
4. Vérifier que la nouvelle clé fonctionne.

## Conclusion

La sécurité repose sur la protection de la clé privée, la vérification du dépôt courant et une bonne gestion des fichiers suivis par Git.
