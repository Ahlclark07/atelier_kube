# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Ahmal SEIDOU
**Groupe :** RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > `kubectl get nodes` affiche **3 nœuds** (tous `Ready`) : `k3d-lab-server-0` (`control-plane`, le nœud maître qui orchestre le cluster via l'API Server et planifie les pods) et deux workers `k3d-lab-agent-0` et `k3d-lab-agent-1` (qui exécutent concrètement les pods applicatifs).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` affiche **4 conteneurs Docker** : les 3 nœuds (`k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1` sur l'image `rancher/k3s`) plus `k3d-lab-serverlb` (`k3d-proxy`, le load balancer). Concrètement, dans k3d, un nœud Kubernetes est un conteneur Docker exécutant k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > `kubectl create deployment web --image=nginx` a créé **3 objets** en cascade : un **Deployment** (`deployment.apps/web`), qui gère un **ReplicaSet** (`replicaset.apps/web-...`), qui lui-même crée et maintient un **Pod** (`pod/web-...`). *(Le **Service** `service/web` a ensuite été ajouté par `kubectl expose`.)*
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Dès que le pod a été supprimé (`Terminating`), Kubernetes en a immédiatement recréé un **nouveau** (avec un nouveau suffixe aléatoire) qui est passé en `Running`. C'est la **boucle de réconciliation** (auto-réparation) : le Deployment / ReplicaSet compare en permanence l'état réel (0 pod) à l'état désiré (1 réplica) et corrige l'écart automatiquement.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > **Non**, le message a disparu et la page par défaut *Welcome to nginx!* est revenue. Le système de fichiers d'un conteneur est **éphémère** : lorsque le ReplicaSet recrée un nouveau pod, il repart de l'image `nginx` d'origine, sans les modifications faites à la main dans l'ancien conteneur.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Même lorsqu'on cible `svc/web`, `kubectl port-forward` choisit **un pod précis** derrière le Service et s'y attache directement. Quand ce pod est supprimé, la connexion est rompue et le tunnel meurt (d'où la nécessité de le relancer ou d'utiliser un Ingress en production).

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` est **impératif** : il crée une ressource une fois et échoue si elle existe déjà. `kubectl apply` est **déclaratif** et **idempotent** : il crée la ressource si elle n'existe pas ou la met à jour pour faire converger le cluster vers l'état décrit dans le fichier YAML.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` indique au Service quels pods doivent recevoir le trafic réseau en faisant correspondre leurs **labels** (ici `app: site`). S'il ne correspond à aucun pod, le Service n'a aucun *endpoint* (`kubectl get endpoints site` est vide) et les requêtes vers le Service échouent (timeout / connexion refusée).

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   Les 3 réplicas sont répartis équitablement sur les 3 nœuds du cluster (`k3d-lab-server-0`, `k3d-lab-agent-0` et `k3d-lab-agent-1`) :
   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP           NODE               NOMINATED NODE   READINESS GATES
   site-54dbc4f754-4jp7b   1/1     Running   0          36s   10.42.0.12   k3d-lab-server-0   <none>           <none>
   site-54dbc4f754-8b9bz   1/1     Running   0          46s   10.42.1.8    k3d-lab-agent-1    <none>           <none>
   site-54dbc4f754-pnxsl   1/1     Running   0          39s   10.42.2.8    k3d-lab-agent-0    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le nouveau pod est passé en statut **`ErrImagePull`** (puis **`ImagePullBackOff`**). La commande **`kubectl describe pod -l app=site`** (section *Events* en bas) a donné la cause exacte : l'image `nginx:9.99` est introuvable dans le registre Docker Hub.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > **Oui**, le site est resté 100 % accessible sans aucune coupure. Lors d'un *rolling update*, Kubernetes crée d'abord un nouveau pod et attend qu'il soit prêt (`Ready`) avant de supprimer un ancien pod. Comme le pod `nginx:9.99` ne démarre pas, le déploiement se bloque et les 3 anciens pods sains (`nginx:1.28`) continuent de recevoir le trafic du Service.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://cautious-zebra-5xx67w5qprvf7q66-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > **Oui**, `kubectl get deploy mario` retrouve exactement le même Deployment. Portainer et `kubectl` ne sont que deux clients différents qui parlent au même composant central du *control plane* : l'**API Server** de Kubernetes (`kube-apiserver`).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > - **Bonus A (Ingress)** : `k8s/bonus/ingress.yaml` configuré avec Traefik pour exposer `svc/site:80` sur le port `8081`. Contrairement au `port-forward`, l'accès survit aux suppressions de pods.
    > - **Bonus B (Probes & ressources)** : ajout d'une `readinessProbe` HTTP sur `/` (port 80) ainsi que de `resources.requests` (`50m` CPU / `32Mi` RAM) et `resources.limits` (`100m` CPU / `64Mi` RAM) dans `k8s/site/deployment.yaml`.

---

**Score `./scripts/check.sh` :** **18 / 18**

### Capture d'écran

![Capture d'écran](Capture%20d%27%C3%A9cran%202026-12-07%20143536.png)
