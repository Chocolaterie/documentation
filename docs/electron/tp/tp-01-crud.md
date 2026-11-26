---
sidebar_position: 1
---

# TP Articles Electron (Partie 1)

> **Note :** Avant de démarrer ce TP, il convient d'avoir suivi le cours et la démo Electron + Vue.

**Durée estimée : 3h30**

## Énoncé

Vous allez créer une application **desktop Electron + Vue** permettant de gérer des articles.

Le back-end est fourni : il s'agit de l'**API Article**. Vous ne développez que le **front**.

Fonctionnalités attendues :

- Page de **liste** des articles
- Page de **détail** d'un article
- **Ajouter / modifier** un article
- **Supprimer** un article

:::warning Attention !

Le projet Electron est **totalement séparé** du projet de l'API (un autre dossier).

:::

## L'API Article

```bash
git clone https://github.com/Chocolaterie/ApiArticle.git
cd ApiArticle
npm install
npm start
```

- L'API est disponible sur `http://localhost:3000`
- La documentation Swagger est disponible sur `http://localhost:3000/api-docs`

:::info Données en mémoire

L'API n'a pas de base de données : chaque redémarrage remet les articles à leur état initial.

:::

### Format des réponses

```json
{
  "code": "200",
  "message": "La liste des articles a été récupérée avec succès !",
  "data": [ ... ]
}
```

- `code` : code métier (`"200"` = succès)
- `message` : message du traitement, à afficher à l'utilisateur
- `data` : les données (`null` si aucune)

:::danger Important

L'API renvoie **toujours** un statut HTTP `200`, même en cas d'erreur : c'est le champ **`code`** qu'il faut tester.

:::

### Routes

| Méthode | Route | Body | Codes |
|---|---|---|---|
| **GET** | `/articles` | – | `200` |
| **GET** | `/articles/:id` | – | `200`, `721` (introuvable) |
| **POST** | `/articles/save` | Article (avec ou sans `id`) | `200` |
| **DELETE** | `/articles/:id` | – | `200`, `721` (introuvable) |

### Article

```json
{
  "id": "1",
  "title": "Premier article",
  "desc": "Contenu de l'article",
  "author": "Isaac",
  "imgPath": "https://..."
}
```

:::tip Ajouter ou modifier ?

`POST /articles/save` gère les deux cas :

- **sans** `id` → création
- **avec** un `id` existant → modification

:::

## Étape 1 : Créer le projet

Créer un projet **Electron + Vue + Vue Router**, comme dans la démo.

Chaque page est un **composant Vue** associé à une **route**. Exemple de découpage (libre) :

```
src/
├── main.js
├── preload.js
├── renderer.js
├── router/
│   └── index.js
└── vue/
    ├── App.vue
    ├── ArticleList.vue
    ├── ArticleDetail.vue
    └── ArticleForm.vue
```

| Route | Composant |
|---|---|
| `/` | `ArticleList.vue` |
| `/article/:id` | `ArticleDetail.vue` |
| `/article-form` | `ArticleForm.vue` (ajout) |
| `/article-form/:id` | `ArticleForm.vue` (modification) |

:::info Rappel

Dans Electron, Vue Router doit utiliser `createWebHashHistory()`.

:::

## Étape 2 : Liste des articles

- Récupérer les articles via `GET /articles` au chargement du composant (`onMounted`)
- Stocker la liste dans un `ref` et l'afficher avec `v-for` : image, titre, auteur
- Afficher le `message` de l'API
- Un lien **Ajouter un article** (`router-link`)

:::tip Rappel (démo)

```js
const articles = ref([])

onMounted(async () => {
  const res = await fetch('http://localhost:3000/articles')
  const responseJson = await res.json()
  articles.value = responseJson.data
})
```

:::

## Étape 3 : Détail d'un article

Un clic sur un article ouvre son détail (`router-link` vers `/article/:id`).

- Récupérer l'article via `GET /articles/:id`
- Afficher : image, titre, auteur, contenu
- Un bouton **Retour**
- Si le code est `721`, afficher le message de l'API (`v-if`)

:::tip Récupérer l'id dans la route

```js
import { useRoute } from 'vue-router'

const route = useRoute()
const id = route.params.id
```

:::

## Étape 4 : Ajouter / modifier un article

Un **seul composant** pour les deux cas : titre, auteur, contenu, image.

- Les champs sont liés avec `v-model`
- **Ajout** (`/article-form`) : envoyer l'article **sans `id`** à `POST /articles/save`
- **Modification** (`/article-form/:id`) : accessible depuis le détail, formulaire **pré-rempli**, envoyer l'article **avec son `id`**
- Afficher le `message` de l'API
- Si le code est `200`, revenir à la liste

:::tip Changer de page depuis le code

```js
import { useRouter } from 'vue-router'

const router = useRouter()
router.push('/')
```

:::

:::tip Envoyer du JSON

```js
const res = await fetch('http://localhost:3000/articles/save', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(article)
})
```

:::

## Étape 5 : Supprimer un article

Ajouter un bouton **Supprimer** (dans la liste ou le détail).

- Demander une **confirmation** avant de supprimer
- Supprimer via `DELETE /articles/:id`
- Afficher le `message` de l'API
- Mettre à jour la liste

## Bonus

- Afficher un **loader** pendant les appels à l'API
- Ajouter une **barre de recherche** pour filtrer les articles (`computed`)
- Créer un composant `ArticleCard.vue` réutilisable (`props`)
- Regrouper les appels à l'API dans un seul fichier (ex : `article-service.js`)
