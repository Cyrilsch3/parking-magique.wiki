# Validation individuelle

## **Nom de l’étudiant**  
**Charlier Thomas**  
- Les push n'ont pas tous été faits avec le même compte au début du projet mais m'appartiennent bel et bien

---

# Rédiger un cahier des charges fonctionnel

## **1. Séance 1 — Cahier des charges**

- Préparation d’une liste de questions pertinentes à poser au client.  
- Conversation avec le client.  
- Création d’une première représentation du parcours d’un client lors de son arrivée dans le parking.  
  ![diagramme](https://github.com/user-attachments/assets/2da31f03-f340-439a-8e75-d80e5cdd8c7e)  
- Relecture et correction.

---

# Concevoir et modéliser une solution sur base d’un cahier des charges

## **2. Séance 1 — Diagramme UML**

- Première conception d’un diagramme UML basé sur ma compréhension initiale du projet.  
  ![diagramme UML](https://github.com/Cyrilsch3/parking-magique/blob/main/diagrame.png)  
- Réflexion de groupe afin d’obtenir une modélisation plus cohérente et complète du système.

---

# Écrire une application Python suivant les bonnes pratiques de programmation

## **3. Séance 1 — Base OO**

Principes orientés objet : définition, instanciation, utilisation de classes.  
- [Définition des classes](https://github.com/Cyrilsch3/parking-magique/commit/c05786087b7259f318f0fa9bdd2af54e3462668c)  
- [Instance lignes 284 à 289 et 304 à 312](https://github.com/Cyrilsch3/parking-magique/commit/aac5ccbfc9a66e3ab55be5bd4455c87b25fed0aa#diff-087a8e65b7a2587ac7ac43f50eba3e369eda6f35a71a5868872726549e64ff6aR14-R284)

## **4. Séance 2 — @property**

Utilisation des décorateurs `@property` pour créer getters et setters propres.  
- [Commit principal](https://github.com/Cyrilsch3/parking-magique/commit/c05786087b7259f318f0fa9bdd2af54e3462668c)  
- Même lien qu'au-dessus, il y en a plusieurs partout dans le code.

## **5. Séance 2 — Containers**

Manipulation des structures de données Python (listes, dictionnaires, ensembles, tuples…).  
- [Commit](https://github.com/Cyrilsch3/parking-magique/commit/3f8921931ca96bdc6013f0eadf5e69a63a96126f#diff-087a8e65b7a2587ac7ac43f50eba3e369eda6f35a71a5868872726549e64ff6aR123-R187)

Lignes :  
- 176 :  
  ```python
  plaques = []
  ```  
- 187 :  
  ```python
  Abonnement.plaques.append([plaque, self.date_fin()])
  ```  
- 119 :  
  ```python
  for plaque_abonnement, date_fin in Abonnement.plaques:
      if self.plaque == plaque_abonnement:
          if date_fin >= aujourdhui:
              abonnement_actif = True
  ```

## **6. Séance 2 — Exception**

Création d’une exception personnalisée, gestion et utilisation appropriée dans le code.  
- [Commit](https://github.com/Cyrilsch3/parking-magique/commit/52988961b1bb2ea5898983a14ef6849302625142#diff-ee681d19ffd1d0809cc634966aec395503dd6294bf083476bb3d083d7f344100R24-R183)  
- Lignes : 133, 143, 153, 163, 173, 183, 193, 290

## **7. Séance 2 — Avancé**

Mise en œuvre de plusieurs concepts avancés :  

- Expressions régulières :  
  ```python
  pattern = r"^[A-Z]{1,3}[- ]?[0-9]{1,4}[- ]?[A-Z]{0,3}$"
  if not re.match(pattern, value):
      raise ValueError("Format de plaque européenne invalide")
  ```  
  [Commit](https://github.com/Cyrilsch3/parking-magique/commit/b82ee320735caf65b8c8757f5afcd5359c45727b)

- Fonctions `lambda` :  
  ```python
  backup_files.sort(key=lambda fn: datetime.strptime(fn.replace('parking_', '').replace('.json', ''), '%Y-%m-%d_%H-%M-%S'))
  ```  
  [Commit](https://github.com/Cyrilsch3/parking-magique/commit/8899076b8b3eaa22cc2bee1c0a255bcea93cd85b)

- Générateurs :  
  ```python
  def iter_abonnements_valides(cls):
      for ab in cls.abonnements():
          if ab.date_fin() > date.today():
              yield ab
  ```  
  [Commit](https://github.com/Cyrilsch3/parking-magique/commit/8899076b8b3eaa22cc2bee1c0a255bcea93cd85b)

- Décorateurs :  
  [Commit](https://github.com/Cyrilsch3/parking-magique/commit/c05786087b7259f318f0fa9bdd2af54e3462668c)  
  Lignes : 28, 41, 54, ...

→ *Ajouter trois liens GitHub.*

---

# Valider le code produit

## **8. Séance 3 — Spécifications et tests unitaires**

- Rédaction de deux spécifications correctes et précises.  
- Création de deux tests unitaires pertinents.  

→ *Ajouter lien GitHub.*

---

# Comprendre et participer à l’organisation d’un projet informatique

## **9. Séance 3 — Participation**

### Mon apport au projet  

- **En pratique :**  
  Contribution au développement, aux tests, à la création des classes et à la réflexion autour des fonctionnalités du parking.

- **Dans l’organisation :**  
  Participation à la répartition des tâches, à la coordination au sein du groupe et à la structure globale du projet.

---

## **10. Séance 3 — Git**

### Utilisation de Git

- **Format des messages de commit :**  
  Messages courts, clairs et centrés sur une action précise.

- **Nombre de commits :**  
  Commits réguliers tout au long de l’avancement du projet.

- **Branches :**  
  Utilisation des branches pour isoler certaines fonctionnalités avant fusion.

- **Autres éléments :**  
  Participation active à la gestion collaborative du dépôt.

---

# Mes commits Git et ce qu’ils apportent

### 🔗 **1. Création initiale des classes**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/c05786087b7259f318f0fa9bdd2af54e3462668c)  
→ Création du premier fichier contenant les classes principales du projet.  
Après réflexion, cette structure a ensuite été modifiée pour mieux répondre aux besoins.

---

### 🔗 **2. Ajout d’un test d’abonnement**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/3f8921931ca96bdc6013f0eadf5e69a63a96126f)  
→ Ajout d’un test unitaire permettant de vérifier la validité d’un abonnement.

---

### 🔗 **3. Ajout des données clients + compteur de places (ensuite jugé inutile)**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/602ff858c15a8a8ed5584f8f52cc1238fc991304)  
→ Ajout des informations liées au client et mise en place d’un compteur de places, finalement abandonné car non pertinent.

---

### 🔗 **4. Gestion des places réservées + liste des abonnements**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/aac5ccbfc9a66e3ab55be5bd4455c87b25fed0aa)  
→ Ajout de la possibilité de bloquer une place pour un abonnement.  
→ Introduction d’une variable de classe pour stocker les places et les abonnements.

---

### 🔗 **5. Génération automatique d’un ID pour les places**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/5bfbf2dd1ba9e3b78d6572eeff42e1bdbafb453c)  
→ Ajout d’un système permettant de calculer un identifiant unique pour chaque place.

---

### 🔗 **6. Création des classes Parking et Tarifs**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/7cb534e27fe66b7eac5b78f32d748100e6081ba3)  
→ Création de la classe `Parking` regroupant les variables et fonctions principales pour alléger la logique dans `Place` et `Abonnement`.  
→ Ajout de la classe `Tarifs` dédiée à l’enregistrement et à la gestion des différents tarifs du parking.

---

### 🔗 **7. Ajout des tarifs d’abonnement + création de la fonction de création d’abonnement**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/c5cb754a5864858e51a1befd7fffe0271789d89a)  
→ Mise en place des tarifs liés aux types d’abonnement.  
→ Création d’une fonction permettant de générer un abonnement basique.

---

### 🔗 **8. Suppression de l’option “ticket perdu”**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/b53eb09a28cd07a766964df2a110c2e76187f7ef)  
→ Suppression de la fonction “ticket perdu” car elle n’avait plus de sens : tout le système repose désormais sur la plaque du véhicule, pas sur un ticket.

---

# Bonus

*(À compléter si nécessaire)*

---

*Dernière mise à jour : [date]*