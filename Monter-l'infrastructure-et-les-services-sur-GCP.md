# Monter l'infrastructure
## Installer le SDK GCP
Dans un premier temps, il faut pouvoir utiliser les commandes GCP grâce au SDK. Pour cela, l'installer selon votre système d'exploitation sur ce lien : 

[Installer le SDK GCP](https://cloud.google.com/sdk/docs/install)

## Se connecter à GCP
Il faut ensuite se connecter à votre espace sur Google Cloud Platform. Pour cela, dans votre espace faire la commande :

`gcloud init`

Un lien apparaîtra qu'il faudra copier sur notre navigateur web pour s'authentifier, et sélectionner le projet.


## Monter le cluster grâce à Terraform

Pour monter l'infrastructure, donc le Cluster GKE avec 3 noeuds, 1 vpc et 1 subnet, on apply le gke.tf : 

`cd terraform/provision-gke-cluster`

`terraform apply`


Après quelques minutes, l'infrastructure est monté et prête à accueillir les services.

Pour entrer dans l'environnement fraichement créé, on exécute la commande suivante : 

`gcloud container clusters get-credentials implicaction-gke --zone europe-west1-c --project practical-bebop-360908`

On pourra maintenant construire nos services grâce au Helm du prochain chapitre


# Déployer les services avec Helm
## Installer Helm
### Sur Windows
**Prérequis : [Chocolatey](https://chocolatey.org/install) installé**

Lancer la commande suivante : 

`choco install kubernetes-helm`

### Sur Linux
Lancer le script suivant : 

`curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3`

`chmod 700 get_helm.sh`

`./get_helm.sh`

## Créer les services
### Sur Windows
`cd Deployment`

`helm install implicaction -f .\implicaction\values.implicaction.yaml implicaction`

### Sur Linux
`cd Deployment`

`helm install implicaction -f /implicaction/values.implicaction.yaml implicaction`



## Vérifier le bon fonctionnement des services
Avec la commande `kubectl get pods` , on va pouvoir vérifier si les services sont bien montés et fonctionnels.

![image](https://user-images.githubusercontent.com/72068303/189753873-519207f6-3ae1-4ae5-9b34-e0811e941988.png)
