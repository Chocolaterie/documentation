---
sidebar_position: 10
---

# TP Article API (EXTRA Angular)

> **Note:** Avant de démarrer ce TP, il convient d’avoir suivi les vidéos des modules 1 à 4 et d’avoir réalisé les TP proposés.

**Durée Estimée : Indeterminée**

## Enonce

- Créer une app Angular
- Ajouter une page angular qui affiche la liste des articles
- l'url de l'api sera : `http://localhost:3000/articles`
- Créer le model (classe) **Article**

:::warning Attention !

L'appli Angular est totalement séparé du projet NodeJS (un autre Dossier)

:::

## Etape 2

Un formulaire **Angular** pour ajouter **Article** depuis ton **API NodeJS**

## Etape 3

Ajouter un bouton **Supprimer** dans ta liste d'articles pour :
- Supprimer un article
- Re-envoyer les articles aprés suppressions


## Etape 4

Ajouter une boite de dialogue qui s'affiche à chaque traitement d'API pour bloquer l'écran

## Étape 5

### Ajouter une page de connexion (Login)

Créer une page de connexion qui fera appel au back-end d'authentification de l'API afin de récupérer un token.

#### Login (sans design)

Lorsque la connexion fonctionne :
- Le token doit être stocké dans le front-end (Local Storage d'Angular).
- L'utilisateur doit être redirigé vers la page d'accueil (liste des articles).

#### Améliorer la présentation de la page Login

Pour gagner du temps, vous pouvez utiliser un template provenant d'un framework CSS.

Exemple :
- [Template Login – GitHub](https://github.com/zzseba78/Kick-Off/blob/master/login-dark.html)
- [Aperçu du template](https://zzseba78.github.io/Kick-Off/login-dark.html)

### Habilitations

Désormais, l'utilisateur doit être connecté pour pouvoir ajouter, modifier ou supprimer un article.

Comme dans la démonstration, il faut créer une route dans le back-end permettant de vérifier la validité du token.

Le front-end devra appeler cette route afin de vérifier que le token stocké dans le Local Storage est toujours valide.

- Si le token n'est pas valide, afficher une fenêtre popup.
- Si le token est valide, autoriser la navigation vers la page souhaitée.

### Migration MongoDB

Désormais, les adresses e-mail et les mots de passe doivent être stockés dans la base de données.

Créer une collection `users` dans MongoDB contenant les champs suivants :

- `_id`
- `email`
- `password` (non chiffré)

Il n'y a pas de fonctionnalité d'inscription. Les faux comptes utilisateurs doivent être ajoutés directement dans la base de données.
