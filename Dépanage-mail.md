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
  * Taper les commandes "postfix start" et "dovecot" sur le serveur mail  



- **Bug observé :**  
Pour observer le bug, il faut se rendre dans une console client, se connecter à l'utilisateur "toto", ensuite taper la commande "mutt", envoyer un mail à l'adresse tutu@woodytoys.lab. Le bug empêche l'envois du mail, en cause, l'accès au destinataire nous est refusé  
   
  

---

## 2. Collecte des symptômes

* Utilisation de la commande "mutt" afin d'envoyer un mail    

  * Résultat obtenu: échec de la session SMTP, le mail ne s'envoie pas  
<img width="913" height="677" alt="image" src="https://github.com/user-attachments/assets/3713b2e1-67e3-4e1e-a284-9cc0e9970a06" />  
  
* Tous les services se lancent et fonctionnent bien sans problèmes  
  
  
  * Dhcp(dhcpd -d) <img width="810" height="572" alt="image" src="https://github.com/user-attachments/assets/816b4412-665f-4008-8f68-ac6ff514e1fc" />  
  
   
  * Résolveur Dns (named -g)  <img width="811" height="399" alt="image" src="https://github.com/user-attachments/assets/7532747f-33b4-44b2-9818-4276d4bde903" />  
  
    
  * Soa (named -g)  <img width="803" height="118" alt="image" src="https://github.com/user-attachments/assets/4438cf33-bc6e-4e09-b3a9-38687b0c771a" />  
  
    
  * Mail  
    * Dovecot tourne bien  <img width="818" height="94" alt="image" src="https://github.com/user-attachments/assets/17ff9565-07ae-4bd4-b70a-9594e242c9b5" />  

    * Postfix tourne bien en fond  <img width="720" height="47" alt="image" src="https://github.com/user-attachments/assets/85a76bfa-885d-4f02-bce4-aeeaa1f9dd46" />  
  
* Vérification avec "netstat -nlput"  
  * Le port 25 SMTP écoute bien  
  * Le port 143 IMAP écoute bien  
  * Le port 110 POP écoute bien   
<img width="816" height="379" alt="image" src="https://github.com/user-attachments/assets/01c877ba-b11e-4f91-8f4e-feb66827093b" />  
  
  
  
  
  
  
* Capture Wireshark  
<img width="1335" height="122" alt="image" src="https://github.com/user-attachments/assets/6e47df9a-3c76-4f33-8ce6-1d3abd24b0c0" />





 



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
