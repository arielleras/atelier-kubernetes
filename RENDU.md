# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** RASOLOARIMANANA Malalasoa
**Groupe :** ING2-RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Il y a 3 nœuds affichés : k3d-lab-server-0 qui a pour rôle le control-plane ; k3d-lab-agent-0 et k3d-lab-agent-1 qui sont 2 workers et ont pour rôle d'éxecuter les applications (none).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > Il affiche des conteneurs docker qui ont les mêmes noms que les noeuds, et affiche un conteneur supplémentaire qui lie le port vers le cluster.
   > Dans k3d, un noeud est un conteneur docker qui exécute Kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Il y a 3 objets qui ont été créés : un pod, un deployment (web) et un replicaset.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod actuel est passé en Completed et un nouveau pod a été créé car quand le pod est supprimé, le Replicaset (créé par DEployement) recrée un pod dans Kubernetes.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, la page ne se recharge pas car le message avait été écrit dans le système du conteneur de l'ancien pod. Les conteneurs sont éphémères donc quand le pod est supprimé, ses données disparaissent avec lui.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Parce qu'il crée un tunnel attaché au pod créé au moment du lancement donc lorsqu'il a été supprimé, le tunnel s'est lié à un pod qui n'existe plus et la connexion a été coupée.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > Create permet de créer un objet mais échoue s'il existe déjà tandis que apply crée l'objet s'il n'existe pas et le met à jour s'il existe déjà.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il sert à choisir les pods vers lesquels le service envoie le trafic et s'il ne correspond à aucun pod, l'application ne marche pas.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   site-5cc664db9c-plz8w   1/1     Running             0          8s    10.42.1.6   k3d-lab-server-0   <none>           <none>
   site-75775484b-vwghh    1/1     Terminating         0          80s   10.42.1.5   k3d-lab-server-0   <none>           <none>
   site-75775484b-vwghh    1/1     Terminating         0          80s   10.42.1.5   k3d-lab-server-0   <none>           <none>
   site-75775484b-vwghh    0/1     Completed           0          83s   10.42.1.5   k3d-lab-server-0   <none>           <none>
   site-75775484b-vwghh    0/1     Completed           0          83s   10.42.1.5   k3d-lab-server-0   <none>           <none>
   site-75775484b-vwghh    0/1     Completed           0          83s   10.42.1.5   k3d-lab-server-0   <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
