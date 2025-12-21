# Validation individuelle

---

## Nom de l’étudiant
*Gaspard Munguia Coca*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?* 
> Je suis responsable de la mise en place quasi Totale du cahier des charges, j'ai d'abord établie un contact avec le client afin de savoir quel était 
> ces besoins, j'ai ensuite sur base de ça demande rédigé le cahier des charges, en mettant en place la structure et la mise en page.
> Et pour finir je me suis occupé de détailler tout les points d'intérêts du client

*Les avez-vous relues, complétées et corrigées ?*
> Je l'ai relue, complétée et rédigée sur base du cachier de base de cyrile, je me suis aussi occupé de modifier les remarques que le prof a pu faire lors de la première lecture.

*en bonus de cela je me suis permis d'établir aussi l'arborescence logique qu'on pourrait utiliser pour mettre en place le code du Project.*
  
<img width="1553" height="639" alt="image" src="https://github.com/user-attachments/assets/0812200a-5c49-4949-a7c4-c051f686ab73" />


*(Contenu et qualité suffisants.)*

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*  
> Afin d'aider Mon groupe je me suis chargée de mettre les base du diagramme UML (voir image ci-dessous) ceci n'est pas la version finale, Mais on ce rapproche déjà très bien de la version finale, j'ai tout crée moi-même a partir de rien. Je me suis basée sur le cahier des charges et sur la demande du client, tout en prenant en compte le faite qu'il y aura un système centrale de contrôle là ou toutes les données pourront être retrouvées et traiter.

<img width="1231" height="770" alt="Capture d&#39;écran 2025-11-17 200809" src="https://github.com/user-attachments/assets/73fe6714-a8ee-4cfd-bbf2-3b589585c7fc" />


En outre voici le Diagramme UML finale je me suis occupé de la classe "places" et j'ai finaliser les méthodes les connections  : 

<img width="574" height="1059" alt="Diagrame_UML" src="https://github.com/user-attachments/assets/0dfb45a9-fe2d-4591-888b-d16685da0108" />


*(Contenu et qualité suffisants.)*

