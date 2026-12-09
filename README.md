# Application de vote multi-services (Docker Compose)

Application de vote conteneurisée en cinq services, réalisée à Epitech (MSc Pro, module DevOps, février 2024). On vote pour un outil d'automatisation (Ansible, Chef, Puppet ou SaltStack) et le résultat s'affiche en temps réel.

## Architecture

| Service | Rôle | Technologies |
|---|---|---|
| `poll` | page de vote | Python, Flask |
| `redis` | file d'attente des votes | Redis |
| `worker` | transfère les votes de Redis vers la base | Java, Maven (Jedis, JDBC) |
| `db` | stockage des votes (`schema.sql`) | PostgreSQL 13 |
| `result` | affichage des résultats en direct | Node.js, Express, Socket.IO |

Trois réseaux Docker (`poll-tier`, `back-tier`, `result-tier`) isolent les services : la page de vote n'accède qu'à Redis, la page de résultats qu'à la base.

## Lancer le projet

```bash
docker compose up --build
```

- Vote : http://localhost:5000
- Résultats : http://localhost:5001

Le mot de passe PostgreSQL du `docker-compose.yml` est un mot de passe de démonstration à remplacer hors environnement local.

Déploiement du même ensemble sur Kubernetes : [kubernetes-voting-app](https://github.com/HZY552/kubernetes-voting-app).
