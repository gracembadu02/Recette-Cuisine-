# Recettes de cuisine 

## Description
Ce sricpt permet d'apprendre les bases du commande git, leur fonctionnement.
Il est utilisé pour une personne pour un débutant en linux et git 

## Installation
1. Configurer git si c'est pour une toute prémière fois avec:
```bash
sudo apt install git
```
2. Configurer son identité avant de faire son premier `commit`

Si le dossier est à distance cad sur une plateforme en ligne, lancez:
```bash
git config --global user.email "Vous@exemple.com"
git config --global user.name "Votre Nom"
```
Si le dossier est un dossier local:
```bash
git config  user.email "Vous@exemple.com"
git config  user.name "Votre Nom"
```
## Explication

#### 2)Premiére recette 
-J'observe que le fichier poutine.txt est en rouge et que c'était un fichier non suivi et que pour cela soit suivit je dois faire **add** , et on me demande de faire un add

- Pour faire ce commit, j'ai utilisé un feat car j'ai ajouté une nouvelle fonctionnalité de **faireUnePoutine**


### Etape 5:  : Oups, une erreur!
Avant de faire le commit: git commit -m "feat:Changer le temps de préparation"

Fais ton commit: git commit -m "fix: Corriger le temps de préparation"


### Étape 6 : Organisation
Ajoute et commit ce nouveau fichier: git commit -m "feat: Ajout de la recette"

### Étape 7 : Voyage dans le temps

Je pense donc je suis présent, c'est pour cela
