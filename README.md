# CER-JO : suivi des entraînements d'athlètes

Programme en C, en mode console, qui gère les entraînements de cinq athlètes et produit des statistiques par épreuve.
Projet d'informatique de première année (MEF-1, groupe A) à CY Tech, mai 2024, sur le thème des Jeux olympiques.

## Fonctionnalités

- Afficher l'historique d'un athlète (Hari, Rayan, Amine, Dahmane, Hicham), lu dans son fichier `<nom>.txt`.
- Ajouter un entraînement : date vérifiée, épreuve (100m, 400m, 5000m, Marathon, Relay4x400m), temps et, pour le relais, position de 1 à 4. Un deuxième relais le même jour est refusé.
- Classer les athlètes d'une épreuve par temps moyen et afficher le top 1 à 5.
- Afficher, pour un athlète et une épreuve, les temps extrêmes et le temps moyen en secondes.
- Calculer la progression d'un athlète sur une épreuve entre deux dates.

Format d'une ligne de données : `AAAA-MM-JJ ; épreuve ; temps [; position]`, par exemple `2024-05-02 ; 100m ; 00h00m11.8s`.

## Points techniques

- Persistance en fichiers texte : un fichier par athlète, lu ligne à ligne (`fgets` + `sscanf`) et complété en mode ajout (`"a"`).
- Tri rapide récursif (partition de Lomuto) appliqué à la fois au tableau des temps moyens et au tableau des noms.
- Saisie contrôlée : les entrées sont lues comme des chaînes puis validées (`is_valid_integer`, `strtof` avec `endptr`). Les dates sont vérifiées jour par jour, années bissextiles comprises.
- Types dédiés `Time`, `Date`, `Training` et `Athlete` (`structures.h`), avec conversion des temps `XhYmZs` en secondes.
- Makefile en compilation séparée avec `-Wall -Wextra -Werror`.

## Stack

C (bibliothèque standard), gcc, make.

## Arborescence

```
main.c          menu et enchaînement des actions
function.c/.h   saisie, fichiers, statistiques, tri
structures.h    types Time, Date, Training, Athlete
*.txt           données des cinq athlètes
Makefile
Rapport, MEF-1 Groupe A.pdf
```

## Compilation et lancement

À lancer depuis la racine du dépôt, où se trouvent les fichiers `.txt` :

```sh
make        # produit l'exécutable ./exec
./exec
```

Sans make : `gcc main.c function.c -o program`, puis `./program`.

## Auteurs

D'après l'historique git : [@Samiabarhili](https://github.com/Samiabarhili) et [@simonhamelin](https://github.com/simonhamelin) (Makefile et corrections pour compiler sans avertissement, PR #1).
Le rapport `Rapport, MEF-1 Groupe A.pdf` décrit l'organisation du groupe.
