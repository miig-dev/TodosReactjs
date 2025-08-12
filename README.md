# 📋 Todo React - Gestionnaire de Tâches Portfolio


Une application Todo moderne et intuitive développée avec React, TypeScript et Vite, spécialement conçue pour gérer les tâches d'un projet portfolio avec un système de priorités avancé.

## 🖼️ Captures d'écran

### Interface vide (aucune tâche)
![Interface vide](./public/todo1.png)

### Interface avec les tâches portfolio chargées
![Tâches portfolio](./public/todo2.png)

## 🚀 Fonctionnalités

- ✅ **Gestion de tâches** avec système de priorités (Urgente, Moyenne, Basse)
- 🎨 **Interface moderne** avec badges colorés et design responsive
- 📱 **Filtrage intelligent** par niveau de priorité avec compteurs en temps réel
- ✔️ **Sélection multiple** pour terminer plusieurs tâches simultanément
- 💾 **Sauvegarde automatique** dans le localStorage du navigateur
- 📋 **Tâches prédéfinies** pour projet portfolio (15 tâches organisées par priorité)
- 🔄 **Mise à jour en temps réel** des compteurs et filtres

## 🛠️ Technologies Utilisées

### Frontend
- **React 18** - Bibliothèque UI avec Hooks modernes
- **TypeScript** - Typage statique pour une meilleure robustesse
- **Vite** - Build tool ultra-rapide avec HMR
- **Tailwind CSS** - Framework CSS utilitaire pour le design
- **DaisyUI** - Composants UI prêts à l'emploi basés sur Tailwind

### Outils de Développement
- **ESLint** - Linting et analyse de code
- **Lucide React** - Icônes modernes et légères
- **PNPM** - Gestionnaire de paquets performant

## 🏗️ Architecture du Projet

```
src/
├── App.tsx          # Composant principal avec logique de gestion des tâches
├── TodoItem.tsx     # Composant individuel pour chaque tâche
├── main.tsx         # Point d'entrée de l'application
└── index.css        # Styles globaux avec Tailwind CSS
```

## 📦 Installation et Démarrage

### Prérequis
- Node.js 18+
- PNPM (recommandé) ou NPM

### Installation
```bash
# Cloner le projet
git clone <url-du-repo>
cd todo-reactjs

# Installer les dépendances
pnpm install

# Démarrer en mode développement
pnpm dev

# Builder pour la production
pnpm build
```

## 💡 Utilisation

1. **Ajouter une tâche** : Tapez votre tâche, sélectionnez une priorité et cliquez "Ajouter"
2. **Charger les tâches portfolio** : Cliquez sur "📋 Charger les tâches Portfolio" pour ajouter 15 tâches prédéfinies
3. **Filtrer par priorité** : Utilisez les boutons de filtre pour voir les tâches par priorité
4. **Sélectionner des tâches** : Cochez les tâches terminées et cliquez "Finir la sélection"
5. **Supprimer une tâche** : Cliquez sur l'icône poubelle pour supprimer une tâche

## 🎯 Tâches Prédéfinies Portfolio

L'application inclut 15 tâches organisées pour optimiser le développement d'un portfolio :

### 🔴 Priorité Urgente (Impact Immédiat)
- Améliorer les cartes de projets
- Ajuster la palette de couleurs
- Ajouter un "glow" sur les éléments clés
- Optimiser l'image de profil
- Refaire la section "Stack Technique"

### 🟡 Priorité Moyenne (Expérience Utilisateur)
- Ajouter des animations au défilement
- Mettre en place un formulaire de contact
- Améliorer le design des témoignages
- Optimiser les balises meta
- Créer une section "À propos" détaillée

### 🟢 Priorité Basse (Stratégie Long Terme)
- Rédiger des études de cas
- Ajouter sitemap et robots.txt
- Créer une section blog
- Améliorer les icônes sociales
- Optimiser la performance

## ⚙️ Configuration ESLint Avancée

Si vous développez une application de production, nous recommandons de mettre à jour la configuration pour activer les règles de lint basées sur les types :

```js
export default tseslint.config([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Autres configurations...

      // Remplacer tseslint.configs.recommended par ceci
      ...tseslint.configs.recommendedTypeChecked,
      // Ou utiliser ceci pour des règles plus strictes
      ...tseslint.configs.strictTypeChecked,
      // Optionnellement, ajouter ceci pour les règles stylistiques
      ...tseslint.configs.stylisticTypeChecked,

      // Autres configurations...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // autres options...
    },
  },
])
```

### Configuration React Spécifique

Vous pouvez également installer [eslint-plugin-react-x](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-x) et [eslint-plugin-react-dom](https://github.com/Rel1cx/eslint-react/tree/main/packages/plugins/eslint-plugin-react-dom) pour des règles de lint spécifiques à React :

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default tseslint.config([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Autres configurations...
      // Activer les règles de lint pour React
      reactX.configs['recommended-typescript'],
      // Activer les règles de lint pour React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // autres options...
    },
  },
])
```

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :

1. Fork le projet
2. Créer une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👨‍💻 Auteur

Développé avec ❤️ pour la gestion efficace des tâches de développement portfolio.
# TodosReactjs
