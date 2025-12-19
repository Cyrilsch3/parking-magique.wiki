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
  ![diagramme UML](https://github.com/Cyrilsch3/parking-magique/blob/main/Brick_brack/diagrame.png?raw=true)  
- Réflexion de groupe afin d’obtenir une modélisation plus cohérente et complète du système.

- Finalisation du diagrame UML final en groupe 
![Diagrame UML finale](https://raw.githubusercontent.com/Cyrilsch3/parking-magique/63bfdeec7b5672aa0be918884bada7d8206034c8/Diagrame_UML.png)

---

# Écrire une application Python suivant les bonnes pratiques de programmation

## **3. Séance 1 — Base OO**

Principes orientés objet : définition, instanciation, utilisation de classes.  
- [Définition des classes ligne 165](https://github.com/Cyrilsch3/parking-magique/commit/c05786087b7259f318f0fa9bdd2af54e3462668c)
```python 
class Abonnement:
    nb = 0 # compteur de tous les abonnements
    def __init__(self, nom, prenom, plaque, duree, date_debut=None):
        self.id = str(Abonnement.nb).zfill(5) # ID sur 5 chiffre avec 0 non sigificatifs 
        Abonnement.nb += 1 #Ajoute un Abonné ()
        
        self.nom = nom
        self.prenom = prenom 
        self.plaque = plaque 
        self.duree = duree  # durée en mois
        self.date_debut = date_debut or datetime.today().date()  # date actuelle par défaut
```
- [Instance lignes 284 à 289 et 304 à 312](https://github.com/Cyrilsch3/parking-magique/commit/aac5ccbfc9a66e3ab55be5bd4455c87b25fed0aa#diff-087a8e65b7a2587ac7ac43f50eba3e369eda6f35a71a5868872726549e64ff6aR14-R284)
```python
 for i in places_tableau:
        temp = Place(etage= i[0], #l'instance est ici 
                     zone = i[1],
                     numero = i[2],
                     type = i[3],
                     plaque = None)
```

## **4. Séance 2 — @property**

Utilisation des décorateurs `@property` pour créer getters et setters propres.  
- [Commit lignes 76 à 86](https://github.com/Cyrilsch3/parking-magique/commit/c05786087b7259f318f0fa9bdd2af54e3462668c) 
```python
    @property
    def plaque(self):
        return self._plaque
    
    @plaque.setter
    def plaque(self, value):
        if self._plaque is None:
            self._plaque = value
        else :
            print("Place non libre")
``` 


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
- [Commit](https://github.com/Cyrilsch3/parking-magique/commit/c1dbd1b166ca567bdf92c2425868f00c0bfd2807)  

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
  [Commit](https://github.com/Cyrilsch3/parking-magique/commit/52988961b1bb2ea5898983a14ef6849302625142)  
  Lignes : 28
```python 
    @classmethod
    def abonnements(cls):
        return cls._abonnements[:]

    @classmethod
    def set_abonnements(cls, value):
        if not isinstance(value, list):
            raise TypeError("Parking.abonnements doit être une liste.")
        for elem in value:
            if not isinstance(elem, Abonnement):
                raise TypeError("Parking.abonnements ne peut contenir que des objets de type Abonnement.")
        cls._abonnements = value
```



---

# Valider le code produit

## **8. Séance 3 — Spécifications et tests unitaires**
- Test pour occuper place et liberer place  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/b97dde40747c6c3b02ba2e0a415e19d3d9955b95)



---

# Comprendre et participer à l’organisation d’un projet informatique

## **9. Séance 3 — Participation**

### Mon apport au projet  

- **En pratique :**  
1. Communication avec le client  
2. Réflexion sur les fonctionnalités attendues et les méthodes pour y parvenir  
3. Première ébauche des classes : place, parking, tarif et abonnement  
4. Fonction de calcul du temps et des tarifs  
5. Ébauche de l’interface graphique (avec l’aide de l’IA, sur la base d’un fichier d’interface en ligne de commande), puis modifications afin de la rendre plus adaptée aux interfaces graphiques qu’aux simples listes déroulantes proposant des places de parking  
6. Participation à la relecture et à la correction du code afin d’assurer des retours cohérents pour l’usage du GUI et de l’interface en ligne de commande  
7. Tests du programme afin d’identifier les erreurs potentielles  
8. Dernière relecture et correction des erreurs repérées  
- **Dans l’organisation :**  
Participation à l’organisation des appels de groupe, à la répartition des tâches et à la coordination au sein de l’équipe, afin d’assurer une communication efficace et une progression cohérente du projet.
---

## **10. Séance 3 — Git**

### Utilisation de Git

- **Format des messages de commit :**  
Au début, mes messages de commit étaient peu clairs et je faisais de gros commits à la fin de mes sessions. Par la suite, j’ai adopté des commits plus réguliers avec des messages précis. Je ne maîtrisais pas encore l’usage de .gitignore, ce qui générait de nombreux commits inutiles ; j’ai ensuite résolu ce problème en ignorant tous les fichiers .json.
- **Nombre de commits :**  
plus de 70 commits réalisés avec 3 comptes différents, car au début du projet je ne maîtrisais pas encore l’usage de Git et n’étais pas sûr du compte utilisé.
- **Branches :**  
Nous n’avons pas utilisé de branches par crainte de conflits importants, dont nous ne savions pas comment gérer la résolution.
- **Autres éléments :**  
  Participation active à la gestion collaborative du dépôt.
---

# Bonus

- **Ajout d'un système de sauvegarde en .json, avec aide de l'ia pour recharger par la suite les données**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/fe32eadcd879be26d10bb742c20bbe741e5136bd#diff-ee681d19ffd1d0809cc634966aec395503dd6294bf083476bb3d083d7f344100)
[Exemple de fichier JSON](https://github.com/Cyrilsch3/parking-magique/blob/fe32eadcd879be26d10bb742c20bbe741e5136bd/parking_2025-12-07_01-41-59.json)

- **Premiere version du GUI avec aide de l'ia pour les imports a utiliser et les explications sur la manière de faire**  
[Commit](https://github.com/Cyrilsch3/parking-magique/commit/869e76e7af78c4a1584e87033c7e4c444302e154)


---

*Dernière mise à jour : [12/12/2025]*