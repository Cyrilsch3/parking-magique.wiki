# Validation individuelle

---

## Nom de l’étudiant
Sofiane

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

Avec l'ensemble du groupe, j'ai été chargé de relire, compléter et corriger le cahier des charges final rédigé par Cyril [ici](https://github.com/Cyrilsch3/parking-magique/blob/main/Brick_brack/Cahier%20des%20charge1.docx.pdf) (qui l'a lui même fait En parallèle du cahier des charges de Gaspard (voir wiki Cyril)).

J'ai également participé activement à la préparation / formulation des questions pour le client.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
-On s'est basé sur une première conception d’un diagramme UML fait par thomas mais il n'était rapidement plus mis à jour par rapport au code du projet.

-On a donc en groupe refait un diagramme UML en lien avec le code du projet. Je me suis personnellement charger de la class parking pour ce diagramme UML :  

<img width="574" height="1059" alt="image" src="https://github.com/user-attachments/assets/96662208-ca71-4dc3-880e-1ab3a1ca87f4" />

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO EXPLICATION 
*Principes orienté-objet : définir, instancier et utiliser.*  


### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  

Nom (405):

```python
    @property
    def nom(self):
        return self._nom
    
    @nom.setter
    def nom(self, value):
        if not isinstance(value, str) or not value.strip():
            raise ValueError("nom invalide")
        self._nom = value.strip().title()
```

Prénom (415): 

```python
    @property
    def prenom(self):
        return self._prenom

    @prenom.setter
    def prenom(self, value):
        if not isinstance(value, str) or not value.strip():
            raise ValueError("prenom invalide")
        self._prenom = value.strip().title()
```

Plaque (426): 

```python
    @property
    def plaque(self):
        return self._plaque

    @plaque.setter
    def plaque(self, value):
        if not isinstance(value, str) or not value.strip():
            raise ValueError("plaque invalide")
        self._plaque = value.strip().upper()
```

Duree (436): 

```python

    @property
    def duree(self):
        return self._duree

    @duree.setter
    def duree(self, value):
        if not isinstance(value, int) or value <= 0:
            raise ValueError("duree doit être un entier positif (mois)")
        self._duree = value
```

Date_debut (447): 

```python

    @property
    def date_debut(self):
        return self._date_debut

    @date_debut.setter
    def date_debut(self, value):
        if isinstance(value, datetime):
            value = value.date()
        if not isinstance(value, date):
            raise TypeError("date_debut doit être une date")
        self._date_debut = value
```

Place (460): 

```python

    @property
    def place(self):
        return self._place

    @place.setter
    def place(self, value):
        self._place = value
```

https://github.com/Cyrilsch3/parking-magique/commit/e11f75428b8d01e522a884c54637c45a7de88467

### 5. Séance 2 — Containers

*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).* 

Place(21): 

```Python

    Parking.set_places([])
    for p in data.get("places", []):
        place = Place(p["etage"], p["zone"], p["numero"], p["type_place"], p.get("plaque"))
        if p.get("temp"): place.temp = datetime.fromisoformat(p["temp"])
```

je vide complètement la liste des places du parking puis on parcourt toutes les places contenues dans data["places"] (si rien on use liste []) 

je crée un objet Place avec les paramètre obligatoire

je vérifie si temp existe (clé) => Convertit la chaîne ISO ("YYYY-MM-DDTHH:MM:SS") en objet datetime

j'assigne cette date à l’attribut temp de la place

Abonnement(27): 

```python
    Parking.set_abonnements([])
    for a in data.get("abonnements", []):
        Abonnement(a["nom"], a["prenom"], a["plaque"], a["duree"],
                   datetime.fromisoformat(a["date_debut"]).date(),
                   a.get("place"))
```

datetime.fromisoformat(a["date_debut"]).date() : 

- je convertit une date ISO ("YYYY-MM-DD")

- j'extrait uniquement la date (sans heure)



https://github.com/Cyrilsch3/parking-magique/commit/3859c55f8f6b3e8e86680438c0fdabbe4deac14e
 

### 6. Séance 2 — Exception 
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  

J'ai d'abord créé l'exception dans Les_classes.py

https://github.com/Cyrilsch3/parking-magique/commit/c5fa4fbb0a8aba3c037637c5f9caaa5c46eeea77

Puis nous avons refait proprement le système d'exception avec un fichier ERREUR.PY : 

- Ajout de l'exception dans ERREUR.py 

https://github.com/Cyrilsch3/parking-magique/commit/2fb408aae3856d08bcef59f51222789a0bb71705

- Remise en place exception proprement

https://github.com/Cyrilsch3/parking-magique/commit/08c6f0331796c2f472a26da9f845a944f14d0a07

