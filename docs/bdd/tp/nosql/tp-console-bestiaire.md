---
sidebar_position: 0
title: TP Console - Le Bestiaire
description: TP MongoDB en console (mongosh) - créer, chercher, modifier et supprimer des documents
---

# TP Console MongoDB – Le Bestiaire

**Durée estimée : 3h**

## Objectif

Vous êtes le **gardien du Bestiaire** : la base de données qui recense tous les monstres du royaume.

Votre mission : interroger et entretenir ce bestiaire **uniquement avec la console MongoDB** (`mongosh`).

Le TP est découpé en **niveaux**. Chaque quête vous indique le **résultat attendu** : si vous ne trouvez pas le même, votre requête est fausse.

:::warning Règle du jeu

Toutes les quêtes se font **en console**, avec des commandes. L'interface graphique de Compass sert seulement à **vérifier** vos résultats.

:::

## Préparation

1. Ouvrir **MongoDB Compass** et se connecter à `mongodb://localhost:27017`
2. Ouvrir la console : bouton **>_ MONGOSH** en bas de la fenêtre
3. Se placer dans la base `bestiaire`

Copier-coller ensuite ce jeu de données dans la console :

```js
db.monsters.insertMany([
  { name: "Gobelin", type: "humanoïde", level: 2, hp: 30, habitat: "forêt", weaknesses: ["feu"], stats: { attack: 8, defense: 3 }, loot: ["dague", "pièce"], boss: false },
  { name: "Loup des neiges", type: "bête", level: 5, hp: 60, habitat: "montagne", weaknesses: ["feu"], stats: { attack: 14, defense: 6 }, loot: ["fourrure"], boss: false },
  { name: "Slime vert", type: "gelée", level: 1, hp: 15, habitat: "marais", weaknesses: ["glace", "feu"], stats: { attack: 3, defense: 1 }, loot: ["gelée"], boss: false },
  { name: "Golem de pierre", type: "élémentaire", level: 12, hp: 300, habitat: "montagne", weaknesses: ["eau"], stats: { attack: 25, defense: 40 }, loot: ["pierre", "cristal"], boss: false },
  { name: "Spectre", type: "mort-vivant", level: 9, hp: 90, habitat: "ruines", weaknesses: ["lumière"], stats: { attack: 20, defense: 5 }, loot: ["ectoplasme"], boss: false },
  { name: "Araignée géante", type: "bête", level: 6, hp: 70, habitat: "forêt", weaknesses: ["feu"], stats: { attack: 16, defense: 8 }, loot: ["soie", "venin"], boss: false },
  { name: "Squelette", type: "mort-vivant", level: 4, hp: 40, habitat: "ruines", weaknesses: ["lumière"], stats: { attack: 10, defense: 6 }, loot: ["os"], boss: false },
  { name: "Hydre des marais", type: "dragon", level: 18, hp: 600, habitat: "marais", weaknesses: ["feu"], stats: { attack: 45, defense: 30 }, loot: ["écaille", "croc"], boss: true },
  { name: "Élémentaire de feu", type: "élémentaire", level: 10, hp: 120, habitat: "volcan", weaknesses: ["eau", "glace"], stats: { attack: 30, defense: 10 }, loot: ["braise"], boss: false },
  { name: "Troll", type: "humanoïde", level: 11, hp: 250, habitat: "montagne", weaknesses: ["feu", "acide"], stats: { attack: 28, defense: 20 }, loot: ["massue"], boss: false },
  { name: "Liche", type: "mort-vivant", level: 20, hp: 450, habitat: "ruines", weaknesses: ["lumière"], stats: { attack: 50, defense: 25 }, loot: ["grimoire", "couronne"], boss: true },
  { name: "Sanglier", type: "bête", level: 3, hp: 45, habitat: "forêt", weaknesses: [], stats: { attack: 9, defense: 5 }, loot: ["viande", "fourrure"], boss: false },
  { name: "Dragon rouge", type: "dragon", level: 25, hp: 900, habitat: "volcan", weaknesses: ["glace"], stats: { attack: 70, defense: 50 }, loot: ["écaille", "or"], boss: true },
  { name: "Kobold", type: "humanoïde", level: 2, hp: 25, habitat: "grotte", weaknesses: ["lumière"], stats: { attack: 6, defense: 2 }, loot: ["pièce"], boss: false },
  { name: "Champignon toxique", type: "plante", level: 3, hp: 35, habitat: "marais", weaknesses: ["feu"], stats: { attack: 7, defense: 4 }, loot: ["spore"], boss: false }
])
```

