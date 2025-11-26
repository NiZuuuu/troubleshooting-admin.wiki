# <Titre du travail>

**Auteur(s) :**  
**Date :**  
**Usage des IAGs :**  
*Note : Si vous utilisez une IAG pour autre chose que la correction orthographique ou la formulation (ex : rédaction, aide à la résolution de problème, ...), vous devez insérer à la fin de votre rapport un compte-rendu de cet usage (ex : prompts + réponses).*

---

## 1. Bug Report

Un bug report permet à l'utilisateur de documenter un problème afin que ceux qui s'occuperont de le résoudre disposent de suffisamment d'informations pour pouvoir reproduire le bug dans leur propre environnement de test.

### Informations à fournir :

- **Description du système :**  
  (Quel OS, quelle version, quel logiciel, quelle version, etc.)

- **Circonstances du bug :**  
  (Quelles étapes pour arriver au bug ? Quels inputs ?)

- **Bug observé :**  
  (Résultat obtenu vs résultat attendu)

---

## 2. Collecte des symptômes

Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré.

### Pour chaque outil utilisé :

- **Nom de l'outil :**  
- **Machine ou lien :**  
- **Paramètres :**  
- **Output attendu :**  
- **Output obtenu :**  
- **Analyse / déduction :**

### Liste d’outils recommandés :

- Wireshark  
- netstat  
- Logs du/des services concernés  

### Autres outils possibles :

- ping  
- traceroute  
- ip a  
- dig / nslookup  
- affichage de fichiers systèmes  
- nmap  

*Note : Au stade actuel, vous ne devez pas examiner les fichiers de configuration. Vos déductions guideront cette étape.*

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
  (Exemple : modification du fichier de configuration, redémarrage du service…)

- **Validation de la résolution :**  
  - Commandes pour tester que le bug est résolu :  
    ```bash
    # exemple de commande
    ```
  - Preuve :  
    ![Screenshot de validation](lien_vers_image)

---

