# Redplast
 
Application web full stack de partage de protocoles de laboratoire écoresponsables : les chercheurs consultent, créent, modifient et exportent en PDF des protocoles qui réduisent l'usage du plastique.
 
![Vue.js](https://img.shields.io/badge/Vue.js-3.5-4FC08D?logo=vue.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-API_REST-A30000)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-tests-6E9F18?logo=vitest&logoColor=white)
![Cypress](https://img.shields.io/badge/Cypress-e2e-17202C?logo=cypress&logoColor=white)
 
> **Contexte** : projet personnel réalisé pour une candidature, en remplacement d'un CV classique. Redplast et son lien avec l'Université de Bordeaux sont fictifs : ils servent de cas d'usage réaliste. Le bouton « Proposer un protocole » ouvre une lettre de motivation intégrée à l'application.
 
## Fonctionnalités
 
- Liste des protocoles sous forme de cartes, avec badge de catégorie (collecte, alternatives, réutilisation, analyse, formation, stérilisation).
- Création, modification et suppression d'un protocole depuis une fenêtre modale.
- Fiche détaillée d'un protocole, exportable en PDF (html2pdf.js).
- Filtrage des protocoles par catégorie côté API.
 
## Stack technique
 
| Partie | Outils |
| --- | --- |
| Front | Vue 3 (Composition API, `<script setup>`), TypeScript, Vue Router, Axios, Vite |
| Interface | Tailwind CSS, DaisyUI |
| API | Django 5.2, Django REST Framework (`ModelViewSet`), django-cors-headers |
| Base de données | MariaDB / MySQL |
| Tests | Tests d'API Django (`APITestCase`), Vitest (snapshot), Cypress (end-to-end) |
 
## Architecture
 
```mermaid
flowchart LR
    F[Front Vue 3 + TypeScript] -- Axios / JSON --> A[API Django REST Framework]
    A --> D[(MariaDB)]
```
 
```
back/
├── config/          # réglages Django (variables d'environnement via python-decouple)
└── protocols/       # modèle Protocol, sérialiseur, ViewSet, routes, tests d'API
front/
├── src/
│   ├── api/         # client Axios et fonctions typées d'appel à l'API
│   ├── types/       # interface TypeScript Protocol
│   ├── components/  # ProtocolList, ProtocolCard, ProtocolModal, ProtocolDetailModal, MotivationModal
│   └── router/
└── cypress/e2e/     # parcours utilisateur
```
 
Les appels à l'API sont regroupés dans `front/src/api/protocolsApi.ts` et typés à partir de l'interface `Protocol` : les composants ne manipulent jamais Axios directement.
 
## API
 
Base : `http://127.0.0.1:8000/api/`
 
| Méthode | Route | Rôle |
| --- | --- | --- |
| `GET` | `/protocols/` | Liste des protocoles |
| `POST` | `/protocols/` | Création d'un protocole |
| `GET` | `/protocols/{id}/` | Détail d'un protocole |
| `PUT` | `/protocols/{id}/` | Modification d'un protocole |
| `DELETE` | `/protocols/{id}/` | Suppression d'un protocole |
| `GET` | `/protocols/by_category/?category=...` | Protocoles d'une catégorie (400 sans paramètre) |
 
Exemple de réponse :
 
```json
{
  "id": 1,
  "title": "Protocole de collecte sélective",
  "description": "Méthodologie pour optimiser la collecte...",
  "author": "Marie Dubois",
  "icon": "♻️",
  "category": "Collecte",
  "created_at": "2025-06-15T10:30:00Z",
  "updated_at": "2025-06-15T10:30:00Z"
}
```
 
## Lancer le projet
 
Prérequis : Python 3.10+, Node.js 18+, un serveur MariaDB ou MySQL.
 
### API
 
```bash
cd back
python -m venv venv
source venv/bin/activate          # Windows : venv\Scripts\activate
pip install -r requirements.txt
```
 
Créer un fichier `back/.env` :
 
```
SECRET_KEY=une-cle-secrete
DB_NAME=redplast
DB_USER=...
DB_PASSWORD=...
DB_HOST=127.0.0.1
DB_PORT=3306
```
 
```bash
python manage.py migrate
python manage.py runserver        # http://127.0.0.1:8000/api/
```
 
### Front
 
```bash
cd front
npm install
npm run dev                       # http://localhost:5173
```
 
## Tests
 
```bash
cd back && python manage.py test  # cycle CRUD complet sur /api/protocols/
cd front && npx vitest run        # snapshot du composant ProtocolCard
cd front && npm run cypress       # parcours end-to-end (front et API lancés)
```
 
- **API** : un test enchaîne création, lecture, modification et suppression, puis vérifie qu'un protocole supprimé renvoie 404.
- **Composant** : test snapshot de `ProtocolCard` avec Vue Test Utils.
- **End-to-end** : chargement de la page d'accueil et affichage des cartes de protocoles.
 
## Limites connues
 
Projet de démonstration, pensé pour tourner en local :
 
- pas d'authentification : l'API est ouverte en lecture et en écriture (`AllowAny`, CORS ouvert à toutes les origines) ;
- `DEBUG = True` et URL de l'API écrite en dur dans le client Axios ;
- la démo en ligne n'est plus hébergée.
 
Pistes d'amélioration : authentification et permissions par auteur, configuration par variables d'environnement côté front, pagination de la liste, catégories contrôlées par l'API (`choices`).
 
## Autrice
 
Maëva Rodrigues · [LinkedIn](https://www.linkedin.com/in/maeva-rodrigues/) · [GitHub](https://github.com/Maeva-RODRIGUES)
 
