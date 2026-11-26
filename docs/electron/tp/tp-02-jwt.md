---
sidebar_position: 2
---

# TP Articles Electron (Partie 2)

> **Note :** Avant de démarrer ce TP, il convient d'avoir terminé la **Partie 1**.

**Durée estimée : 3h30**

## Énoncé

Ajouter l'**authentification JWT** à l'application :

- Une page d'**inscription**
- Une page de **connexion**
- **Sécuriser** l'ajout, la modification et la suppression d'un article

La liste et le détail des articles restent **publics**.

## Routes d'authentification

| Méthode | Route | Body | Codes |
|---|---|---|---|
| **POST** | `/signup` | `email`, `password`, `passwordConfirm`, `pseudo`, `cityCode`, `city`, `phone` | `200`, `712`, `713` |
| **POST** | `/login` | `email`, `password` | `200`, `768` |

| Code | Signification |
|---|---|
| `712` | Email déjà utilisé, ou confirmation du mot de passe différente |
| `713` | Champ(s) manquant(s) |
| `768` | Email ou mot de passe incorrect |
| `740` | Aucun token envoyé |
| `756` | Token invalide ou expiré |

En cas de succès, `/login` renvoie le token directement dans `data` :

```json
{
  "code": "200",
  "message": "Vous êtes connecté(e)",
  "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

Le token est valable **1 heure**.

:::info Comptes de test

| Email | Mot de passe |
|---|---|
| `isaac@gmail.com` | `password` |
| `tata@gmail.com` | `123456` |

:::

## Étape 1 : Sécuriser l'API

Pour l'instant, **n'importe qui** peut créer, modifier ou supprimer un article.

L'API contient déjà un middleware qui vérifie le token : `middlewareVerifyToken` (dans `core/middlewares.js`).
Il est utilisé sur la route `GET /messages` : inspirez-vous-en.

Dans `articles/articles-routes.js`, l'appliquer sur :

- **POST** `/articles/save`
- **DELETE** `/articles/:id`

:::tip Rappel

```js
router.get("/", middlewareVerifyToken, async (request, response) => { ... })
```

:::

Vérifier avec **Postman** :

| Test | Résultat attendu |
|---|---|
| `POST /articles/save` sans token | code `740` |
| `POST /articles/save` avec `Authorization: Bearer abc` | code `756` |
| `POST /articles/save` avec un vrai token | code `200` |
| `GET /articles` sans token | code `200` |

## Étape 2 : Inscription

Créer un composant `Signup.vue` (route `/signup` par exemple) avec les champs : email, pseudo, mot de passe, confirmation, code postal, ville, téléphone.

- Envoyer le formulaire à `POST /signup`
- Afficher le `message` de l'API
- Si le code est `200`, rediriger vers la page de connexion

## Étape 3 : Connexion

Créer un composant `Login.vue` (route `/login` par exemple) avec : email, mot de passe.

- Envoyer les identifiants à `POST /login`
- Si le code est `768`, afficher le message de l'API
- Si le code est `200`, **sauvegarder le token** puis rediriger vers la liste

:::tip Sauvegarder le token

```js
localStorage.setItem('token', responseJson.data)
```

:::

## Étape 4 : Envoyer le token

Pour l'ajout, la modification et la suppression, envoyer le token dans le header :

```js
headers: {
  'Content-Type': 'application/json',
  'Authorization': `Bearer ${localStorage.getItem('token')}`
}
```

**Test :** une fois connecté, l'ajout, la modification et la suppression fonctionnent à nouveau.

## Étape 5 : Session expirée

Si l'API répond avec le code `740` ou `756` :

- Supprimer le token
- Rediriger vers la page de connexion
- Afficher le message de l'API

:::tip Tester

Modifiez le token dans le `localStorage` (DevTools → Application) : l'API répondra `756`.

:::

## Étape 6 : Adapter l'interface

| | Non connecté | Connecté |
|---|---|---|
| Liste et détail | Visibles | Visibles |
| Boutons Ajouter / Modifier / Supprimer | Masqués | Visibles |
| Menu (`App.vue`) | « Connexion » / « Inscription » | « Déconnexion » |

- Utiliser `v-if` pour afficher ou masquer les éléments selon la présence du token
- Le bouton **Déconnexion** supprime le token et redirige vers la liste

## Bonus

- Empêcher l'accès aux pages du formulaire sans être connecté (`router.beforeEach`)
- Regrouper tous les appels à l'API (et l'ajout du token) dans un seul fichier
- Afficher l'email de l'utilisateur connecté dans le menu
