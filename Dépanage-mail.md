# <Troubleshooting mail>

-**Auteur(s) :**  Haulet Nicolas    
-**Date :**  23/12/2025  
-**Situation :** 1  
-**Usage des IAGs :** Aucune



---

## 1. Bug Report  
  
### Informations à fournir :

- **Description du système :**  
  OS: Ubuntu 24.04.1 LTS
  Logiciel : GNS3 2.2.49  
  
- **Architecture réseau :** 
<img width="633" height="501" alt="image" src="https://github.com/user-attachments/assets/7f8b6288-c92e-43e2-a402-0ecb7a98b516" />



- **Circonstances du bug :**   
  * Démarrer les deux postes clients et les différents serveurs    
  * Lancer la commande "dhcpd -d" sur le serveur dhcp  
  * Lancer la commande "named -g" sur le serveur DNS  
  * Lancer la commande "named -g" sur le serveur SOA  
  * Taper les commandes "postfix" et "dovecot" sur le serveur mail  



- **Bug observé :**  
Pour observer le bug, il faut se rendre dans une console client, se connecter à l'utilisateur "toto", ensuite taper la commande "mutt", envoyer un mail à l'adresse tutu@woodytoys.lab. Le bug empêche l'envois du mail, en cause, l'accès au destinataire nous est refusé  
   
  

---

## 2. Collecte des symptômes

Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré.

### Pour chaque outil utilisé :

- **Nom de l'outil :** nslookup 
- **Machine ou lien :** machine client vers serveur dns et soa
- **Paramètres :** nslookup www.woodytoys.lab
- **Output attendu :** adresse ip du serveur dns
- **Output obtenu :** server can't find www.woodytoys.lab: NXDOMAIN
- **Analyse / déduction :** le résolveur n'arrive pas à trouver le nom du domaine, il doit sans doute avoir un problème de liaison entre le résolveur et le SOA

---

## 3. Identification et description du problème

Sur base des indices, proposez une hypothèse expliquant le bug observé.  

- **Indices récoltés :**  
  - La commande nslookup retourne : server can't find www.woodytoys.lab: NXDOMAIN 
  - La commande ping retourne : Name or service not known

- **Hypothèse :**  
  -Le résolveur DNS ne parvient pas à joindre le SOA car il n'écoute pas sur la bonne IP

- **Lien clair entre indices et hypothèse obligatoire.**  
  -L'erreur NXDOMAIN observée par nslookup est causée par le fait que le serveur SOA ignore les requêtes arrivant sur son ip  
  -La non-possibilité de ping avec un nom de domaine en est une conséquence car le client ne peut pas recevoir l'information du résolveur si le SOA n'est pas joignable
---

## 4. Proposition de solution

Une fois le problème identifié :

- **Changements effectués :**  
  -ouverture du fichier named.conf dans le serveur SOA
  -ajout de l'ip du SOA dans le listen-on
 

- **Validation de la résolution :**  
  -ping www.woodytoys.lab  
  -nslookup www.woodytoys.lab

    
  
    ```
  - Preuve :  
    ![Screenshot de validation](https://cdn.discordapp.com/attachments/585482563309535243/1443293404233601234/image.png?ex=69288b3a&is=692739ba&hm=3e1f82a0f325d36e0c5089a14304ed033db748cf28cedc137ea04737400690fd&)
   



---