:::tip Repartir de zéro

Vous avez tout cassé ? Videz la collection puis relancez l'`insertMany` :

```js
db.monsters.deleteMany({})
```

:::

## Niveau 1 – Exploration

| # | Quête | Résultat attendu |
|---|---|---|
| 1 | Afficher tous les monstres | 15 monstres |
| 2 | Compter les monstres | `15` |
| 3 | Afficher la fiche du **Troll** | 1 document |
| 4 | Afficher uniquement le **nom** et le **niveau** de tous les monstres, sans `_id` | 15 lignes, 2 champs |

## Niveau 2 – La traque

| # | Quête | Résultat attendu |
|---|---|---|
| 5 | Les monstres qui vivent dans la **forêt** | 3 : Gobelin, Araignée géante, Sanglier |
| 6 | Les monstres de niveau **10 ou plus** | 6 monstres |
| 7 | Les **bêtes** de niveau **inférieur à 5** | 1 : Sanglier |
| 8 | Combien de monstres sont **faibles au feu** ? | `7` |
| 9 | Les monstres des **ruines** ou du **volcan** (`$in`) | 5 monstres |
| 10 | Les monstres dont l'**attaque** est supérieure à 25 | 5 monstres |
| 11 | Les **boss** | 3 : Hydre des marais, Liche, Dragon rouge |
| 12 | Les monstres **mort-vivants** OU **faibles à la lumière** (`$or`) | 4 monstres |
| 13 | Les monstres qui peuvent laisser tomber une **écaille** | 2 : Hydre des marais, Dragon rouge |

:::tip Indice (quête 10)

`attack` est rangé dans l'objet `stats` : pensez à la **notation pointée**, entre guillemets.

:::

## Niveau 3 – Le classement

| # | Quête | Résultat attendu |
|---|---|---|
| 14 | Le **top 3** des monstres avec le plus de **points de vie** | Dragon rouge, Hydre des marais, Liche |
| 15 | Le monstre le plus **fragile** (le moins de points de vie) | Slime vert |
| 16 | Le nom et le niveau de tous les monstres, du plus **faible** au plus **fort** | Slime vert en premier, Dragon rouge en dernier |
| 17 | Les 5 monstres avec la meilleure **défense**, nom et défense uniquement | Dragon rouge en premier (50) |

## Niveau 4 – La forge

Ici, on **modifie** le bestiaire. Vérifiez chaque modification avec un `find`.

| # | Quête | Résultat attendu |
|---|---|---|
| 18 | Ajouter **un monstre de votre invention** (avec tous les champs) | 16 monstres |
| 19 | Le **Gobelin** a gagné en expérience : +1 niveau | Gobelin niveau 3 |
| 20 | Le **Squelette** peut maintenant laisser tomber une **clé rouillée** | `loot` : os, clé rouillée |
| 21 | Le **Slime vert** n'est plus faible à la **glace** | `weaknesses` : feu |
| 22 | Tous les **mort-vivants** gagnent **50 points de vie** | `modifiedCount: 3` |
| 23 | Ajouter le champ `danger: "extrême"` à tous les monstres de niveau **15 ou plus** | `modifiedCount: 3` |

## Niveau 5 – Le grand ménage

| # | Quête | Résultat attendu |
|---|---|---|
| 24 | Supprimer le monstre que **vous** avez créé | `deletedCount: 1` |
| 25 | Supprimer tous les monstres de niveau **inférieur à 3** | `deletedCount: 2` |

:::warning Avant de supprimer

Testez **toujours** votre filtre avec un `find` avant un `deleteMany`.

Quête 25 : pourquoi le Gobelin n'est-il **pas** supprimé ?

:::

## Boss final – Les statistiques

Avec `aggregate` et `$group` :

1. Le **nombre de monstres** par **type**
2. Le **niveau moyen** des monstres par **habitat** (`$avg`)
3. Le **total de points de vie** par **habitat**, trié du plus grand au plus petit

:::tip Indice

```js
db.monsters.aggregate([
  { $group: { _id: "$type", total: { $sum: 1 } } }
])
```

:::

## Bonus

- Les monstres qui ont **exactement 2** faiblesses (`$size`)
- Les monstres qui n'ont **aucune** faiblesse
- Créer une collection `heroes` et y insérer **votre équipe** d'aventuriers : qui est le plus fort ?
