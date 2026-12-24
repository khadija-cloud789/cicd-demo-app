# CI/CD Demo App

![CI/CD Pipeline](https://github.com/khadija-cloud789/cicd-demo-app/actions/workflows/ci-cd.yml/badge.svg)
![PR Validation](https://github.com/khadija-cloud789/cicd-demo-app/actions/workflows/pr-validation.yml/badge.svg)

A simple web application demonstrating CI/CD with GitHub Actions.

## Project Structure

- `src/` - Application source code (index.html, style.css, script.js)
- `tests/` - Automated tests
- `.github/workflows/` - CI/CD pipeline definitions
    - `ci-cd.yml` - Test and deploy to GitHub Pages
    - `pr-validation.yml` - Pull request validation
    - `staging.yml` - Staging deployment
    - `notify.yml` - Deployment notifications

## Live Demo

https://khadija-cloud789.github.io/cicd-demo-app

## How It Works

1. Push code to `main`
2. GitHub Actions runs automated tests
3. If tests pass, the app is deployed to GitHub Pages
