# Projet Ansible — Automatisation & Déploiement Nginx

**Responsable :** GHOUMA RYM  
**Environnement :** WSL (Ubuntu) · Docker · Ansible · Git / GitHub  

## Objectifs du projet
Automatisation du déploiement et de la configuration d'un serveur web **Nginx** conteneurisé en respectant les bonnes pratiques d'Infrastructure as Code (idempotence, variables, templates Jinja2 et gestion des secrets via Ansible Vault).

## Architecture & Arborescence

    projet-ansible/
    ├── docs/
    │   └── architecture.md        # Documentation d'architecture (Livrable 1)
    ├── group_vars/
    │   ├── docker_targets.yml     # Variables d'environnement
    │   └── vault.yml              # Secrets chiffrés (AES256)
    ├── inventory/
    │   └── hosts.ini              # Inventaire Ansible (cible Docker)
    ├── templates/
    │   └── index.html.j2          # Template Jinja2 de la page d'accueil
    ├── playbook.yml               # Playbook de déploiement initial (Livrable 2)
    └── site.yml                   # Playbook d'orchestration complet (Livrable 3)

## Livrables réalisés
- **Livrable 1 :** Initialisation du dépôt Git, liaison SSH avec GitHub, rédaction de `docs/architecture.md` et configuration de `inventory/hosts.ini`.
- **Livrable 2 :** Conteneur cible `ansible-nginx-target` (`nginx:alpine`), connexion Ansible via le plugin `docker` et déploiement de la page Nginx (`playbook.yml`).
- **Livrable 3 :** Orchestration complète dans `site.yml` combinant variables (`group_vars/docker_targets.yml`), template Jinja2 (`templates/index.html.j2`), chiffrement AES256 (`group_vars/vault.yml`) et validation de l'idempotence.

## Exécution

1. Démarrer le conteneur cible :

       docker start ansible-nginx-target

2. Lancer l'orchestration complète (Livrable 3) :

       ansible-playbook -i inventory/hosts.ini site.yml --ask-vault-pass

3. Vérifier le rendu :

       curl -s http://localhost:8080

## Validation
- **Chiffrement Vault :** `head -n 1 group_vars/vault.yml` retourne `$ANSIBLE_VAULT;1.1;AES256`.
- **Idempotence :** le premier passage applique les changements (`ok=3 changed=3`), le second passage ne modifie rien (`ok=1 changed=0 skipped=2`).