### 7. Séance 2 — Avancé ATTENTION


*Utilisation d’au moins trois fonctionnalités parmi :*  


- *expressions régulières*  ATTENTION

     Voir ligne

- *filtres et maps*  

     Voir ligne 170

https://github.com/Cyrilsch3/parking-magique/commit/82dcce8995947dee23712fcd5b15b3dcd2aeffe3

Sorted => trie

- *fonctions lambda*

     Voir ligne 228 

https://github.com/Cyrilsch3/parking-magique/commit/14852ae3f632f4ae33a6dfaf2296586988062f6b

- *générateurs (hors property)*  ATTENTION

     Voir ligne 

- *décorateurs*  ATTENTION

     Voir ligne 

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

**CLASS PLACE**

Ce test vérifie que l’identifiant d’une place est correctement généré : 

https://github.com/Cyrilsch3/parking-magique/commit/270e4fbb05709776fde220fb5927461f30686d1e

Ce test vérifie qu’une place déjà occupée ne peut pas être occupée une seconde fois : 

https://github.com/Cyrilsch3/parking-magique/commit/370540422193fe086a23c15540646d2a599135e5

Ce test vérifie que seuls les types de places autorisés peuvent être utilisés : 

https://github.com/Cyrilsch3/parking-magique/commit/e6fc60ce516317ba24ed93ed0d7a1dbb5633cd22

**CLASS TARIF**

Ce test vérifie que le stationnement est gratuit en dessous du temps gratuit défini :  

https://github.com/Cyrilsch3/parking-magique/commit/26de80e57ea64424f09ab9afb32ecea1468b7d57

Ce test vérifie le calcul du prix pour une durée d’une heure : 

https://github.com/Cyrilsch3/parking-magique/commit/01b448b146dd348b9648a54015fc5866caad2ffc

Ce test vérifie le calcul du prix pour deux heures de stationnement : 

https://github.com/Cyrilsch3/parking-magique/commit/38d8e43c9b2c678e17ae15893edd45dcd2706984

Ce test vérifie que le prix augmente lorsque la durée dépasse deux heures : 

https://github.com/Cyrilsch3/parking-magique/commit/c6cb197daf753d6f56a7d90060dec7089ada5aff

Ce test vérifie l’application du prix maximal : 

https://github.com/Cyrilsch3/parking-magique/commit/da8eb60e3bdb711f4ddd509cc817287dce3295da

**CLASS ABONNEMENT**

Ce test vérifie la création correcte d’un abonnement valide :  

https://github.com/Cyrilsch3/parking-magique/commit/5ba976547d5aec8a42619e276414407fdb869ce4

Ce test vérifie le calcul de la date de fin d’un abonnement : 

https://github.com/Cyrilsch3/parking-magique/commit/78f5ff79c7f58f27d93724383daedb6372016942

Ce test vérifie qu’une durée d’abonnement négative est interdite : 

https://github.com/Cyrilsch3/parking-magique/commit/3945049e31e230119bbb46253e5b32af4b8d02da

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  

À RÉÉCRIRE 

**En pratique :**

-échanges réguliers avec le client afin de clarifier les besoins

-sécurisation des classes principales: abonnement, place et parking

-ajout et implémentation de l’arrivée d’un véhicule via l’interface en ligne de commande

-correction et ajout de fonctionnalité dans l’interface graphique

-réalisation de tests afin de détecter d’éventuels dysfonctionnements

-réorganisation et ajout pour les tests unitaires en accord avec l’architecture du code

-relecture finale pour détecter des erreurs potentiel

**Dans l’organisation :**

- J’ai pris part aux réunions de groupe visant à organiser le travail et à répartir les tâches entre les membres. J’ai également contribué à la coordination de l’équipe et à la réflexion globale du projet pour avoir une progression cohérente et efficace.

### 10. Séance 3 — Git ATTENTION

Nom des commit en fonction du rôle de celui-ci + explication sur se qu'il fait (pas tout le temps respecté)

Nombre de commit moins élevé mais contenu volumineux, j'avais comme mauvaise habitude surtout au début du projet de vouloir faire des commit uniquement lorsque j'ai entièrement fini ma tache voir plusieurs tache volumineux, ce qui fait que j'avais parfois beaucoup de conflit. j'ai au fur et à mesure compris que des commit plus court (dans le temps et dans le volume) était plus judicieux.

Utilisation de la branche main. Nous nous sommes organisé autour de celle-ci pour ne pas générer d'erreur.

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*  
- *Description sous forme de User Story*

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*  
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

---

*Dernière mise à jour : [12-12-25]