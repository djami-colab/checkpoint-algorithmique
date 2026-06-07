# Analyse d’une phrase (Algorithme)

## Description

Ce projet consiste à écrire un algorithme qui lit une phrase se terminant par un point (`.`) caractère par caractère, puis calcule :

- La longueur de la phrase (nombre de caractères)
- Le nombre de mots dans la phrase (mots séparés par un seul espace)
- Le nombre de voyelles dans la phrase

---

##  Fonctionnement

L’algorithme lit la phrase caractère par caractère jusqu’à rencontrer le point final `.`.

Trois compteurs sont utilisés :

- `longueur` : compte le nombre total de caractères
- `nbMots` : compte le nombre de mots
- `nbVoyelles` : compte le nombre de voyelles

Un indicateur logique (`dansMot`) permet de détecter le début d’un mot.

---

##  Logique de l’algorithme

1. Initialiser les compteurs à 0
2. Lire chaque caractère
3. Tant que le caractère n’est pas un point :
   - Incrémenter la longueur
   - Vérifier si le caractère est une voyelle
   - Détecter les débuts de mots
4. Afficher les résultats finaux

---

## 📊 Exemple

### Entrée :