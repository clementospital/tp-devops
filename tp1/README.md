# TP1

## Étape 1 : Mettre en place l'infrastructure

1. VM-K8s est le master du cluster. C'est elle qui prend les décisions : sur quel worker mettre un Pod, combien de Pods lancer, quoi relancer si quelque chose tombe. Les workers (VM-1 à 5), eux, ne décident rien : ils font juste tourner les conteneurs que le master leur donne. En plus, VM-K8s a l'IP flottante et nous sert de rebond SSH pour accéder aux workers.

2. Pour séparer les rôles. Le Registry sert juste à stocker les images, et il est utilisé par tout le cluster. Le master, c'est le cerveau du cluster. Si on les sépare, une panne ou une surcharge de l'un ne touche pas l'autre, et on peut donner à chacun la taille de VM qui lui convient (medium pour le master, tiny pour le Registry).

3.
    - Il désactive le swap : sinon Kubernetes (le kubelet) refuse de démarrer.
    - Il active des modules réseau et le routage IP, pour que les Pods puissent communiquer entre les machines.
    - Il installe containerd, le moteur qui fait tourner les conteneurs.
    - Il installe kubelet, kubeadm et kubectl : l'agent du nœud, l'outil d'installation et la ligne de commande.
    - Il lance `kubeadm init`, qui crée le "cerveau" du cluster et réserve une plage d'adresses IP pour les Pods.
    - Il copie la config d'admin dans `~/.kube/config`, ce qui permet d'utiliser `kubectl`.
    - Il affiche la commande `kubeadm join`, que les workers utilisent pour rejoindre le cluster.

## Étape 2 : Déployer un premier microservice

1. Le Deployment décrit ce qu'on veut avoir (quelle image, combien de Pods), et il s'assure que ça reste vrai dans le temps. Si un Pod meurt, il en recrée un. Il permet aussi d'avoir plusieurs copies et de faire des mises à jour. Un Pod tout seul, personne ne le surveille : s'il tombe, il ne revient pas.

2.
  - **Image** : le modèle figé (le code et ses dépendances), stocké dans le Registry.
  - **Pod** : une instance qui tourne, lancée à partir de l'image.
  - **Deployment** : la règle qui dit "garde X Pods de telle image".

Le lien : le Deployment crée les Pods, et chaque Pod lance un conteneur à partir de l'image indiquée dans le champ `image`.

3. Kubernetes compare en permanence ce qu'on a demandé (l'état désiré) avec ce qui tourne vraiment (l'état observé). S'il voit une différence, il corrige. Par exemple : on veut 1 Pod, il y en a 0, donc il en recrée un. C'est le **Controller Manager**, sur le master, qui s'en charge.

## Étape 3 : Exposer le microservice

1. Parce que l'IP d'un Pod change à chaque fois qu'il est recréé. En plus, c'est une adresse interne au cluster, qu'on ne peut pas joindre depuis l'extérieur. Et avec plusieurs Pods, on aurait plusieurs IP : on ne saurait pas laquelle donner. 

2. Grâce aux labels. Le Deployment met le label sur ses Pods, et le Service a un `selector` avec ce même label. Kubernetes relie donc au Service tous les Pods qui portent ce label.

3.
  - **NodePort** : le port ouvert sur les VM, pour accéder au service depuis l'extérieur du cluster.
  - **Port exposé** : le port du Service à l'intérieur du cluster.
  - **Port cible** : le port sur lequel l'application écoute vraiment dans le conteneur.

Le chemin d'une requête : NodePort → port du Service → port du conteneur.

## Étape 4 : Déployer l'application Calculator

1. calc-service est le seul que les utilisateurs doivent pouvoir joindre depuis l'extérieur, donc il lui faut un NodePort. Les 4 autres ne sont appelés que par calc-service, à l'intérieur du cluster : un ClusterIP suffit.

2. Grâce au DNS interne du cluster. Chaque Service a un nom et une adresse fixe. Le frontend appelle simplement `http://calculator-sum:50001`. Le DNS du cluster (CoreDNS) traduit ce nom en adresse du Service, puis Kubernetes redirige la requête vers un des Pods.

3. Parce que les Pods sont temporaires et que leur IP change dès qu'ils sont recréés. La config deviendrait fausse sans prévenir, et il faudrait la modifier puis redéployer à chaque fois. On perdrait aussi la répartition de charge entre plusieurs Pods. Avec Kubernetes, on indique quoi contacter (un Service), pas où il se trouve.
