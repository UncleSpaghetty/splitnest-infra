# splitnest-infra

Configurazione infrastrutturale di **SplitNest** — definisce l'ambiente di deploy, il provisioning delle risorse cloud e la pipeline CI/CD del progetto.

## Contenuto

Questa repo raccoglie tutto ciò che riguarda l'infrastruttura del progetto:

- **Infrastructure as Code (IaC)** — provisioning risorse cloud (server, database, storage, DNS)
- **Deploy** — script e configurazioni per il rilascio in staging e produzione
- **CI/CD** — pipeline di continuous integration e continuous delivery
- **Networking** — configurazione reverse proxy, HTTPS, domini

## Stack infrastrutturale previsto

| Componente | Tecnologia |
|---|---|
| Backend hosting | VPS / container cloud |
| Database | PostgreSQL 16 (managed o self-hosted) |
| Object storage | DigitalOcean Spaces (upload immagini) |
| Reverse proxy | Nginx |
| Container runtime | Docker + Docker Compose |
| CI/CD | GitHub Actions |

## Ambienti

- **local** — sviluppo locale tramite `docker-compose.yml` (definito in `splitnest-be`)
- **staging** — ambiente di test pre-produzione
- **production** — ambiente di produzione
