<h1 align="center">Hi, I'm Midnight Croissant</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=058A5E&center=true&vCenter=true&width=640&height=40&lines=DevOps+engineer+growing+into+DevSecOps;CI%2FCD+%C2%B7+containers+%C2%B7+automated+deploys;Build+it+%C2%B7+ship+it+%C2%B7+secure+it+%C2%B7+watch+it" alt="DevOps engineer growing into DevSecOps" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=exosphere8&style=flat-square&color=058a5e&label=profile+views" alt="Profile views" />
  <img src="https://img.shields.io/badge/work-remote--first-1F6FEB?style=flat-square" alt="Remote-first" />
</p>

**DevOps engineer, growing into DevSecOps.** I build pipelines that test, ship
and check software on every change, and I'm learning to secure and watch it
once it's running.

```console
$ whoami
nk · devops engineer · computer engineering scholar
based in Nepal · Python, Docker, GitHub Actions, PostgreSQL
```

## What I'm building

**[KhanalChess](https://github.com/exosphere8/KhanalChess)**: a chess web app
that doubles as my DevOps portfolio. Live API:
[khanalchess-api.onrender.com](https://khanalchess-api.onrender.com/health)

- A 6-job GitHub Actions pipeline: tests, a Docker image on GHCR tagged by
  commit, an automatic deploy to Render, then a `/health` smoke test
- `main` protected by a ruleset: pull requests only, squash merges, no force
  pushes, required checks including Gitleaks secret scanning
- The server re-validates every move and never trusts the client
- My own SQL migration runner, tested against a real PostgreSQL service in CI;
  47 automated tests
- Google sign-in (OAuth 2.0) with hashed session tokens and Secure, HttpOnly
  cookies; client secret rotated without downtime
- A blocking `npm audit` on production dependencies, and Dependabot for
  updates
- Every major choice written up in a decision record

## Where I'm heading

One story, one project: **build it, ship it, secure it, watch it.**

- **Build and ship (done):** CI/CD, containers, automated deploys
- **Run it in the cloud (now):** moving KhanalChess to AWS (EC2, S3, IAM)
- **Watch it:** Prometheus and Grafana, plus an automatic rollback step
- **Secure it:** image and code scanning in the pipeline, and security
  monitoring of the server
- **Scale it:** Terraform, Kubernetes, Nginx, Ansible

## Stack

**Using:** Python · FastAPI · Django · PostgreSQL · Docker · Docker Compose ·
GitHub Actions · GHCR · Render · Git · Linux · PowerShell

**Learning:** AWS · Prometheus · Grafana · Terraform · Kubernetes

## How I operate

- **Protected trunk.** `main` takes changes only through pull requests, squash
  merged with Conventional Commit titles, so the history reads as a changelog.
- **Test the real thing.** Unit tests for fast feedback, a real PostgreSQL
  service in CI, and checks on every push.
- **Ship it reproducibly.** Containers tagged by commit, and documentation
  someone else can follow.
- **Make failure visible.** A health endpoint and a smoke test after every
  deploy, so problems show up as signals instead of surprises.
- **Secrets never touch git.** Configuration comes from the environment,
  Gitleaks scans every push, and anything that leaks gets rotated.
- **Write down the why.** Each major choice gets a decision record.