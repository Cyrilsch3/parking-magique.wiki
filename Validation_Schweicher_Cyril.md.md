# Validation individuelle

---

## Nom de l’étudiant
*Schweicher Cyril*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*En parallèle du cahier des charges de Gaspard, j'ai moi aussi crée un cahier des charges. Cependant, celui-ci me paraissait incomplet et donc, en me basant sur le modèle complet d'un cahier des charges qui se trouve dans le cours, mon ancien cahier des charges et celui de Gaspard, j'en ai rédigé un plus complet.*
  
*Le reste du groupe à été chargé de relire et de corriger derrière moi pour être sur que notre cahier des charges était bien complet.*  

[lien cahier des charges](https://github.com/Cyrilsch3/parking-magique/blob/main/Brick_brack/Cahier%20des%20charge1.docx.pdf)

C'est le reste du groupe qui à été chargé de poser les questions au client et j'ai relu la conversation puis poser certaine question supplémentaire à ce dernier pour pouvoir rédiger le cahier des charges.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
Le diagramme UML à été réalisé en groupe, durant un appel. Ma partie à été celle de la classe abonnement.

Nous sommes arrivés au résultat suivant : 

<img width="524" height="958" alt="image" src="https://github.com/user-attachments/assets/ba088ebc-9c7b-4f73-9391-a82f1880c5cd" />
 

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté objet : définir, instancier et utiliser.*
  
*J'ai été chargé de définir la classe tarif dans notre fichier de class (les_classes.py). Cette class à par la suite été modifiée et améliorer par les autres membres du groupe pour subvenir au fonctionnalité du programme.*

[Commit de la class tarif](https://github.com/Cyrilsch3/parking-magique/commit/331c5b9e32b7b0a1b920c9acf13b20cbbb5a5cd6)

Les instances de la class on été définie comme sur l'image ci-dessous : 

<img width="240" height="136" alt="image" src="https://github.com/user-attachments/assets/3a61ffe8-774f-4793-af53-cdb86c603da0" />

Dans la class parking, j'ai aussi créer certaine méthode comme lister_place_abo qui renvoie une liste de toutes les plaques des abonnées (ligne 53)

<img width="341" height="77" alt="image" src="https://github.com/user-attachments/assets/a93fe3fd-6127-4762-8827-f106b2a821a7" />

Retrouver_id qui retrouve l'id d'un abonné sur base de sa plaque (ligne 58)

<img width="496" height="119" alt="image" src="https://github.com/user-attachments/assets/2268c46e-a480-4b69-aeb7-41d2a0d33050" />

Ou encore allonger_abonnement qui cherche un abonné sur base de son id pour lui ajouter le nombre de mois souhaité à la durée de son abonnement, en renvoyant un message de validation ou un message d'erreur si il y'en a une. (ligne 63)

<img width="696" height="340" alt="image" src="https://github.com/user-attachments/assets/63b50521-024c-4a93-b773-cfca1a805775" />

[commit](https://github.com/Cyrilsch3/parking-magique/commit/e8d788ada8ac48cc5c85e32f0671dbcb1f569c76)

J'ai ensuite utiliser ces méthodes et ces instances dans le fichier console et dans le GUI. Dans l'exemple ci-dessous, j'appel la méthode prolonger_abonnement dans la console dans le menu abonnement :

<img width="610" height="118" alt="image" src="https://github.com/user-attachments/assets/4e7da668-fa2d-4b3b-aee1-25eac566ccce" />

[ligne 203 - 208](https://github.com/Cyrilsch3/parking-magique/commit/8bcd47c9b3cb5310b62da1d009b937ec61e98ec4)


### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
*Toujours pour la class tarif, j'ai utilisé plusieurs setter. Cela à permit d'éviter des encodages incorrecte comme des tarifs négatifs par exemple : 

<img width="287" height="72" alt="image" src="https://github.com/user-attachments/assets/333ea690-8c48-41f0-9ab5-b3d916da4b9e" />

La valeur entrée passait dans la méthode _vérif qui s'assurait que la valeur entrée était bien un nombre positif. 

Je n'ai pas utilisé de getter car ils me paraissait inutile pour cette class vu que aucune méthode ne modifiait directement la valeur et si cela était, fait, c'était vérifier par les setters.


[commit](https://github.com/Cyrilsch3/parking-magique/commit/331c5b9e32b7b0a1b920c9acf13b20cbbb5a5cd6
)

Les setters se trouvent dans le lien précédent au lignes : 112, 122, 130, 128, 145 et 153

### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  

*Manipulation de la liste de place libre pour créer un affichage en console de place par étage et par zone.*

[Ligne 192 à 201](https://github.com/Cyrilsch3/parking-magique/commit/b2abb98c0e47318443d485c9d8825772cdb65296
)

Puis amélioration de l'affichage pour le rendre plus clair et espacé : [lignes 193 à 211](https://github.com/Cyrilsch3/parking-magique/commit/b34c425610f860530e7fbc8a189aa25933a19674)

*Création d'une liste de place réservé par des abonnés existant et dont la date de validité est toujours bonne, pour ensuite les déduire à la liste de toutes les places pour n'obtenir que les places non occupées et valide dans la fonction places_libre : [lignes 64 - 75](https://github.com/Cyrilsch3/parking-magique/commit/b34c425610f860530e7fbc8a189aa25933a19674)*


### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
*J'ai définis une exception DateAbonnementInvalide que j'active lorsqu'un abonnement est crée avec une date de début qui est dans le passé. Je l'ai crée dans une classe puis l'ai intégré dans la console.

[Création de l'exception](https://github.com/Cyrilsch3/parking-magique/commit/d73c6b9f1782c1963ac77556a87d8870b145176c)

[Utilisation de l'exception (console)](https://github.com/Cyrilsch3/parking-magique/commit/aafeab94ccf105d175c518489ec2c5c5e10292a2)

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières*  
- *filtres et maps*  
- *fonctions lambda*  
- *générateurs (hors property)*  
- *décorateurs*  

*Utilisation de fonction lambda pour le tri des places par étages et par id

<img width="314" height="25" alt="image" src="https://github.com/user-attachments/assets/a808b760-1ecc-4bc5-964f-f96885b4654f" />


[ligne 193](https://github.com/Cyrilsch3/parking-magique/commit/b34c425610f860530e7fbc8a189aa25933a19674
)

Générateur qui parcours la liste des abonnés et trouve le premier abonnement correspondant à la plaque données (grâce à next):

<img width="474" height="20" alt="image" src="https://github.com/user-attachments/assets/b3571ec3-4e3e-45e4-98c0-a8b888a2f0b0" />


[ligne 156](https://github.com/Cyrilsch3/parking-magique/commit/9a79344f44f51a924fd42ed5b2841722e245740f
)

Utilisation de méthode (classmethod) : 

<img width="351" height="75" alt="image" src="https://github.com/user-attachments/assets/9129ae9c-1c2e-400d-8e9d-c433a541b0c3" />

[ligne 53, 57 et 63](https://github.com/Cyrilsch3/parking-magique/commit/e8d788ada8ac48cc5c85e32f0671dbcb1f569c76)

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
*Création de test unitaire pour les fonctions prolonger_abonnement et  modifier_abonnement. Au départ, ces derniers ressemblaient à ça : *[commit](https://github.com/Cyrilsch3/parking-magique/commit/e06d220967914e0efe365efc833659fa182fbf5d)*

Puis après en avoir parlé en classe avec le professeur, j'ai modifié mes pré/post et rajouter la simulation d'input dans le test grâce au module patch de Unitest.

<img width="593" height="217" alt="image" src="https://github.com/user-attachments/assets/0f231c66-ac51-438f-a4e3-27cacb609c90" />
<img width="839" height="199" alt="image" src="https://github.com/user-attachments/assets/217cd183-ddf9-4bc0-826a-b26f9307a888" />
<img width="674" height="235" alt="image" src="https://github.com/user-attachments/assets/0b02e4cc-b443-4fe7-936f-cc561dd2141d" />
<img width="773" height="179" alt="image" src="https://github.com/user-attachments/assets/3c320b0f-cf19-494c-a4d3-9cddff8f08ca" />

[Voici le commit des test unitaires précédent](https://github.com/Cyrilsch3/parking-magique/commit/c3fe4b2d7aa5c446ec2806013eafa26601e3ee9f)

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  

- *Contribution au développement, aux tests, à la création de la console et à la réflexion autour des foncti onnalités du parking.* 
 
- *Participation à la répartition des tâches via diverse réunion, à la coordination au sein du groupe et à la structure globale du projet.*

- *Création d'un cahier des charges, puis vu que Gaspard avait fait le sien de son côté, j'ai mis les deux ensembles en suivant l'exemple du 'Cahier des charges modèle officiel' qui se trouve dans le cours.*

- *Création de l'interface en ligne de commande, le menu et les différentes fonction qui vont y être associées sans implémenter les classes au début. Puis j'ai implémenter toutes la partie abonnement dans le menu en console (création/modif/prolongation)*

- *Création du diagramme UML en groupe dont ma partie à été celle de la classe abonnement*

- *Création de la classe tarif, définition des instances et des différentes méthodes qui la compose*

- *Pour le GUI, il à d'abord été généré par l'usage de l'IA (chatgpt) puis j'ai été chargé d'améliorer la partie abonnement dans ce dernier.*

Au niveau de l'organisation : 

- *Nous avons fait régulièrement des appels de groupes ou nous travaillons en même temps ou d'autre ou on s'attribue des taches à accomplir avant une échéance. Ces appels se faisaient sur discord ou nous avons créer un groupe spécialement pour le projet.

- Mon apport personnel au niveau de l'organisation à été que j'ai proposé certain appel, ainsi que définit certains points à attribuer aux autres membres du groupe. J'ai aussi proposé mon aide quand un membre avait du mal avec un certain point et je l'ai aider à le réaliser.*



### 10. Séance 3 — Git
*Expliquer votre usage de Git :* 
 
- *format de noms de commits*

Nom des commit en fonction du rôle de celui-ci, accompagné par un message expliquant brièvement les ajouts/modifications réalisé.

- *nombre de commits*  

Commit réguliers tout au long du projet. nombres : 36

- *utilisation de branches* 

Utilisation de la branche main. Nous nous sommes organisé autour de celle-ci pour ne pas générer d'erreur. 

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

-*Première version de la console (non implémentée au début par les classes). Juste la logique de [celle-ci](https://github.com/Cyrilsch3/parking-magique/commit/2d04c42f65fa1e081d93214af7330be2da42f0ca).*

-*Gestion de tout le processus pour la gestion d'un abonnement (modification/prolongation/[création](https://github.com/Cyrilsch3/parking-magique/commit/84048ae574cfa0b5bccceb67dcb690c9118bd1b1))*

[Prolongation abonnement + suite de création d'abonnement](https://github.com/Cyrilsch3/parking-magique/commit/8bcd47c9b3cb5310b62da1d009b937ec61e98ec4)

-*Ajout d'une date de début pour la création d'un abonnement + affichage des prix en conséquence : [commit](https://github.com/Cyrilsch3/parking-magique/commit/a387ffcdb086adad403218f36e4a438ecf344e60)*

*Dernière mise à jour : [20-12-25]*