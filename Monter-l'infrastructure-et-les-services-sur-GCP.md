# Installer le SDK GCP
Dans un premier temps, il faut pouvoir utiliser les commandes GCP grâce au SDK. Pour cela, l'installer selon votre système d'exploitation sur ce lien : 

[Installer le SDK GCP](https://cloud.google.com/sdk/docs/install)

# Se connecter à GCP
Il faut ensuite se connecter à votre espace sur Google Cloud Platform. Pour cela, dans votre espace faire la commande :

`gcloud init`

Un lien apparaîtra qu'il faudra copier sur notre navigateur web pour s'authentifier, et sélectionner le projet.


# Terraform

Pour monter l'infrastructure, donc le Cluster GKE avec 3 noeuds, 1 vpc et un subnet, on apply le gke.tf : 

`cd terraform/provision-gke-cluster`

`terraform apply`


Après quelques minutes, l'infrastructure est monté et prête à accueillir les services.

Pour entrer dans l'environnement fraichement créé, on exécute la commande suivante : 

`gcloud container clusters get-credentials implicaction-gke --zone europe-west1-c --project practical-bebop-360908`

On pourra maintenant construire nos services grâce au Helm du prochain chapitre