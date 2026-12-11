# E-todo

Gestionnaire de tâches façon Trello, avec un côté jeu : terminer une tâche rapporte des gemmes, à dépenser dans un mini-jeu d'ouverture de coffres.

Projet d'école (Epitech, 1re année) réalisé en équipe.

**Ma part** : base de données, authentification (JWT, bcrypt), routes utilisateurs, conteneurs de tâches déplaçables, liaison front / back, mini-jeu de coffres.

## Stack

- **Front** : Next.js, React, TypeScript, Tailwind
- **Back** : Node.js, Express
- **Base** : MySQL 8
- **Lancement** : Docker Compose

## Lancer le projet

```bash
cp .env.example .env     # remplacer les valeurs change_me
docker compose up --build
```

- Application : http://localhost:3000
- API : http://localhost:3001

Crée un compte depuis la page de connexion : la base démarre vide.

## Limites connues

- Les images et la police du mini-jeu ne sont pas publiées, car elles appartiennent à un tiers. Il s'affiche donc sans visuels.
- Le cookie de session est lisible en JavaScript (`httpOnly: false`) et n'est pas réservé au HTTPS : à corriger avant toute mise en ligne.
