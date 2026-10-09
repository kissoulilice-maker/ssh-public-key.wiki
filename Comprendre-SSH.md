
# Comprendre SSH

## 1. Qu'est-ce que SSH ?

SSH signifie Secure Shell. C'est un protocole qui permet d'établir une connexion sécurisée entre deux systèmes.

Dans ce projet, SSH permet à mon ordinateur de s'authentifier auprès de GitHub pour envoyer ou récupérer du code.

## 2. Les clés SSH

Une paire de clés SSH comprend deux clés complémentaires.

### Clé publique

Fichier : `id_ed25519.pub`

Elle peut être ajoutée aux paramètres SSH de GitHub.

### Clé privée

Fichier : `id_ed25519`

Elle reste sur mon ordinateur et doit être protégée. Je ne dois jamais la publier ni la transmettre.

## 3. L'algorithme Ed25519

Ed25519 est un algorithme cryptographique utilisé pour créer des clés SSH. Il est moderne, efficace et largement pris en charge.

## 4. Comment fonctionne l'authentification ?

1. Mon ordinateur demande une connexion à GitHub.
2. GitHub vérifie si la clé publique enregistrée correspond à la clé privée utilisée.
3. Si la vérification réussit, l'authentification est acceptée.

## 5. SSH et HTTPS

GitHub permet d'utiliser SSH ou HTTPS pour communiquer avec un dépôt.

Avec SSH, l'authentification utilise une clé SSH. Avec HTTPS, elle utilise généralement un mécanisme d'authentification adapté, par exemple un jeton.

## Conclusion

SSH permet d'authentifier mon ordinateur auprès de GitHub sans saisir le mot de passe de mon compte à chaque opération Git.
