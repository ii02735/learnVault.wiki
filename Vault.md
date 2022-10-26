## Qu'est-ce que Vault ?

Vault est une plateforme **dédiée à la gestion des *secrets***.

Elle fournit un ensemble de fonctionnalités tel que : 

- **Le chiffrage** de *secrets*
- **Un contrôle d'accès** aux secrets via une authentification ou une autorisation
- L'enregistrement **d'accès aux *secrets*** via un **audit**

## Qu'est-ce qu'un secret ?

La **définition simple** d'un secret est la suivante : *toute donnée que nous souhaiterons garder confidentielle et la protéger de toute perte*. Cela peut être un numéro de carte bancaire, un numéro de sécurité sociale, etc.

Cependant, **l'objectif de Vault** est de protéger les secrets **opérationnels**, soit ceux qui permettent **de faire fonctionner des systèmes** ensemble.

**Un bon exemple :** les accès à une base de données. 

## La centralisation des secrets

Les entreprises ont tendance à **décentraliser** leurs secrets à travers différents supports : stockage fichier, base de données, système de versionnement, ou voire même dans le code source d'une application.

L'inconvénient que ces secrets soient décentralisés, sont **plus sujets** à des **pertes** ou des **fuites**.

Il est ainsi plus facile de se repérer lorsque tous les sercets sont **centralisés de manière sécurisée** à un seul et même endroit.

![image](https://user-images.githubusercontent.com/33719388/198120516-e324f79f-cf1d-4c56-bca3-631af3479938.png)

Les secrets **sont stockés dans Vault** à l'aide d'un système de cryptage : les secrets ne **sont jamais communiqués** de façon claires, notamment lorsque nous sommes en **production.** Par conséquent, ceux qui souhaitent **accéder à des secrets**, doivent interroger Vault en premier lieu.

## Les composants de Vault

Vault possède **3 composants primaires :**

- **Le CLI** : qui est un wrapper / enveloppe interrogeant l'API HTTP de Vault, utile pour l'installation ou l'administration

- Le **serveur Vault** : le serveur Vault est le processus qui répond aux demandes clientes, pour de l'installation, de la configuration, ou pour accéder à des secrets. Le serveur Vault **est démarré par le CLI.**

- **L'API** de Vault : qui est l'API HTTP, celle-ci peut être **intégré** aux applications **qui nécessitent de passer par Vault**.
**Remarque :** certaines fonctionnalités du CLI ne sont pas forcément disponibles dans l'API.