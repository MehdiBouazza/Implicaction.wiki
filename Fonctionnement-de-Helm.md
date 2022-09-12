Helm offre la possibilité d'installer des applications avec une seule commande. Un chart (compilation de package) peut contenir d'autres charts en tant que dépendances. Par conséquent, il est possible de déployer une pile entière avec Helm. il s'utilise comme docker-compose mais pour Kubernetes.  

Un chart comprend des modèles pour diverses ressources Kubernetes afin de former une application complète.  

Helm rend le déploiement hautement configurable, par conséquent, il a été mis à disposition 2 différents déploiements (sous forme de .cmd dans [le dossier Deployment](https://github.com/MehdiBouazza/Implicaction/tree/main/Deployment/implicaction)).  

**Donc nous pouvons donc avoir un environnement de dev:**  
![image](https://user-images.githubusercontent.com/72068336/189758585-b0dc645c-b5a3-4fc4-b3b7-1a8c56425be6.png)  

**Et un de Production:**  
![image](https://user-images.githubusercontent.com/72068336/189759009-0d2d91ea-5a99-47b7-affa-fdd6f090c700.png)