J'ai aussi crée le user sotry et l'épic *[User story / epic ](./User_Epic.md)*
[commit](https://github.com/Cyrilsch3/parking-magique/wiki/User_Epic.md/_history)

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
[MVP.py](https://github.com/Cyrilsch3/parking-magique/blob/main/MVP.py)
j'ai crée ce fichier et travaille dessus de façon individuel afin de crée un code lisible pour vous uniquement dans un fichier que j'ai coder seul, toutes le code que vous voyez ici, sera implémentée dans le MVP principale. j'ai aussi pu faires des commit dans le MVP principale afin d'optimmiseret de rajouter du code. 

ici j'optimise du code de base ici tout le code est pertinant donc ça vaux le coup de lire tout le commit sinon je fais de ini de bas aussi plus bas  :

* [commit](https://github.com/Cyrilsch3/parking-magique/commit/02e5e6c76ae4490010b02700cdb7b9f25b4a932e)
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/040bf8e77e5ba50abc96704374e45751fbf1d03b)

```python
class Abonne:
    """
    Initialise un abonné qui créera et ajoutera un abonné à une liste d'abonnés
    """
    def __init__(self, nom, prenom, plaque_voiture, duree, date_debut=None, place_reservee=None):
        self.__nom = nom
        self.__prenom = prenom
        self.plaque_voiture = plaque_voiture
        self.__duree = duree
        self.__date_debut = date_debut or datetime.today()
        self.__place_reservee = place_reservee
```

* dans : [commit](https://github.com/Cyrilsch3/parking-magique/commit/cca2e82003036419d99354b5ef16773882ab0f00)
* dans : [commit](https://github.com/Cyrilsch3/parking-magique/commit/ab93085f144c1b7ace4ed3faf101a444fa4bc717)

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/cca2e82003036419d99354b5ef16773882ab0f00) 
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/ab93085f144c1b7ace4ed3faf101a444fa4bc717)

```python
class Abonne:
    """
    Initialise un abonné qui créera et ajoutera un abonné à une liste d'abonnés
        parma : Le nom du client
        parma : le prénom du client 
        parma : la plaque de la voiture
        parma : la duree (le temps depuis qu'il est garé
        parma : la date de début
        parma : la place réservée si réservée
    """

    def __init__(self, nom, prenom, plaque_voiture, duree, date_debut=None, place_reservee=None):
        self.__nom = nom
        self.__prenom = prenom
        self.plaque_voiture = plaque_voiture
        self.__duree = duree
        self.__date_debut = date_debut or datetime.today()
        self.__place_reservee = place_reservee

    # --- Propriétés pour accéder aux attributs privés ---
    @property
    def nom(self):
        return self.__nom

    @property
    def prenom(self):
        return self.__prenom

    @property
    def duree(self):
        return self.__duree

    @property
    def date_debut(self):
        return self.__date_debut

    @property
    def place_reservee(self):
        return self.__place_reservee

    # Optionnel : permettre de modifier la place réservée
    @place_reservee.setter
    def place_reservee(self, nouvelle_place):
        self.__place_reservee = nouvelle_place
```
Je crée aussi une méthode  :


```python 
@classmethod
def load_from_db(cls):
    from create_DB import charger_places, charger_abonnements

    cls._places = charger_places()
    cls._abonnements = charger_abonnements()
```

qui utilise ces deux fonctions : 

```python
def charger_places():
    conn = sqlite3.connect(fichier_db)
    cur = conn.cursor()

    cur.execute("""
        SELECT id_place, etage, zone, numero, id_type_place
        FROM tb_places
    """)

    places = []
    for id_place, etage, zone, numero, type_place in cur.fetchall():
        p = Place(
            etage=etage,
            zone=zone,
            numero=numero,
            type_place=type_place,
            plaque=None
        )
        places.append(p)

    conn.close()
    return places

def charger_abonnements():
    conn = sqlite3.connect(fichier_db)
    cur = conn.cursor()

    cur.execute("""
        SELECT id_abbo, nom, prenom, plaque_imma, duree, date_debut, place_res
        FROM tb_abonne
    """)

    abos = []
    for id_, nom, prenom, plaque, duree, date_debut, place in cur.fetchall():
        a = Abonnement(
            nom=nom,
            prenom=prenom,
            plaque=plaque,
            duree=duree,
            date_debut=date.fromisoformat(date_debut),
            place_attribuee=place
        )
        a._id = id_ 
        abos.append(a)

    conn.close()
    return abos
```

implémenté lors du commit : [commit](https://github.com/Cyrilsch3/parking-magique/commit/0395c5677917024d70616139addde68966e15606) ligne 145
mais qui est restée non pertinente a cause du manque de temps et manque de clarté dans le code. elle ce situe de base dans la classe Parking et fonctionne correctement en apportant des modification au code seul problème la db est vide, cela vient du faite ue si je veux la remplir je dois hardcoder le code dans la base de donnée, ou utiliser les fichier JSON qui manque cruellement d'information et qui rendent la tache longe  et pénible... 


### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/ab93085f144c1b7ace4ed3faf101a444fa4bc717)
 
a la ligne suivante : 

```python

            self.__abbonnes.append(Abonne("Dupuis", "Marie", "AA-452-KM", 12, datetime(2025, 1, 1).date(), "2A05"))
            self.__abbonnes.append(Abonne("Bernard", "Luc", "DB-793-QF", 6, datetime(2025, 3, 15).date(), "1B02"))
            self.__abbonnes.append(Abonne("Leclerc", "Antoine", "FG-219-LR", 12, datetime(2025, 2, 1).date(), "0A02"))
            self.__abbonnes.append(Abonne("Martin", "Céline", "JH-887-PN", 3, datetime(2025, 4, 1).date(), None))
            self.__abbonnes.append(Abonne("Roche", "Damien", "KL-045-TZ", 12, datetime(2025, 1, 10).date(), None))
            self.__abbonnes.append(Abonne("Morel", "Sophie", "BC-338-JC", 6, datetime(2025, 2, 20).date(), None))
            self.__abbonnes.append(Abonne("Gonzalez", "Thierry", "EV-612-NV", 3, datetime(2025, 4, 5).date(), None))
            self.__abbonnes.append(Abonne("Petit", "Hélène", "QW-901-HS", 12, datetime(2025, 3, 1).date(), None))
```

et 

```python 
            self.__places.append(Place(-1, 'A', '01', 'Compacte'))
            self.__places.append(Place(-1, 'A', '02', 'Compacte'))
            self.__places.append(Place(-1, 'A', '03', 'Compacte'))
            self.__places.append(Place(-1, 'A', '04', 'Compacte'))
            self.__places.append(Place(-1, 'B', '01', 'Compacte'))
            self.__places.append(Place(-1, 'B', '02', 'Compacte'))
            self.__places.append(Place(-1, 'B', '03', 'Compacte'))
            self.__places.append(Place(-1, 'B', '04', 'Compacte'))
            self.__places.append(Place(-1, 'C', '01', 'Large'))
            self.__places.append(Place(-1, 'C', '02', 'Large'))
            self.__places.append(Place(-1, 'C', '03', 'Large'))
            self.__places.append(Place(-1, 'C', '04', 'Large'))
            self.__places.append(Place(0, 'A', '01', 'Large'))
            self.__places.append(Place(0, 'A', '02', 'Large'))
            self.__places.append(Place(0, 'A', '03', 'Large'))
            self.__places.append(Place(0, 'A', '04', 'Large'))
            self.__places.append(Place(0, 'A', '05', 'PMR'))
            self.__places.append(Place(0, 'A', '06', 'PMR'))
            self.__places.append(Place(0, 'B', '01', 'Électrique'))
            self.__places.append(Place(0, 'B', '02', 'Électrique'))
            self.__places.append(Place(0, 'B', '03', 'Compacte'))
            self.__places.append(Place(0, 'B', '04', 'Compacte'))
            self.__places.append(Place(0, 'C', '01', 'Large'))
            self.__places.append(Place(0, 'C', '02', 'Large'))
            self.__places.append(Place(0, 'C', '03', 'Large'))
            self.__places.append(Place(0, 'C', '04', 'Large'))
            self.__places.append(Place(1, 'A', '01', 'Compacte'))
            self.__places.append(Place(1, 'A', '02', 'Compacte'))
            self.__places.append(Place(1, 'A', '03', 'Compacte'))
            self.__places.append(Place(1, 'A', '04', 'Compacte'))
            self.__places.append(Place(1, 'A', '05', 'PMR'))
            self.__places.append(Place(1, 'B', '01', 'Compacte'))
            self.__places.append(Place(1, 'B', '02', 'Compacte'))
            self.__places.append(Place(1, 'B', '03', 'Compacte'))
            self.__places.append(Place(1, 'B', '04', 'Compacte'))
            self.__places.append(Place(1, 'B', '12', 'Large'))
            self.__places.append(Place(1, 'C', '01', 'Large'))
            self.__places.append(Place(1, 'C', '02', 'Large'))
            self.__places.append(Place(2, 'A', '01', 'Compacte'))
            self.__places.append(Place(2, 'A', '02', 'Compacte'))
            self.__places.append(Place(2, 'A', '03', 'Compacte'))
            self.__places.append(Place(2, 'A', '04', 'Compacte'))
            self.__places.append(Place(2, 'A', '05', 'Compacte'))
            self.__places.append(Place(2, 'B', '01', 'Compacte'))
            self.__places.append(Place(2, 'B', '02', 'Compacte'))
            self.__places.append(Place(2, 'B', '03', 'Compacte'))
            self.__places.append(Place(2, 'B', '04', 'Compacte'))
            self.__places.append(Place(2, 'C', '01', 'Électrique'))
            self.__places.append(Place(2, 'C', '02', 'Électrique'))
            self.__places.append(Place(2, 'C', '03', 'Large'))
            self.__places.append(Place(2, 'C', '04', 'Large'))
            self.__places.append(Place(3, 'A', '01', 'Compacte'))
            self.__places.append(Place(3, 'A', '02', 'Compacte'))
            self.__places.append(Place(3, 'A', '03', 'Compacte'))
            self.__places.append(Place(3, 'A', '04', 'Compacte'))
            self.__places.append(Place(3, 'B', '01', 'Compacte'))
            self.__places.append(Place(3, 'B', '02', 'Compacte'))
            self.__places.append(Place(3, 'B', '03', 'Large'))
            self.__places.append(Place(3, 'B', '04', 'Large'))
            self.__places.append(Place(3, 'C', '01', 'Large'))
            self.__places.append(Place(3, 'C', '02', 'Large'))
            self.__places.append(Place(3, 'C', '03', 'Large'))
            self.__places.append(Place(3, 'C', '04', 'Large'))
```

dans la les liste : 

```python
        self.__places = []
        self.__abbonnes = []
```

Pour stocker pour l'instant mes données comme les places de parking ou des clients, ou des tarifs, j'utilise des liste de données, elle seront remplacer plus tard par une base de donnée en liteSQL.

j'ai aussi fait ceci dans une des commades, cela peut s'avérer utile plus tard mais pour l'instant non pertinent : *  [commit](https://github.com/Cyrilsch3/parking-magique/commit/ea3494bc7f19d3ad19f89cd9f6444a26fe20fdd6)

<img width="777" height="704" alt="image" src="https://github.com/user-attachments/assets/ce77670d-6014-4676-9cc1-edd09f79b8c4" />


### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/383cb36bda1adce870919574cee9925d31e19218)

voilà une Exception personnaliser que je raise tout seul sur base d'un fichier qui sert a les capter : 

```python
    except sqlite3.Error as e:
        # Capture toutes les erreurs spécifiques à SQLite
        raise ErreurDansLaDB(f"Une erreur SQLite est survenue lors de la connexion ou de l'exécution : {e}") from e
```

Voilà une autre exception implémenté lors du commit [commit](https://github.com/Cyrilsch3/parking-magique/commit/c97e6baf286da5ad98dbc83db3e7cc94977ce83e):

```python
if not self.dateArrivee:
            raise erreurMvp("Impossible de calculer le tarif : la date d'arrivée est inexistante !")
```


les exceptions ce trouve ici principalement dans le terminal et dans la console, pour éviter les erreurs de type EOFError (si aucune entrée est donnée pour éviter un gros message d'erreur en console et une fin propre du programme. 

ici j'ai optimisée le code et crée de nouvelles exceptions en cas d'annulation d'input par l'admin du système avec la fonction : 
```python
except (KeyboardInterrupt, EOFError):
print("\nAnnulation de la saisie.")
```
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/040bf8e77e5ba50abc96704374e45751fbf1d03b)

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières* : 
```python
    if not re.match(r"^[A-Za-z0-9_]+$", table):
        raise ErreurDansLaDB(f"Nom de table invalide : {table}")
```
dans le commit suivant --> : [commit](https://github.com/Cyrilsch3/parking-magique/commit/c7ea1171247846f8d7b383187ae029c86cb67a14)


- *filtres et maps* :  
--> dans le code ajouter suivant : 
```python
        for row in rows:
            message = " | ".join(map(str, row))
            print(f"Données : {message}")
```
Ajouter lors du commit :  * [commit](https://github.com/Cyrilsch3/parking-magique/commit/6a3565658bc9ea25fcef6f889836c021d6a8f706)
j'utilise la fonction map afin de parcourir le Tuple et de  ensuite le transformer en liste

- *fonctions lambda*  
- *générateurs (hors property)*  
- *décorateurs*  
--> ici dans le prochain commit j'ai mit du temps mais j'ai réussi a implémenté des décorateurs avec wrap pour sécuriser la DB (l'IA ma aider a mettre en place cette fonction car elle aborde des notions complexe et j'avais besoin d'aide: 
```python 
# ---------------- Décorateur pour sécuriser l'accès aux tables ----------------
def securiser_table(fonction):
    @wraps(fonction)
    def wrapper(table, *args, **kwargs):
        # Vérification du nom de table (lettres, chiffres, underscore)
        if not re.match(r"^[A-Za-z0-9_]+$", table):
            raise ErreurDansLaDB(f"Nom de table invalide : {table}")
        try:
            return fonction(table, *args, **kwargs)
        except sqlite3.Error as e:
            raise ErreurDansLaDB(f"Erreur SQLite lors de l'opération sur la table '{table}': {e}") from e
        except Exception as e:
            raise ErreurDansLaDB(f"Erreur inattendue lors de l'opération sur la table '{table}': {e}") from e
    return wrapper
```
[commit](https://github.com/Cyrilsch3/parking-magique/commit/7e46976a316542ed52d19bb128d907f5845c6002)
*→ Ajouter trois liens GitHub correspondant.*

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
* [commit](https://github.com/Cyrilsch3/parking-magique/blob/ec8222abdf8d5924c0a076c7958d78ab899c0bda/MVP.py)
ici les deux spécification pertinent ce trouvent dans : la fonction réserver qui ce trouve dans la casse Place; celle-ci renvoie true/false sur base du résultat :


```python 
    def occuper(self, voiture):
        """
        attribue cette place a une plaque de voiture donnée
        :parma voiture: la plaque d'imatriculation de l'abbonée qui l'occupe
        """
        if self.plaque_reservee and voiture != self.plaque_reservee:
            print(f"l'étage {self.etage}, Place {self.zone + self.numero} est reservée pour {self.plaque_reservee} !")
            print(f"Veuillez introduire une autre place pour vous garer !!")
            return False
        if not self.est_occupe:
            self.voiture = voiture
            self.est_occupe = True
            self.dateArrivee = datetime.today()
            print(f"voiture {voiture} garée a l'étage {self.etage}, place {self.numero}")
            return True
        else:
            print(f"L'étage {self.etage}, place {self.numero} est déjà occupée.")
            return False
``` 

Ici le commit de test unitaires lié au MVP 

* [commit](https://github.com/Cyrilsch3/parking-magique/commit/b2ab0361f71b472c04233a30fa347552071cee70)

et j'exécute ce code : 

```python
class TestPlace(unittest.TestCase):

    @patch("builtins.input", return_value="ABC-123")
    def test_occuper_place_libre_simule_input(self, mock_input):
        """
        Pré :
            - La place est libre (est_occupe = False)
        Post :
            - La place est occupée par la plaque entrée via l'input
            - est_occupe passe à True
        """
        # Arrange : créer une place libre
        p = Place(-1, 'A', '01', 'Compacte')

        # Pré : la place doit être libre
        self.assertFalse(p.est_occupe)
        self.assertIsNone(p.voiture)

        # Act : simuler l’input de la plaque pour occuper la place
        plaque = input("Entrer la plaque de la voiture : ").strip().upper()
        res = p.occuper(plaque)

        # Post : vérifications
        self.assertTrue(res)                     # La méthode retourne True
        self.assertTrue(p.est_occupe)            # La place est maintenant occupée
        self.assertEqual(p.voiture, "ABC-123")  # La voiture est bien celle entrée
```


---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet : Dans le Project j'ai servi a rallier les troupes, a nous organiser et a essayer de trouver de la structure dans le git le code et en générale, en demandant de l'indentation en créant de l'optimisation en réglé générale et en préparent la base de donnée*  
- *en pratique : j'ai optimisée le code et rendu moins lourd et plus pratique a lire, j'ai fait des test de mon côté que mon groupe a mit en pratique t mit tout le cadre pour essayer que le Project ce déroule bien.*  
- *dans l’organisation dans l'organisation j'ai lancer les membres du groupe et j'ai prévu l'avancement et dicter les deadlines. *

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*  les commits ont été fait via githubDesktop, et ont presque toujours un nom et une description ex : 
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/040bf8e77e5ba50abc96704374e45751fbf1d03b)
- *nombre de commits*  j'ai durant le project pu faire un totale de 60 commits 
- *utilisation de branches*  j'ai coder principalment dans le main dans la branche de la DB et dans le branche du Gaspard-MVP
- *autres éléments pertinents* j'ai pu ajouter un totale de 7000 lignes de codes et remplacer 5000 lignes j'ai fait de l'optimisation de de l'ajout (ces valeurs sont des valeurs avant que la base de donnée soit fini je penses que elle vont exploser avec le temps)  

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle* : 
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/7e46976a316542ed52d19bb128d907f5845c6002)
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés* : 
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/7e46976a316542ed52d19bb128d907f5845c6002)
- *Réalisation particulièrement intéressante* :
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/6a3565658bc9ea25fcef6f889836c021d6a8f706)
- *Explications claires et structurées* :
* [commit](https://github.com/Cyrilsch3/parking-magique/commit/cca2e82003036419d99354b5ef16773882ab0f00)
- *Description sous forme de User Story* :
* [User story / epic](https://github.com/Cyrilsch3/parking-magique/wiki/User_Epic.md)

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
Une base de donnée a été crée voici le lien des différent commits que j'ai pu faire : 

--> * [commit](https://github.com/Cyrilsch3/parking-magique/commit/6a3565658bc9ea25fcef6f889836c021d6a8f706)

--> * [commit](https://github.com/Cyrilsch3/parking-magique/commit/727224775fa94b9a520186939282b7aed82a801b)

--> * [commit](https://github.com/Cyrilsch3/parking-magique/commit/473fc059afe3f2b8a2970ae04c93b9b4b414b7de)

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

*Dernière mise à jour : [20/12/2025]*
