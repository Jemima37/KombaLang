# 🌍 KômbaLang - Application Mobile d'Apprentissage des Langues Africaines

[![.NET MAUI](https://img.shields.io/badge/.NET%20MAUI-8.0-512BD4?logo=.net)](https://dotnet.microsoft.com/apps/maui)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-blue)](https://github.com)

## 📖 À Propos

**KômbaLang** est une application mobile multiplateforme développée avec .NET MAUI, dédiée à l'apprentissage et à la préservation des langues africaines. Elle offre une expérience d'apprentissage interactive avec cours modulaires, dictionnaire multimédia, quiz et fonctionnalités hors-ligne.

### 🎯 Objectifs du Projet

- ✅ Fournir un outil mobile accessible pour l'apprentissage des langues africaines
- ✅ Permettre l'apprentissage hors-ligne avec synchronisation cloud
- ✅ Faciliter les contributions communautaires de locuteurs natifs
- ✅ Respecter les principes d'écoconception et d'accessibilité
- ✅ Offrir une expérience utilisateur fluide et intuitive

## 🚀 Fonctionnalités Principales

### Authentification
- 🔐 Inscription et connexion sécurisées (JWT)
- 🔄 Récupération de mot de passe
- 👤 Gestion de profil utilisateur

### Apprentissage
- 📚 **Cours modulaires** : Leçons structurées avec audio et images
- 📖 **Dictionnaire multimédia** : Recherche, prononciation audio, exemples
- ✏️ **Quiz interactifs** : QCM, scoring en temps réel
- 📊 **Suivi de progression** : Statistiques et historique détaillés

### Fonctionnalités Avancées
- 🌐 **Mode hors-ligne** : Téléchargement de modules pour accès sans connexion
- 🔄 **Synchronisation automatique** : Push/pull des données avec l'API
- 🎤 **Contribution communautaire** : Ajout de mots avec enregistrement audio
- 🌙 **Thème sombre** : Économie d'énergie et confort visuel

## 🏗️ Architecture

### Stack Technique

#### Frontend Mobile
- **Framework** : .NET MAUI 8.0
- **Langage** : C# 12
- **Pattern** : MVVM (Model-View-ViewModel)
- **UI** : XAML

#### Backend API
- **Framework** : ASP.NET Core Web API 8.0
- **ORM** : Entity Framework Core
- **Authentification** : JWT (JSON Web Tokens)
- **Base de données** : SQL Server / PostgreSQL

#### Stockage Local
- **Database** : SQLite (via SQLite-net ou EF Core)
- **Usage** : Cache et mode hors-ligne

#### Services Cloud
- **Hébergement API** : Azure / Render / Heroku
- **Stockage Médias** : Azure Blob Storage / AWS S3
- **CI/CD** : GitHub Actions

### Structure du Projet

```
KombaLang/
├── Models/              # Modèles de données
│   ├── User.cs
│   ├── Module.cs
│   ├── Lesson.cs
│   ├── Word.cs
│   └── Quiz.cs
├── ViewModels/          # Logique métier (MVVM)
│   ├── LoginViewModel.cs
│   ├── DashboardViewModel.cs
│   ├── ModuleViewModel.cs
│   └── DictionaryViewModel.cs
├── Views/               # Interfaces utilisateur (XAML)
│   ├── LoginPage.xaml
│   ├── DashboardPage.xaml
│   ├── ModuleListPage.xaml
│   ├── LessonDetailPage.xaml
│   ├── QuizPage.xaml
│   ├── DictionaryPage.xaml
│   ├── ContributionPage.xaml
│   └── ProfilePage.xaml
├── Services/            # Services et logique business
│   ├── ApiService.cs
│   ├── AuthService.cs
│   ├── DatabaseService.cs
│   ├── AudioService.cs
│   └── SyncService.cs
├── Helpers/             # Utilitaires et helpers
│   ├── Constants.cs
│   ├── Converters.cs
│   └── Validators.cs
├── Resources/           # Ressources de l'application
│   ├── Images/
│   ├── Fonts/
│   └── Styles/
├── Platforms/           # Code spécifique aux plateformes
│   ├── Android/
│   ├── iOS/
│   └── Windows/
├── App.xaml             # Configuration globale de l'app
├── AppShell.xaml        # Navigation shell
└── MauiProgram.cs       # Point d'entrée et configuration DI
```

## 🎨 Design System

### Palette de Couleurs
- **Primaire** : `#E63946` (Rouge africain)
- **Secondaire** : `#F4A261` (Orange chaleureux)
- **Accent** : `#2A9D8F` (Vert émeraude)
- **Foncé** : `#264653` (Bleu nuit)

### Typographie
- **Titres** : 24-32sp, Bold
- **Corps** : 16sp, Regular
- **Légendes** : 12-14sp, Light

### Principes UX/UI
- ✅ Touch targets minimum 48x48 dp
- ✅ Contraste WCAG AA (4.5:1)
- ✅ Navigation intuitive avec bottom bar
- ✅ Feedback visuel immédiat
- ✅ États de chargement clairs

## 📱 Écrans de l'Application

1. **Splash Screen** - Écran de démarrage
2. **Inscription** - Création de compte
3. **Connexion** - Authentification
4. **Tableau de Bord** - Vue d'ensemble et progression
5. **Liste des Modules** - Catalogue de cours
6. **Détail Leçon** - Contenu pédagogique
7. **Quiz** - Évaluation interactive
8. **Dictionnaire** - Recherche et consultation
9. **Fiche Mot** - Détail avec prononciation
10. **Contribution** - Ajout de contenu
11. **Profil** - Statistiques et paramètres

## 🔧 Installation et Configuration

### Prérequis
- Visual Studio 2022 (v17.8+)
- .NET 8.0 SDK
- Workload .NET MAUI installé
- Android SDK (pour émulateur Android)
- Xcode (pour iOS, Mac uniquement)

### Étapes d'Installation

```bash
# 1. Cloner le repository
git clone https://github.com/jemima37/KombaLang.git
cd KombaLang

# 2. Restaurer les packages NuGet
dotnet restore

# 3. Configurer l'API endpoint
# Éditer appsettings.json et mettre votre URL d'API

# 4. Lancer l'application
dotnet build
dotnet run
```

### Configuration de l'API

Créer un fichier `appsettings.json` dans le projet :

```json
{
  "ApiSettings": {
    "BaseUrl": "https://votre-api.com/api",
    "Timeout": 30
  },
  "DatabaseSettings": {
    "DatabasePath": "kombalang.db3"
  }
}
```

## 🧪 Tests

### Tests Unitaires
```bash
dotnet test
```

### Tests d'Intégration
- Tests API avec Postman/Insomnia
- Tests UI manuels sur émulateurs

### Couverture de Tests
- [ ] Authentification (inscription, connexion, JWT)
- [ ] Modules (CRUD, téléchargement)
- [ ] Quiz (scoring, sauvegarde)
- [ ] Dictionnaire (recherche, audio)
- [ ] Mode hors-ligne (sync)

## 📊 Exigences Non-Fonctionnelles

### Performance
- ⚡ Temps de chargement écran principal : < 2s (3G)
- ⚡ Réponse API : < 500ms (requêtes simples)
- ⚡ Démarrage application : < 3s

### Sécurité
- 🔒 HTTPS obligatoire pour toutes les communications
- 🔒 Mots de passe hachés avec bcrypt
- 🔒 JWT avec expiration (24h)
- 🔒 Validation côté client et serveur

### Compatibilité
- 📱 Android 9.0+ (API 28+)
- 🍎 iOS 13.0+
- 💻 Windows 10+ (optionnel)

### Écoconception
- 🌱 Mode sombre pour économie d'énergie
- 🌱 Compression images (WebP)
- 🌱 Audio compressé (MP3, Ogg)
- 🌱 Cache intelligent
- 🌱 Minimisation requêtes réseau

## 📅 Roadmap

### Phase 1 - MVP (Nov 2025) ✅
- [x] Cahier des charges
- [ ] Wireframes Pencil
- [ ] Maquettes Figma
- [ ] Initialisation projet .NET MAUI
- [ ] Structure de base GitHub

### Phase 2 - Développement (Nov-Dec 2025)
- [ ] Authentification fonctionnelle
- [ ] CRUD Modules et Leçons
- [ ] Dictionnaire avec audio
- [ ] Quiz interactifs
- [ ] Mode hors-ligne basique
- [ ] Synchronisation API

### Phase 3 - Déploiement (Dec 2025)
- [ ] Tests complets
- [ ] Optimisations performance
- [ ] Build APK/IPA
- [ ] Documentation utilisateur
- [ ] Présentation finale

### Évolutions Futures (2026+)
- [ ] Traduction automatique IA
- [ ] Fonctionnalités sociales (chat)
- [ ] Système de gamification
- [ ] Abonnements premium
- [ ] Support de plus de langues

## 👥 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Forkez le projet
2. Créez une branche (`git checkout -b feature/NouvelleFeature`)
3. Committez vos changements (`git commit -m 'Ajout NouvelleFeature'`)
4. Pushez vers la branche (`git push origin feature/NouvelleFeature`)
5. Ouvrez une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 📞 Contact

**Auteur** : [Mayack Jemima]  
**Email** : mayackjemima37@gmail.com  
**GitHub** : [@jemima37](https://github.com/jemima37)

---

## 🙏 Remerciements

- **Université de Douala** - ENSP Douala
- **M. Dada Nelson** - Enseignant Atelier Dev Mobile
- **Master 2 Génie Logiciel** - Promotion 2025-2026
- Communauté .NET MAUI

---

<div align="center">
  <p><strong>Fait avec ❤️ pour la préservation des langues africaines</strong></p>
  <p>KômbaLang © 2025</p>
</div>