# 🎂 CardAI - Cartes d'Anniversaire Personnalisées par IA

Une application web de commerce électronique permettant de créer des cartes d'anniversaire personnalisées grâce à l'intelligence artificielle.

![CardAI](https://img.shields.io/badge/React-18.2-blue) ![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue) ![Tailwind](https://img.shields.io/badge/Tailwind-4.1-purple)

## 🌟 Fonctionnalités

- **Formulaire multi-étapes** : Saisie des informations du destinataire (prénom, âge, hobby, signature)
- **5 thèmes au choix** : Élégant, Festif, Nature, Moderne, Classique
- **Génération IA** : Création automatique d'images et de messages personnalisés
- **Options de commande** : Digital, imprimé, ou les deux
- **Panier d'achat** : Gestion complète des articles et quantités
- **Processus de paiement** : Formulaire sécurisé avec récapitulatif
- **Confirmation animée** : Page de confirmation avec effets de confettis
- **Design responsive** : Adapté à tous les écrans (mobile, tablette, desktop)

## 🏗️ Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  Frontend (UI)  │ ──▶ │   Backend (API)  │ ──▶ │  Services IA    │
│  Formulaire     │     │  Logique métier  │     │  Image + Texte  │
└─────────────────┘     └──────────────────┘     └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
   Saisie client           Traitement              Carte finale
   (âge, prénom,           des données             (image + texte)
    hobby, signature)
```

## 🚀 Installation et Démarrage

### Prérequis

- [Node.js](https://nodejs.org/) (version 18 ou supérieure)
- npm (inclus avec Node.js)

### Installation

1. **Cloner le dépôt**
```bash
git clone https://github.com/VOTRE-NOM-UTILISATEUR/cardai.git
cd cardai
```

2. **Installer les dépendances**
```bash
npm install
```

3. **Lancer en mode développement**
```bash
npm run dev
```

4. **Ouvrir le navigateur**
Allez sur [http://localhost:3000](http://localhost:3000)

### Build pour la production

```bash
npm run build
```

Les fichiers optimisés seront générés dans le dossier `dist/`.

## 🛠️ Technologies Utilisées

- **React 18** - Framework JavaScript pour l'interface utilisateur
- **TypeScript** - JavaScript typé pour plus de robustesse
- **Tailwind CSS 4** - Framework CSS pour le design
- **Framer Motion** - Animations fluides
- **Vite** - Outil de build ultra-rapide
- **Lucide React** - Icônes modernes
- **Canvas Confetti** - Effets de confettis

## 📁 Structure du Projet

```
src/
├── components/       # Composants réutilisables (Navbar, Footer)
├── context/          # Gestion d'état global (Panier)
├── pages/            # Pages de l'application
│   ├── HomePage.tsx
│   ├── CreatePage.tsx
│   ├── PreviewPage.tsx
│   ├── CartPage.tsx
│   ├── CheckoutPage.tsx
│   └── ConfirmationPage.tsx
├── services/         # Services (IA, Backend)
├── types/            # Définitions TypeScript
├── App.tsx           # Composant principal
├── main.tsx          # Point d'entrée
└── index.css         # Styles globaux
```

## 🎨 Parcours Utilisateur

1. **Page d'accueil** : Présentation du service et des tarifs
2. **Création** : Formulaire en 3 étapes (infos, thème, récapitulatif)
3. **Prévisualisation** : Visualisation de la carte générée
4. **Panier** : Gestion des articles et options
5. **Paiement** : Formulaire de commande sécurisé
6. **Confirmation** : Validation avec animation

## 📝 Scripts Disponibles

- `npm run dev` - Lance le serveur de développement
- `npm run build` - Crée une version optimisée pour la production
- `npm run typecheck` - Vérifie les types TypeScript

## 🚀 Déploiement

### Vercel (Recommandé)

1. Connectez-vous sur [vercel.com](https://vercel.com)
2. Importez votre dépôt GitHub
3. Vercel détecte automatiquement Vite et déploie

### Netlify

1. Connectez-vous sur [netlify.com](https://netlify.com)
2. Glissez-déposez le dossier `dist/` après `npm run build`

## 📄 Licence

Ce projet est sous licence MIT.

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## 📧 Contact

Pour toute question, n'hésitez pas à ouvrir une issue sur GitHub.

---

Fait avec ❤️ en France
