# 🌦️ CielZen - Votre compagnon météo en temps réel

## 📋 À propos

**CielZen** est une application météorologique moderne et intuitive qui permet de consulter en temps réel les conditions météorologiques de villes du monde entier. Dotée d'une interface responsive et élégante, elle offre une expérience utilisateur optimale sur tous les appareils.
Grâce à l'intégration de l'API OpenWeatherMap, CielZen fournit des données météorologiques précises et actualisées, incluant température, conditions climatiques, humidité et bien d'autres informations essentielles.

## 🔗 Démo en ligne
👉 https://cielzen.netlify.app/

## ✨ Fonctionnalités

- 🌡️ **Température actuelle** - Affichage en temps réel de la température
- 🤒 **Température ressentie** - Perception thermique basée sur le vent et l'humidité
- 💧 **Taux d'humidité** - Niveau d'humidité atmosphérique détaillé
- 💨 **Vitesse du vent** - Informations sur les conditions éoliennes
- ☁️ **Conditions météorologiques** - Descriptions détaillées avec icônes visuelles
- 🔍 **Recherche intuitive** - Recherche par nom de ville en temps réel
- 📱 **Interface responsive** - Adaptation automatique mobile, tablette et desktop
- 🎨 **Design moderne** - Interface élégante et agréable à regarder

## 🛠️ Stack technologique

### Frontend
| Technologie | Version | Utilisation |
| **Vue.js** | 2.x | Framework progressive |
| **JavaScript** | ES6+ | Langage principal |
| **HTML5** | - | Markup sémantique |
| **CSS3** | - | Styles et animations |
| **Babel** | - | Transpilation ES6+ |

### API & Services
- **OpenWeatherMap API** - Données météorologiques en temps réel
- **Netlify** - Déploiement et hébergement

## 🚀 Démarrage rapide

### Prérequis
- Node.js (v12 ou supérieur) 
- npm ou yarn

### Installation

1. **Cloner le repository**
```bash
git clone https://github.com/votre-utilisateur/CielZen.git
cd CielZen
```

2. **Installer les dépendances**
```bash
npm install
```

3. **Lancer l'application en développement**
```bash
npm run serve
```

## 📁 Structure du projet

```
CielZen/
├── public/                 # Fichiers statiques
│   └── index.html         # HTML principal
├── src/
│   ├── assets/            # Images, polices, etc.
│   ├── components/        # Composants Vue réutilisables
│   │   └── Meteo.vue      # Composant principal
│   ├── App.vue            # Composant racine
│   ├── main.js            # Point d'entrée application
├── babel.config.js        # Configuration Babel
├── vue.config.js          # Configuration Vue CLI
├── jsconfig.json          # Configuration JavaScript
├── package.json           # Dépendances et scripts
└── README.md             # Documentation
```

## 📚 Utilisation

### Rechercher une ville
1. Cliquer sur le champ de recherche
2. Entrer le nom de la ville
3. Sélectionner la ville dans la liste de suggestions
4. Les données météorologiques s'affichent automatiquement

### Consulter les détails
L'application affiche en temps réel:
- Température actuelle et ressentie
- Conditions météorologiques
- Humidité et vitesse du vent
- Prévisions (selon l'API utilisée)


