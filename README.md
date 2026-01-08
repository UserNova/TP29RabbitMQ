
## Objectif
Mettre en place RabbitMQ via Docker (image management), puis manipuler l’interface web pour créer un exchange, une queue, effectuer un binding, publier un message et lire les messages depuis la queue.

## Prérequis
* Docker installé (Docker Desktop sous Windows, ou Docker Engine sous Linux).
* Accès à Internet (pour télécharger l’image).
* Navigateur web.

## Étape 1 — Identifier la bonne image Docker

![alt text](image.png)


## Étape 2 — Télécharger l’image (docker pull)

Exécuter :
docker pull rabbitmq:3.12.9-management

![alt text](image-1.png)


## Étape 3 — Lancer le conteneur (docker run)

Exécuter :
docker run -d --hostname rabbit --name rabbit-server -p 15672:15672 -p 5672:5672 rabbitmq:3.12.9-management



## Étape 4 — Vérifier que le conteneur tourne

![alt text](image-2.png)


## Étape 5 — Accéder à l’interface web

1- Ouvrir le navigateur.
2- Accéder à : http://localhost:15672
3- S’authentifier avec :
username : guest
password : guest

![alt text](image-3.png)

## Étape 6 — Comprendre la page d’accueil (Overview)

Après connexion, la page Overview affiche :

- les compteurs (Connections, Channels, Exchanges, Queues, Consumers),
- l’état du nœud RabbitMQ (mémoire, uptime, etc.).

![alt text](image-4.png)

## Étape 7 — Créer un Exchange : 2iteExchange

1- Aller dans l’onglet Exchanges.
2- Descendre vers Add a new exchange.
3- Renseigner :
    - Name : 2iteExchange
    - Type : direct
    - Durability : Durable
    - Laisser le reste par défaut, puis cliquer Add exchange.

![alt text](image-5.png)

## Étape 8 — Ouvrir la page de l’exchange 2iteExchange
 
1- Dans la liste, cliquer sur 2iteExchange.
2- Observer :
    - Type = direct
    - Durable = true
    - Sections : Bindings, Publish message, etc.


![alt text](image-6.png)


## Étape 9 — Créer une Queue : 2iteQueue

1- Aller dans Queues and Streams.
2- Dans Add a new queue :
    - Type : Classic
    - Name : 2iteQueue
    - Durability : Durable
    - Cliquer Add queue.

![alt text](image-7.png)


## Étape 10 — Faire le binding (lier l’exchange à la queue)

Objectif : faire en sorte que l’exchange 2iteExchange envoie des messages vers la queue 2iteQueue.
1- Retourner dans Exchanges → cliquer 2iteExchange.
2- Aller à la section Bindings.
3- Dans Add binding from this exchange :
    - To queue : sélectionner/saisir 2iteQueue
    - Routing key : laisser vide (comme sur les captures) ou définir une clé.
    - Cliquer Bind.

![alt text](image-8.png)

## Étape 11 — Publier un message dans l’exchange

1- Toujours dans Exchange: 2iteExchange.
2- Ouvrir Publish message.
3- Renseigner :
    - Routing key : vide (si binding vide) ou la clé choisie
    - Payload : exemple
        Hi I'm Oussama from RabbitMQ WebUI
4- Cliquer Publish message.

![alt text](image-9.png)

## Étape 12 — Vérifier l’arrivée des messages dans la queue

1- Aller dans Queues and Streams.
2- Cliquer sur 2iteQueue.
3- Vérifier :
Ready > 0 (messages en attente),
graphes (queued messages, message rates).

![alt text](image-10.png)

## Étape 13 — Lire un message (Get messages)

1- Dans la page de 2iteQueue, descendre à Get messages.
2- Paramètres typiques :
   - Ack Mode :
        - Ack message : consomme (supprime) le message.
        - Nack message requeue true : remet le message dans la queue (pratique pour tester sans vider).
   - Encoding : Auto string / base64
   - Messages : 1
3- Cliquer Get Message(s).
4- Observer le Payload affiché.

![alt text](image-11.png)


## Auteur
* Nom : ZHIRI RANIA
* Cours: Architecture Microservices : Conception, Déploiement et Orchestration
* Date : Janvier 2026
* Encadré par : Pr.Mohamed LACHGAR
