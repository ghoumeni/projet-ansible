# Architecture cible — Projet Ansible Nginx

## 1. Infrastructure cible
- **Nœud 1 (`localhost` — WSL Ubuntu)** : référence Livrable 1 déjà validée (connexion locale).
- **Nœud 2 (`ansible-nginx-target` — conteneur Docker)** : cible d'isolation pour le Livrable 2/3, exposant Nginx sur le port `8080` (mappé vers `80` dans le conteneur).

## 2. Inventaire logique
- `[webservers]` : hôtes gérés par le rôle `nginx`.
- `[docker_targets]` : cibles conteneurisées pour les tests reproductibles.

## 3. Plan de playbooks
1. `playbook.yml` : installation de Nginx, déploiement du site et vérification d'idempotence.
2. `site.yml` (à venir) : orchestration avec variables (`group_vars`), secrets chiffrés (`Ansible Vault`) et template Jinja2.
