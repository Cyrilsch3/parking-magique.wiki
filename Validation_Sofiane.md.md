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

### 3. Séance 1 — Base OO 

J'ai modifié et sécuriser la class abonnement (définition de plusieurs méthode de sécurisation de class) : [lien](https://github.com/Cyrilsch3/parking-magique/commit/e11f75428b8d01e522a884c54637c45a7de88467)

Dans ce code je défini une propriété de la classe Parking permettant de contrôler l’accès à la liste des places : [Lien](https://github.com/Cyrilsch3/parking-magique/commit/e76bcc7e92341268012216bcca7a2901e33e7685)

Et dans ce commit, j'utilise l'instance d'abonnement pour afficher tout les abonnés enregistrés dans le système : 

```python
print("--- Liste de tous les abonnements ---")
print("{:<7} {:<15} {:<15} {:<15} {:<12} {:<12}".format("ID", "Nom", "Prénom", "Plaque", "Place", "Fin"))
print("-" * 80)
for abo in Parking.abonnements():
    print("{:<7} {:<15} {:<15} {:<15} {:<12} {:<12}".format(
        abo.id,
        abo.nom,
        abo.prenom,
        abo.plaque,
        abo.place if abo.place else "-",
        abo.date_fin().strftime("%Y-%m-%d")
    ))
print("-" * 80)
```

[ligne 304](https://github.com/Cyrilsch3/parking-magique/commit/1e1cdbccdcbe025ce9fbc3805b99a2cf8be92099#diff-1857ddb43608d9025ba0fe7743856f8ea3fbe713a0fad04493535a73dd80e057)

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

[commit](https://github.com/Cyrilsch3/parking-magique/commit/e11f75428b8d01e522a884c54637c45a7de88467)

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



[commit](https://github.com/Cyrilsch3/parking-magique/commit/3859c55f8f6b3e8e86680438c0fdabbe4deac14e)
 

### 6. Séance 2 — Exception 
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  

J'ai d'abord créé l'exception dans Les_classes.py [commit](https://github.com/Cyrilsch3/parking-magique/commit/c5fa4fbb0a8aba3c037637c5f9caaa5c46eeea77)

Puis nous avons refait proprement le système d'exception avec un fichier ERREUR.PY : 

- Ajout de l'exception dans ERREUR.py [commit](https://github.com/Cyrilsch3/parking-magique/commit/2fb408aae3856d08bcef59f51222789a0bb71705)

- Remise en place exception proprement [commit](https://github.com/Cyrilsch3/parking-magique/commit/08c6f0331796c2f472a26da9f845a944f14d0a07)

### 7. Séance 2 — Avancé

- *filtres et maps*  

La méthode places_libres parcourt tous les abonnements pour ne garder que les abonnements valides, transforme leurs places en majuscules, puis retourne les places du parking qui sont libres et non réservées : [Commit](https://github.com/Cyrilsch3/parking-magique/commit/ab67a5386cab28e11c56a5183839e850b1cd24a8)

- *fonctions lambda*

La fonction lambda sert à trier toutes les places libres du parking par leur identifiant (id) pour les afficher dans l’ordre.

```python
places_libres = sorted(Parking.places_libres(), key=lambda p: p.id)
```

[ligne 228](https://github.com/Cyrilsch3/parking-magique/commit/14852ae3f632f4ae33a6dfaf2296586988062f6b)

- *générateurs (hors property)*

(Correction) Le générateur fait défiler toutes les places du parking une par une pour trouver la première dont l’id correspond à place_id

```python
place_id = place_id.strip().upper()
place = next((p for p in Parking.places() if p.id == place_id), None)
```

[ligne 156](https://github.com/Cyrilsch3/parking-magique/commit/14852ae3f632f4ae33a6dfaf2296586988062f6b)



---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

**CLASS PLACE**

Ce test vérifie que l’identifiant d’une place est correctement généré : [commit](https://github.com/Cyrilsch3/parking-magique/commit/270e4fbb05709776fde220fb5927461f30686d1e)

Ce test vérifie qu’une place déjà occupée ne peut pas être occupée une seconde fois : [commit](https://github.com/Cyrilsch3/parking-magique/commit/370540422193fe086a23c15540646d2a599135e5)

Ce test vérifie que seuls les types de places autorisés peuvent être utilisés : [commit](https://github.com/Cyrilsch3/parking-magique/commit/e6fc60ce516317ba24ed93ed0d7a1dbb5633cd22)

**CLASS TARIF**

Ce test vérifie que le stationnement est gratuit en dessous du temps gratuit défini : [commit](https://github.com/Cyrilsch3/parking-magique/commit/26de80e57ea64424f09ab9afb32ecea1468b7d57)

Ce test vérifie le calcul du prix pour une durée d’une heure : [commit](https://github.com/Cyrilsch3/parking-magique/commit/01b448b146dd348b9648a54015fc5866caad2ffc)

Ce test vérifie le calcul du prix pour deux heures de stationnement : [commit](https://github.com/Cyrilsch3/parking-magique/commit/38d8e43c9b2c678e17ae15893edd45dcd2706984)

Ce test vérifie que le prix augmente lorsque la durée dépasse deux heures : [commit](https://github.com/Cyrilsch3/parking-magique/commit/c6cb197daf753d6f56a7d90060dec7089ada5aff)

Ce test vérifie l’application du prix maximal : [commit](https://github.com/Cyrilsch3/parking-magique/commit/da8eb60e3bdb711f4ddd509cc817287dce3295da)

**CLASS ABONNEMENT**

Ce test vérifie la création correcte d’un abonnement valide : [commit](https://github.com/Cyrilsch3/parking-magique/commit/5ba976547d5aec8a42619e276414407fdb869ce4)

Ce test vérifie le calcul de la date de fin d’un abonnement : [commit](https://github.com/Cyrilsch3/parking-magique/commit/78f5ff79c7f58f27d93724383daedb6372016942)

Ce test vérifie qu’une durée d’abonnement négative est interdite : [commit](https://github.com/Cyrilsch3/parking-magique/commit/3945049e31e230119bbb46253e5b32af4b8d02da)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  

**En pratique :**

- échanges réguliers avec le client afin de clarifier les besoins

- Création du diagramme UML => classe Parking

- sécurisation des classes principales: abonnement, place et parking

- ajout et implémentation de l’arrivée d’un véhicule via l’interface en ligne de commande

- correction et ajout de fonctionnalité dans l’interface graphique

- réorganisation et ajout pour les tests unitaires en accord avec l’architecture du code

- travail de manière global sur le fichier les_classes / gui / interface_commande pour améliorer / optimiser le code

- report de bug / ajout à faire / corriger dans le gui

- relecture finale pour détecter des erreurs potentiel + correction / optimisation dans le code

**Dans l’organisation :**

- J’ai pris part aux réunions de groupe visant à organiser le travail et à répartir les tâches entre les membres. J’ai également contribué à la coordination de l’équipe et à la réflexion globale du projet pour avoir une progression cohérente et efficace.

### 10. Séance 3 — Git 

Nom des commit en fonction du rôle de celui-ci et explication sur se qu'il fait (pas toujours respecté, surtout au début)

Nombre de commit (32) moins élevé mais contenu volumineux, j'avais comme mauvaise habitude surtout au début du projet de vouloir faire des commit uniquement lorsque j'ai entièrement fini ma tache voir plusieurs tache volumineux, ce qui fait que j'avais parfois beaucoup de conflit. j'ai au fur et à mesure compris que des commit plus court (dans le temps et dans le volume) était plus judicieux.

Utilisation de la branche main. Nous nous sommes organisé autour de celle-ci pour ne pas générer d'erreur.

---

## Bonus

### GUI (Avec utilisation de l'ia): 

- correction du gui fait initialement par thomas => [commit](https://github.com/Cyrilsch3/parking-magique/commit/3859c55f8f6b3e8e86680438c0fdabbe4deac14e)

- ajout de fonctionnalité : triage des places par étage, rendre le gui scrollable pour pouvoir accéder à tout les étages, MAJ automatique des données lors d'action spécifique => [commit](https://github.com/Cyrilsch3/parking-magique/commit/82dcce8995947dee23712fcd5b15b3dcd2aeffe3)

### Test unitaire : 

Réorganisation des tests unitaires pour qu'il est la même structure que le projet : 

- création du fichier => [commit](https://github.com/Cyrilsch3/parking-magique/commit/271e6fc88d913c31058404a362010d21cb3ff760)

- Déplacement des testes unitaires de Thomas et Cyril dans le dossiers Test unitaire commun => [commit](https://github.com/Cyrilsch3/parking-magique/commit/0ba8b4e1dbab04bbb9124ae396fde91bf001818a)

- Ajout de 11 tests unitaires (voir 8. Séance 3)

---

*Dernière mise à jour : [21-12-25]