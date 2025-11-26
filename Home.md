# <Titre du travail>

-**Auteur(s) :**  Haulet Nicolas    
-**Date :**  26/11/2025  
-**Situation :** 2  
-**Usage des IAGs :**  



---

## 1. Bug Report

Un bug report permet à l'utilisateur de documenter un problème afin que ceux qui s'occuperont de le résoudre disposent de suffisamment d'informations pour pouvoir reproduire le bug dans leur propre environnement de test.

### Informations à fournir :

- **Description du système :**  
  OS: Ubuntu 24.04.1 LTS
  Logiciel : GNS3 2.2.49


- **Circonstances du bug :**  
  -Rentrer dans la console client
  -nslookup 192.168.0.3


- **Bug observé :**  
  Nom du service inconnu lors d'un ping  
  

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
  - (Exemple : Wireshark montre que…)
  - (Exemple : netstat indique que…)

- **Hypothèse :**  
  - (Exemple : Le service X ne démarre pas car le port Y est déjà utilisé…)

*Lien clair entre indices et hypothèse obligatoire.*

---

## 4. Proposition de solution

Une fois le problème identifié :

- **Changements effectués :**  
 

- **Validation de la résolution :**  
  -ping www.woodytoys.lab  
  -nslookup www.woodytoys.lab

    
    # exemple de commande
    ```
  - Preuve :  
    ![Screenshot de validation](lien_vers_image)
   https://cdn.discordapp.com/attachments/585482563309535243/1443293404233601234/image.png?ex=69288b3a&is=692739ba&hm=3e1f82a0f325d36e0c5089a14304ed033db748cf28cedc137ea04737400690fd&

https://cdn.discordapp.com/attachments/585482563309535243/1443293316396355615/image.png?ex=69288b25&is=692739a5&hm=62836e29d02e95a992240257a39732d184a631a2ae5a992585356ef28f8f6498&

---

