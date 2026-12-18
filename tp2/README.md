# TP2

## Étape 1 : Prise en main de Jenkins

1. Parce que Jenkins doit faire tout seul ce qu'on faisait à la main au TP1 :
  - **Registry** : y publier les images qu'il construit. Sinon, elles restent sur VM-Jenkins et le cluster ne peut pas les récupérer.
  - **VM-K8s** : envoyer ses commandes de déploiement à Kubernetes.

2. C'est le chef d'orchestre. Il repère quand le code change, puis il lance automatiquement les étapes écrites dans le Jenkinsfile, dans l'ordre : récupérer le code, construire les images, les publier, déployer. 

## Étape 2 : Construire le pipeline CI

1.
  - Récupérer le code (le `git clone` / `git pull` qu'on faisait à la main).
  - Construire les 5 images Docker (les 5 `docker build`).
  - Lancer tout ça automatiquement à chaque nouveau commit, grâce au polling.

2. Le pipeline s'arrête à cette étape. Les étapes suivantes ne sont pas lancées, et le build est marqué en échec. Rien n'est publié ni déployé, donc l'ancienne version de l'application continue de tourner. Les images déjà construites avant l'erreur restent sur VM-Jenkins, mais elles ne sont pas utilisées.

3.
  1. Rendre Jenkins joignable depuis Internet : lui donner une IP flottante et ouvrir son port dans le groupe de sécurité.
  2. Dans Jenkins, indiquer l'adresse publique du serveur.
  3. Dans le job, retirer le polling et activer le webhook git.
  4. Sur GitHub, ajouter l'URL `http://<IP-publique-Jenkins>:8080/github-webhook/` pour l'événement *push*.
  5. Tester : pousser un commit et vérifier qu'un build démarre tout de suite.

## Étape 3 : Continuous Delivery / Deployment

1. Parce que toute action sur le cluster passe par cette API. Comme c'est maintenant Jenkins qui déploie, il doit pouvoir s'y connecter. C'est le rôle du fichier `jenkins-kubeconfig` : il contient l'adresse du cluster et un jeton. Ce jeton ne donne à Jenkins que les droits nécessaires (gérer les Deployments et les Services), rien de plus.

2.
  - **CI** : *Checkout*, *Build images* et *Push images*. On récupère le code, on vérifie qu'il se construit, et on range les images prêtes dans le Registry.
  - **CD** : *Deploy to Kubernetes*. On met la nouvelle version en ligne.

3.

| # | Étape | Outil |
|---|---|---|
| 1 | Le développeur pousse son code | Git |
| 2 | Le commit est stocké sur `main` | GitHub |
| 3 | Jenkins détecte le nouveau commit | Jenkins (polling SCM) |
| 4 | Jenkins clone le dépôt et lit le Jenkinsfile | Jenkins + Git |
| 5 | Construction des 5 images | Docker (`docker build`) |
| 6 | Publication des images | Docker (`docker push`) → Docker Registry |
| 7 | Envoi des fichiers de déploiement au cluster | kubectl + API Kubernetes |
| 8 | Kubernetes crée les nouveaux Pods | Controller Manager, Scheduler |
| 9 | Les workers téléchargent les images et lancent les conteneurs | kubelet + containerd |
| 10 | L'application est accessible aux utilisateurs | Service NodePort |
