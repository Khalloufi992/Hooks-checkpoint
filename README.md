# 🎬 Movie App - React Hooks Checkpoint

## 📌 Description

Ce projet est une application web de films développée avec **React.js** dans le cadre d'un checkpoint sur l'utilisation des **React Hooks**.

L'objectif est de créer une application permettant d'afficher une liste de films ou séries préférés, d'ajouter de nouveaux films et de filtrer les résultats selon le **titre** et la **note (rating)**.

Ce projet permet de pratiquer la gestion de l'état avec les Hooks React, notamment `useState`.

---

## ✨ Fonctionnalités

L'utilisateur peut :

* 🎥 Afficher une liste de films.
* ➕ Ajouter un nouveau film.
* 🔎 Filtrer les films par :

  * titre ;
  * note minimale.
* ⭐ Afficher les informations de chaque film :

  * titre ;
  * description ;
  * image/poster ;
  * rating.

---

## 🧩 Composants React

L'application est organisée avec les composants suivants :

### 🎬 MovieCard

Responsable de l'affichage d'un film individuel avec :

* Poster du film.
* Titre.
* Description.
* Note.

### 📋 MovieList

Permet d'afficher la liste complète des films.

### 🔍 Filter

Permet à l'utilisateur de filtrer les films selon :

* Le titre.
* La note.

---

## 🛠️ Technologies utilisées

* React.js
* React Hooks
* JavaScript (ES6+)
* JSX
* CSS3
* HTML5
* Node.js
* npm

---

## 📁 Structure du projet

```text
Hooks-checkpoint/
│── public/
│── src/
│   ├── components/
│   │   ├── MovieCard.jsx
│   │   ├── MovieList.jsx
│   │   └── Filter.jsx
│   │
│   ├── App.js
│   ├── index.js
│   ├── App.css
│   └── data.js
│
│── package.json
└── README.md
```

---

## 🚀 Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/Khalloufi992/Hooks-checkpoint.git
```

### 2. Accéder au dossier du projet

```bash
cd Hooks-checkpoint
```

### 3. Installer les dépendances

```bash
npm install
```

### 4. Lancer l'application

```bash
npm start
```

L'application sera disponible sur :

```text
http://localhost:3000
```

---

## 📚 Concepts React utilisés

* Functional Components
* React Hooks
* `useState`
* Props
* Component Composition
* Conditional Rendering
* Event Handling
* Array Methods (`map`, `filter`)

---

## 🎯 Objectifs pédagogiques

Ce projet permet de pratiquer :

* La création de composants React.
* La gestion de l'état avec les Hooks.
* Le passage de données avec les props.
* La manipulation des tableaux d'objets.
* Le filtrage dynamique des données.
* La création d'une interface interactive.

---

## 📦 Structure des données d'un film

Chaque film contient :

```javascript
{
  title: "Movie Title",
  description: "Movie description",
  posterURL: "Image URL",
  rating: 5
}
```

---

## 📸 Aperçu

L'application affiche une collection de films sous forme de cartes. L'utilisateur peut ajouter de nouveaux films et utiliser les filtres pour rechercher rapidement un film selon son titre ou sa note.

---

## 👨‍💻 Auteur

**Anouar Khalloufi**

* GitHub : https://github.com/Khalloufi992
* Projet : https://github.com/Khalloufi992/Hooks-checkpoint

---

## 📄 Licence

Ce projet a été réalisé dans le cadre d'un apprentissage React Hooks et est destiné à un usage éducatif.
