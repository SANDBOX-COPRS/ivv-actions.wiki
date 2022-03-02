# Squash TM
Test et bonnes pratiques
## Base
La base de tests est créée à partir des fonctions du système et des exigences.
Le but étant que toutes les exigences soit couvertes à 100% dans un ou plusieurs tests.

Pour chaque exigence on analyse:
- le sujet => quel composant ?
- la fonction => qu'est-ce que ça fait ?
- la faisabilité => comment on peut prouver que le système fait bien ce que l'exigence demande ?
- le périmètre => est-ce que c'est testable dès maintenant? Est-ce que ce sera développé plus tard ?
- la couverture => est-ce que l'exigence est bien testée à 100% ?
  - si non
    - est-ce que c'est parce qu'une autre équipe doit la couvrir ? si oui alors on précise en commentaire de l'exigence ce qu'on couvre et on indique les équipes dans le "In charge"
    - est-ce que c'est qu'une partie sera testée plus tard (pas encore développée) ? Là plusieurs choix s'offre à nous, le test contient tous les pas qui testerons l'exigence et certain pas de test auront le status "Non testable" avec l'explication ou alors c'est une couverture multiple (plusieurs tests) et alors on aura le test de la fonction non livrée qui sera hors du périmètre...

**A retenir:** le champ commentaire est essentiel en interne à l'équipe IVV, c'est là qu'on notera toutes les analyses et c'est essentiel pour ne pas perdre d'informations ou répéter plusieurs fois les mêmes analyses.


## Ecrire
Pour écrire un test il faut:
- tout d'abord regarder la description pour connaitre le sujet à couvrir (attention cela peut être une partie seulement d'une fonction/d'une exigence),
- ensuite regarder les commentaires des exigences liées au test, c'est là que vous trouverez les conseils/analyses/manières de tester/périmètre...

## Exécuter
Pour exécuter un test on doit:
- préparer la liste des bugs associés quelque soit leur statut
- dérouler le test et vérifier que les bugs sont clos ou non => on peut rouvrir un bug clos s'il est de nouveau là, on peut créer un nouveau si nécessaire
- **Attention**:
  - un pas avec un bug est forcément Failed
  - un pas Failed trace forcément un bug
  - un pas Partiellement OK signifie qu'une partie du pas de test n'est pas exécutable (hors périmètre)
  - un pas Non testable concerne une fonction hors périmètre
  - un pas Bloqué ?? trace un bug qui bloque le test

# Cluster
**Prérequis:**
***
* Le cluster est déjà installé,
* On a un Unix qui tourne,
* On souhaite exécuter une campagne de test.

## Préparer sa machine Unix
Installer les prérequis préconisés par le manuel Infrastructure: https://github.com/SANDBOX-COPRS/ivv-actions/wiki/Infrastructure-deployment-manual#integrators-system-requirements-machine-named-as-bastion-in-project-readme
### SafeScale
On peut récupérer les binaires déjà compilés en téléchargeant la dernière version:
https://github.com/CS-SI/SafeScale/releases/download/v21.11.0/safescale-v21.11.0-linux-amd64.tar.gz

* Placer le zip dans /home
* Puis dézipper: `tar -xvzf safescale-v21.11.0-linux-amd64.tar.gz`
* Supprimer le zip: rm safescale-v21.11.0-linux-amd64.tar.gz
* Déplacer les binaires: `sudo mv safescale* /usr/local/bin/`

Pour exécuter les tests SafeScale suffit.

## Se connecter au cluster


* Créer le dossier puis le fichier: `.safescale/tenants.yaml`
  il s'agit des informations de connexion au tenant cloud où se trouve la plateforme ivv (cf chapitre suivant tenants.yaml)


## Se connecter au cluster
* Lancer le binaired safescaled: `/usr/local/bin/safescaled`
* Dans un autre terminal utiliser le client safescale, pour se connecter : `safescale ssh connect gw-ivv-cluster`

## Utiliser les mocks
https://github.com/COPRS/production-common/tree/0.3.0-rc11/rs-testing
Les mocks sont disponibles dans le répertoire production-common.
Pour les installer, suivre le README du rs-testing.


## Utiliser les accès ESA (au lieu des mocks)


# VCD
## Présentation
Le fichier VCD est un résumé 

## Compléter
### Réception d'un nouveau SRD (nouvelle version)
### Démarrage d'un nouveau sprint
### Livraison d'un VCD

## Vérifier

## Outils

## Sécuriser

