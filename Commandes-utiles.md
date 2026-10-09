
# Commandes utiles pour SSH et Git

## Commandes SSH

Afficher la version du client :

```bash
ssh -V
```

Tester GitHub :

```bash
ssh -T git@github.com
```

Afficher la clé publique :

```bash
cat ~/.ssh/id_ed25519.pub
```

Lister les fichiers SSH :

```bash
ls -la ~/.ssh
```

## Commandes Git

Afficher le dossier du dépôt :

```bash
pwd
```

Vérifier l'état des fichiers :

```bash
git status
```

Afficher les dépôts distants :

```bash
git remote -v
```

Afficher le dernier commit :

```bash
git log -1 --oneline
```

Ajouter un fichier :

```bash
git add nom-du-fichier
```

Créer un commit :

```bash
git commit -m "Description de la modification"
```

Envoyer les commits :

```bash
git push
```

Récupérer les changements distants :

```bash
git pull
```

## Bonnes pratiques

- Vérifier le dossier courant avec `pwd`.
- Lire `git status` avant de créer un commit.
- Ne pas utiliser `git add .` depuis son dossier personnel.
- Ne jamais ajouter la clé privée au dépôt.
- Vérifier l'adresse du dépôt avec `git remote -v`.
