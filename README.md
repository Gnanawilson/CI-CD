# 🚀 CI/CD with GitHub Actions & GitHub Pages

> My hands-on DevOps playground — automated Continuous Integration and Continuous Deployment for a static web page, powered entirely by GitHub Actions.

Built with passion while learning how professional teams ship software automatically on every push.

## ⚙️ The Pipeline
- **CI — `main.yml`**: On every push to `main`, a GitHub Actions workflow checks out the code and validates that `index.html` exists.
- **CD — `cd.yml`**: On every push to `main` (or manual dispatch), the site is automatically deployed to **GitHub Pages** using the official Pages actions, with safe single-deployment concurrency.

## 🛠️ Tech Stack
- **GitHub Actions** — CI/CD workflows (`.github/workflows/`)
- **GitHub Pages** — static site hosting
- **HTML** — the sample page being shipped (`index.html`)

## 💡 What I Learned
- Writing workflow YAML with triggers, jobs, and steps
- Automating validation and deployment on push
- GitHub Pages permissions and deployment environments

---

<p align="center">Built with passion ❤️ by <a href="https://github.com/Gnanawilson"><b>Gnana Wilson</b></a> — code with passion, build with purpose. ✨</p>
