# Portfolio Personnel - Julien Paquet

## 📋 Contexte du Projet

Ce projet a été réalisé dans le cadre du cours **Web Principes de Base** à l'IETC (Bachelier en Informatique - 2ème année). Il s'agit d'un site web statique développé en HTML et CSS pur, sans framework, conformément au cahier des charges fourni.

## 🎯 Objectifs Pédagogiques

Ce projet met en pratique les compétences suivantes :
- Structuration sémantique HTML5
- Mise en page avec Flexbox et CSS Grid
- Responsive Design (Mobile First)
- Organisation et architecture CSS
- Accessibilité web
- Formulaires HTML

## 🌐 Structure du Site

Le site est composé de **5 pages** :

1. **Accueil** (`index.html`) - Présentation générale
2. **À propos** (`about.html`) - Parcours professionnel et formation avec timeline interactive
3. **Projets** (`projects.html`) - Portfolio de projets réalisés
4. **Compétences** (`skills.html`) - Stack technique organisée par catégories
5. **Contact** (`contact.html`) - Formulaire de contact et informations

## 📁 Architecture du Projet

```
portfolio/
├── index.html              # Page d'accueil
├── about.html              # Page à propos
├── projects.html           # Page projets
├── skills.html             # Page compétences
├── contact.html            # Page contact
├── css/
│   ├── style.css          # Styles globaux et variables CSS
│   ├── about.css          # Styles spécifiques page About
│   ├── projects.css       # Styles spécifiques page Projets
│   ├── skills.css         # Styles spécifiques page Compétences
│   └── contact.css        # Styles spécifiques page Contact
├── images/
│   └── logo.svg           # Logo du site
└── README.md              # Documentation du projet
```

## 🛠️ Technologies Utilisées

- **HTML5** - Structure sémantique
- **CSS3** - Stylisation et mise en page
  - Flexbox pour les layouts flexibles
  - CSS Grid pour les grilles de contenu
  - Media Queries pour le responsive
  - Variables CSS pour la cohérence des couleurs
  - Transitions et animations CSS

## ✅ Conformité au Cahier des Charges

### Structure HTML (5/5 pages)
- ✅ 5 pages HTML complètes
- ✅ Navigation cohérente sur toutes les pages
- ✅ Lien actif visuellement identifié

### Sémantique HTML
- ✅ `<header>` pour l'en-tête
- ✅ `<nav>` pour la navigation
- ✅ `<main>` pour le contenu principal
- ✅ `<section>` pour structurer le contenu
- ✅ `<footer>` pour le pied de page
- ✅ Hiérarchie des titres (h1-h6) respectée
- ✅ Attributs `alt` sur toutes les images

### Mise en Page
- ✅ **Flexbox** : Navigation, grilles de contenu, layouts de sections
- ✅ **CSS Grid** : Grille de projets, grille de compétences

### Formulaire de Contact
- ✅ Champ texte (Nom complet)
- ✅ Champ email
- ✅ Liste déroulante (Sujet)
- ✅ Zone de texte (Message)
- ✅ Labels appropriés avec attributs `for`
- ✅ Validation HTML5 avec `required`
- ✅ Placeholders informatifs
- ✅ Bouton de soumission stylisé

### Responsive Design
- ✅ **Mobile** (< 768px) : Layout 1 colonne, navigation adaptée
- ✅ **Tablette** (768px - 1024px) : Layout optimisé
- ✅ **Desktop** (> 1024px) : Layout complet
- ✅ Media queries avec 3 breakpoints
- ✅ Timeline responsive sur la page About

### Organisation CSS
- ✅ Fichiers CSS externes séparés par page
- ✅ Pas de styles inline
- ✅ Variables CSS pour cohérence visuelle

## 🎨 Fonctionnalités Principales

### Design
- Palette de couleurs professionnelle (fond sombre, jaune accent)
- Typography moderne (Segoe UI)
- Cartes avec effets hover
- Transitions fluides

### Page About
- Timeline verticale interactive
- Alternance gauche/droite sur desktop
- Timeline centrée sur mobile
- Affichage chronologique du parcours

### Page Projets
- Grille responsive de cartes projets
- Tags de technologies
- Effets hover élégants

### Page Compétences
- Organisation par catégories (Backend, Frontend, Bases de données, Outils)
- Présentation factuelle sans barres de progression
- Tags interactifs

### Page Contact
- Formulaire stylisé et accessible
- Sections informations et formulaire
- Layout responsive en 2 colonnes (desktop) / 1 colonne (mobile)

## 📱 Compatibilité

Le site est compatible avec :
- ✅ Chrome / Edge (dernières versions)
- ✅ Firefox (dernières versions)
- ✅ Safari (dernières versions)
- ✅ Smartphones iOS et Android
- ✅ Tablettes

## 🚀 Comment Visualiser le Site

1. Téléchargez ou clonez ce dépôt
2. Ouvrez le fichier `index.html` dans votre navigateur
3. Ou utilisez un serveur local (Live Server, http-server, etc.)

## 👨‍💻 Auteur

**Julien Paquet**  
Étudiant en Bachelier Informatique - Orientation Développement d'Applications  
IETC - 2ème année (Cours du soir)

## 📝 Notes de Développement

### Points d'attention
- Le site est entièrement statique (pas de backend)
- Le formulaire de contact n'envoie pas réellement d'email (action="#")
- Les images de projets peuvent être remplacées par vos propres visuels

### Améliorations Futures Possibles
- Ajout d'animations plus complexes
- Intégration d'un backend pour le formulaire
- Ajout d'un portfolio d'images
- Version multilingue

## 📄 Licence

Ce projet est réalisé dans un cadre académique pour l'IETC.

---

**Projet réalisé en 2025** - Web Principes de Base - IETC
