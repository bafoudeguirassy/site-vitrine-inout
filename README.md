# site-vitrine-inout# Site Vitrine IN/OUT

Site web de présentation pour l'application IN/OUT - Gestion d'inspection de véhicules.

## Structure

```
website/
├── src/
│   ├── pages/
│   │   ├── HomePage.jsx      # Page d'accueil
│   │   ├── PrivacyPage.jsx   # Politique de confidentialité
│   │   └── TermsPage.jsx     # Conditions d'utilisation
│   ├── App.jsx               # Composant principal
│   ├── translations.js       # Traductions FR/EN/AR
│   ├── main.jsx             # Point d'entrée
│   └── index.css            # Styles globaux
├── public/
│   └── favicon.svg          # Icône du site
├── dist/                    # Fichiers compilés (après build)
└── package.json
```

## Fonctionnalités

- **Multilingue** : Français, Anglais, Arabe (avec support RTL)
- **Responsive** : Adapté mobile, tablette et desktop
- **SEO optimisé** : Meta tags, structure sémantique
- **Conforme RGPD** : Politique de confidentialité complète

## Pages

1. **Accueil** (`/`) - Présentation de l'application
   - Hero section
   - Fonctionnalités
   - Comment ça marche
   - Témoignages
   - CTA téléchargement
   - Contact

2. **Politique de Confidentialité** (`/privacy`) - Conforme RGPD
   - Responsable du traitement
   - Données collectées
   - Finalités et base légale
   - Droits des utilisateurs
   - Sécurité des données

3. **Conditions d'Utilisation** (`/terms`)

## Déploiement

### Option 1 : Vercel (recommandé)

1. Créez un compte sur [Vercel](https://vercel.com)
2. Connectez votre repository GitHub
3. Sélectionnez le dossier `website`
4. Déployez !

### Option 2 : Netlify

1. Créez un compte sur [Netlify](https://netlify.com)
2. Glissez-déposez le dossier `dist/` après build
3. Configurez votre domaine personnalisé

### Option 3 : Hébergement statique

```bash
# Compiler le site
cd website
yarn install
yarn build

# Les fichiers sont dans dist/
# Uploadez le contenu de dist/ sur votre hébergeur
```

## Personnalisation

### Modifier l'email de contact

Recherchez et remplacez `contact@inout-app.com` dans :
- `src/pages/HomePage.jsx`
- `src/pages/PrivacyPage.jsx`
- `src/pages/TermsPage.jsx`

### Ajouter les liens App Store / Google Play

Dans `src/pages/HomePage.jsx`, modifiez les boutons dans les sections Hero et CTA :

```jsx
<a href="https://apps.apple.com/app/votre-app" className="...">
  App Store
</a>
<a href="https://play.google.com/store/apps/details?id=votre.app" className="...">
  Google Play
</a>
```

### Modifier les informations légales

Mettez à jour vos informations d'auto-entrepreneur dans :
- `src/pages/PrivacyPage.jsx` : Section "Responsable du traitement"

## Technologies

- React 18
- Vite
- Tailwind CSS
- React Router
- Lucide React (icônes)

## Créer une adresse email avec votre domaine

Une fois votre nom de domaine obtenu (ex: inout-app.com), vous pouvez créer une adresse email professionnelle :

### Options recommandées

1. **Zoho Mail** (gratuit jusqu'à 5 utilisateurs)
   - https://www.zoho.com/mail/
   
2. **Google Workspace** (6€/mois)
   - https://workspace.google.com/

3. **ProtonMail** (gratuit ou payant)
   - https://proton.me/mail

4. **OVH** (à partir de 1€/mois)
   - https://www.ovhcloud.com/fr/emails/
