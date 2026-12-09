# Flask CI/CD Pipeline on AWS (EC2, ALB and Auto Scaling)

I'm rebuilding this project from scratch as a hands-on way to learn how code gets from a commit to a running, load-balanced service on plain EC2. The goal is a pipeline that tests, scans, builds and deploys a small Flask app, and rolls back on its own if the new version fails its health check.

> **Status: rebuild in progress.** This README only claims what's in the repo today. The target design is described below and clearly marked as planned.

This is the EC2-based companion to my EKS project, [eks-cicd-project](https://github.com/PosiKakarla/eks-cicd-project). I chose EC2 with an ALB and an Auto Scaling Group on purpose, so I can compare how the same idea looks on virtual machines versus Kubernetes.

---

## Status

| Piece | State |
|---|---|
| Flask app with a health endpoint | Done |
| Dockerfile | Done |
| Terraform foundation (S3 remote state with locking) | Planned |
| ECR repository | Planned |
| ALB and Auto Scaling Group (min 1, max 2) | Planned |
| CI: pytest and Trivy image scan | Planned |
| CD: build, push and deploy with rollback on a failed health check | Planned |
| AI pull-request review bot (advisory comments) | Planned |
| Architecture diagram, screenshots, cost notes and teardown guide | Planned |

---

## Target architecture (planned)

```mermaid
flowchart LR
    Dev["Developer pushes to main"] --> GH["GitHub Actions"]
    Users["Users"] --> ALB

    subgraph AWS["AWS (ap-south-1)"]
        ECR["ECR repository"]
        ALB["Application Load Balancer"]
        subgraph ASG["Auto Scaling Group (min 1, max 2)"]
            EC2A["EC2 instance<br/>runs the container"]
            EC2B["EC2 instance<br/>added when scaling out"]
        end
    end

    GH -->|"push image"| ECR
    GH -->|"deploy and verify"| ASG
    ECR -->|"instances pull the image"| ASG
    ALB -->|"health-checked traffic"| ASG
```

## Target pipeline (planned)

```mermaid
flowchart TD
    A["Push to main"] --> B["Run pytest"]
    B --> C["Scan the image with Trivy"]
    C --> D["Build and push image to ECR"]
    D --> E["Deploy to the Auto Scaling Group"]
    E --> F{"ALB health check passes?"}
    F -->|"yes"| G["New version is live"]
    F -->|"no"| H["Roll back to the previous version"]

    P["Pull request opened"] --> Q["AI review bot posts an advisory comment"]
```

---

## The app

A deliberately tiny Flask service, because the pipeline and infrastructure are the point.

| Route | Description |
|---|---|
| `/` | Returns a greeting |
| `/health` | Health check endpoint, returns `{"status": "healthy"}` with a 200. The ALB will use this to decide whether an instance is healthy |

---

## Run it locally

```bash
cd app
pip install -r requirements.txt
python app.py
```

Then open `http://localhost:5000`.

### With Docker

From the repository root:

```bash
docker build -t flask-cicd-app .
docker run -d -p 5000:5000 --name flask-app flask-cicd-app
curl http://localhost:5000/health
```

---

## Repository layout (current)

```
.
├── app/
│   ├── app.py                # Flask application
│   └── requirements.txt
├── Dockerfile
├── .dockerignore
└── .gitignore
```

The `terraform/` and `.github/workflows/` folders will appear as the rebuild progresses.

---

## Roadmap

- [ ] Terraform foundation: S3 remote state with locking
- [ ] ECR repository with image scanning
- [ ] ALB and Auto Scaling Group (min 1, max 2)
- [ ] CI pipeline with pytest and a Trivy scan
- [ ] Deploy step with automatic rollback on a failed health check
- [ ] AI pull-request review bot
- [ ] Architecture diagram, screenshots and a "Known limitations" section
- [ ] Cost estimate and a teardown guide

---

## Problems I ran into

<!-- TODO: add real problems and fixes as you hit them. Two or three honest entries are better than a long list. -->

- _Problem:_ …  
  _Fix:_ …
