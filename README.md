# ML CI Pipeline

## What this project does
This project uses GitHub Actions to automatically test the environment.

## Steps in pipeline
- Checkout code
- Setup Python
- Install dependencies
- Run linter
- Test model environment
- Upload README as artifact

## Trigger
Runs on:
- Push to all branches except main
- Pull requests

## Result
Pipeline runs successfully with green check.