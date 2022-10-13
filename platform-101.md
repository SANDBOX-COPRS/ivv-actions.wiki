# Petit tuto plateforme

## Se connecter en ssh à la plateforme

### Pré-requis

- safescale v22.06.0 est installé
- safescaled est lancé

Facultatif dans le cas d'une connexion uniquement via safescale :
- un compte utilisateur a été créé sur keycloak

### Se connecter via safescale

- Dans un terminal, taper la commande :
```bash
$ safescale ssh connect gw-<cluster-name>`
```

### Se connecter avec des identifiants keycloak

- Récupérer l'adresse ip de la plateforme en utilisant la commande : 
```bash
$ safescale cluster inspect <cluster-name> | jq -r '."result"."primary_public_ip"'
```
- Se connecter à cette adresse ip avec les identifiants keycloak : 
```bash
$ ssh <username>@<cluster-ip>`
```

**Attention** : par défaut, les utilisateurs n'ont pas de kubeconfig. Il faut le récupérer dans le home safescale `/home/safescale/.kube/config` avec un compte root.

## Utiliser kubectl depuis l'extérieur de la plateforme

- Suivre la documentation : https://github.com/COPRS/infrastructure/blob/release/0.10.0/docs/user_manuals/how-to/Remote%20kubectl.md

## Principaux services exposés

|    Nom du service   |                     URL                    |         Ressources disponibles via l'IHM            |       Authentification       |
|---------------------|--------------------------------------------|-----------------------------------------------------|------------------------------|
|       grafana       |    https://monitoring.\<domain-name\>/     |             Dashboards de monitoring                |           keycloak           |
|        scdf         |    https://processing.\<domain-name\>/     |              Chaînes de processing                  |           keycloak           |
|   user-web-client   |  https://processing.\<domain-name\>/uwc/   |                 User Web Client                     |           keycloak           |
|       graylog       |     https://security.\<domain-name\>/      |       Dashboards et autres ressources graylog       |           keycloak           |
| kibana - processing | https://processing.\<domain-name\>/kibana/ | Traces de processing et autres topics elasticsearch |           keycloak           |
|      keycloak       |        https://iam.\<domain-name\>/        |             Gestion des utilisateurs                | keycloak (profil superadmin) |
| kibana - security   |  https://security.\<domain-name\>/kibana/  |      Topics du cluster elasticsearch security       |           keycloak           |
