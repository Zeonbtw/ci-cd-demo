# CI/CD Demo Project

This project demonstrates a basic CI/CD pipeline using GitHub Actions.

## Features
- Pipeline triggered on push to main
- Automatic execution of steps
- Python script execution
- Simulated deployment step

## Technologies
- GitHub Actions
- Python
- YAML

## How it works
Every push to the main branch triggers the pipeline, which:
1. Checks out the repository
2. Lists files
3. Runs the Python script
4. Simulates deployment