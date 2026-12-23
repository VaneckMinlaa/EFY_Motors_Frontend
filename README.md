# EFY Motors — site web

Frontend du site d'EFY Motors, vendeur de véhicules au Cameroun : catalogue de véhicules avec filtres, fiche détaillée et véhicules similaires, avis clients, services, tarifs, blog, formulaire de contact et assistant conversationnel.

**Pile technique :** Angular 21 (composants autonomes, routage), SCSS et thème Bootstrap, CoreUI, Chart.js et ApexCharts, EmailJS, SweetAlert2.

## Pages

| Route | Page |
| --- | --- |
| `/` | Accueil : recherche de véhicule, véhicules vedettes, ajouts récents, présentation |
| `/cars` | Catalogue filtrable |
| `/cars/:id` | Fiche d'un véhicule, avis et véhicules similaires |
| `/services` | Services (financement, après-vente…) |
| `/pricing` | Tarifs |
| `/blog` | Articles |
| `/about` | Présentation de l'entreprise |
| `/contact` | Formulaire de contact |

Composants partagés : en-tête, pied de page, carte véhicule, chargement, bascule thème clair / sombre et chatbot.

## Backend attendu

Le site consomme une API REST dont l'adresse est définie dans [src/environments/environment.ts](src/environments/environment.ts) (`apiUrl`). Routes utilisées par [api.service.ts](src/app/services/api.service.ts) :

| Route | Usage |
| --- | --- |
| `GET /vehicles` | Catalogue, avec filtres en paramètres |
| `GET /vehicles/featured` | Véhicules vedettes |
| `GET /vehicles/{id}`, `GET /vehicles/{id}/similar` | Fiche et suggestions |
| `GET /reviews` | Avis clients |
| `POST /contact` | Message du formulaire de contact |
| `POST /chat/ask` | Questions posées au chatbot |

Le formulaire de contact peut aussi envoyer un e-mail directement depuis le navigateur avec EmailJS ([email.service.ts](src/app/services/email.service.ts)).

## Démarrage

Avec Node.js 20 ou plus récent :

```bash
npm install
npm start        # ng serve, http://localhost:4200
```

| Commande | Rôle |
| --- | --- |
| `npm start` | Serveur de développement |
| `npm run build` | Build de production dans `dist/` |
| `npm run watch` | Build continu en mode développement |
| `npm test` | Tests unitaires |

## Organisation du dépôt

```text
src/app/features/   Une page par dossier (home, cars, car-single, services, pricing, blog, about, contact)
src/app/shared/     Composants réutilisables (header, footer, car-card, chatbot, loader, theme-toggle)
src/app/services/   Accès à l'API, e-mail, authentification, alertes
src/app/core/       Animations au défilement
src/assets/         Styles du thème, polices d'icônes, images
```

## Auteur

Vaneck Minla'a Dongmo Mintidem, étudiant ingénieur à l'Université de Technologie de Troyes, orienté DevOps et Cloud.
