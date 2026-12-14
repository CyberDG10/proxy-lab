# proxy-lab

Reverse proxy nginx qui distribue deux sites selon le nom de domaine (virtual hosts), déployé avec Docker Compose sur une VM Debian 13 (Hyper-V).

## Architecture

```mermaid
flowchart LR
    PC[Navigateur Windows] -- tunnel SSH :8080 --> VM
    subgraph VM[debian-lab]
        P[proxy nginx<br/>127.0.0.1:8080]
        subgraph NET[réseau Docker web]
            S1[site1]
            S2[site2]
        end
        P -- Host: site1.localhost --> S1
        P -- Host: site2.localhost --> S2
    end
```

## Lancement

    docker compose up -d
    ssh -L 8080:localhost:8080 gld@debian-lab.mshome.net

Puis ouvrir http://site1.localhost:8080 et http://site2.localhost:8080.

## Validation

| Test | Résultat attendu |
|------|------------------|
| curl -H "Host: site1.localhost" http://127.0.0.1:8080 | Site 1 |
| curl -H "Host: site2.localhost" http://127.0.0.1:8080 | Site 2 |
| curl http://127.0.0.1:8080 (nom inconnu) | connexion coupée (444) |
| curl http://site1 depuis la VM | introuvable : sites isolés |

## Choix de sécurité

- Seul le proxy publie un port, et uniquement sur 127.0.0.1 : Docker contourne ufw pour les ports publiés.
- Accès distant par tunnel SSH (authentification par clé uniquement).
- default_server renvoie 444 : aucune réponse aux noms inconnus ni aux scans.
- Configurations et contenus montés en lecture seule (:ro).

## Compétences

Docker, Docker Compose, réseaux Docker, nginx reverse proxy, virtual hosts, tunnel SSH, Git/GitHub.
