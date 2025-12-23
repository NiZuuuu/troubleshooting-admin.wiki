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

* Analyse des indices 
  
  * Tous les services sont lancés et fonctionnent correctement comme montré dans les logs  
  * Les ports POP, SMTP et IMAP écoute bien comme montré par la commande "netstat"
  * Lors de l'envoi d'un mail, le serveur SMTP refuse le destinataire comme montré par la capture Wireshark  
  
* Hypothèse  
  * Après analyse de tous les indices, le bug survient certainement à cause d'une mauvaise configuration du fichier "postfix" du serveur mail  
  
* Vérification  
  * Apres vérification du fichier de configuration /etc/postfix/main.cf, on peut voir que le réseau n'est pas le bon. Car comme vu dans l'architecture réseau, ce dernier est 192.168.0.0 et non 182.168.0.0  
<img width="811" height="580" alt="image" src="https://github.com/user-attachments/assets/4b93047e-13d4-4574-8765-fb5f544afbaa" />


---

## 4. Proposition de solution

* Pour résoudre le bug, il faut se rendre dans le fichier de configuration /etc/postfix/main.cf et corrigé l'IP du réseau 182.168.0.0 fausse, pas l'IP 192.168.00, qui est l'IP correcte de l'architecture réseau  
* Pour tester si le bug est résolu, on peut renvoyer un mail à tutu@woodytoys.lab depuis un poste client avec l'utilisateur "toto" et voir si le mail s'envoie bel et bien  
* Preuve  
<img width="804" height="578" alt="image" src="https://github.com/user-attachments/assets/36cb9cb9-1796-46c6-9043-3b1f4978aa57" />


    
  
    ```
  - Preuve :  
    ![Screenshot de validation](<img width="804" height="578" alt="image" src="https://github.com/user-attachments/assets/f4ed716a-cf16-49bf-a5d9-2f25dc4ebc97" />)
   



---
