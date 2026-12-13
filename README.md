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
based in Earth · Python, Docker, GitHub Actions, AWS, Terraform
```

## What I'm building

**[KhanalChess](https://github.com/exosphere8/KhanalChess)**: a chess web app
that doubles as my DevOps portfolio. Play it at
[khanalchess.com](https://khanalchess.com).

- Runs on AWS in Sydney, built with Terraform: a VPC, RDS PostgreSQL 17, an
  ARM EC2 server with no SSH, IAM, and secrets in SSM Parameter Store, with
  the Terraform state in S3
- Caddy with automatic HTTPS serves the React frontend and the API on one
  domain
- A GitHub Actions pipeline on every pull request: tests against a real
  PostgreSQL, lint, Terraform checks, Docker builds with a `/health` smoke
  test, a frontend build with `npm audit`, and Gitleaks secret scanning
- On every merge: amd64 and arm64 images on GHCR tagged by commit, a deploy
  through AWS SSM with GitHub OIDC (no stored AWS keys), then a smoke test
  that checks the live server runs that exact commit, plus a one-click
  rollback workflow
- `main` protected by a ruleset managed with Terraform: pull requests only,
  squash merges, no force pushes, all checks required
- The server re-validates every move and never trusts the client, and
  signed-in players can take on KhanalBot, a chess bot of my own
- My own SQL migration runner, tested against a real PostgreSQL service in CI;
  128 automated tests
- Google sign-in (OAuth 2.0) with hashed session tokens and Secure, HttpOnly
  cookies; client secret rotated without downtime
- A blocking `npm audit` on production dependencies, and Dependabot for
  updates
- Every major choice written up in a decision record

**[postmortems](https://github.com/exosphere8/postmortems)**: short debugging
write-ups from building KhanalChess, keeping the wrong turns as well as the fix.

## Where I'm heading

One story, one project: **build it, ship it, secure it, watch it.**

- **Build and ship (done):** CI/CD, containers, automated deploys
- **Run it in the cloud (done):** KhanalChess on AWS, built with Terraform
- **Watch it (now):** Prometheus and Grafana, plus an automatic rollback step
- **Secure it:** image and code scanning in the pipeline, and security
  monitoring of the server
- **Scale it:** Kubernetes, Nginx, Ansible

## Stack

**Using**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GHCR](https://img.shields.io/badge/GHCR-181717?style=flat-square&logo=github&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square)

**Security**

![Gitleaks](https://img.shields.io/badge/Gitleaks-1F6FEB?style=flat-square)
![Dependabot](https://img.shields.io/badge/Dependabot-025E8C?style=flat-square&logo=dependabot&logoColor=white)
![npm audit](https://img.shields.io/badge/npm_audit-CB3837?style=flat-square&logo=npm&logoColor=white)
![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-058a5e?style=flat-square)

**Learning**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

## How I operate

- **Protected trunk.** `main` takes changes only through pull requests, squash
  merged with Conventional Commit titles, so the history reads as a changelog.
- **Test the real thing.** Unit tests for fast feedback, a real PostgreSQL
  service in CI, and checks on every push.
- **Ship it reproducibly.** Containers tagged by commit, and documentation
  someone else can follow.
- **Make failure visible.** A health endpoint and a smoke test after every
  deploy that checks the live commit, so problems show up as signals
  instead of surprises.
- **Secrets never touch git.** Configuration comes from the environment,
  Gitleaks scans every push, and anything that leaks gets rotated.
- **Write down the why.** Each major choice gets a decision record.