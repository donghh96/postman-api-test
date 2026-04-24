# API Automation Demo

## What
- Postman + Newman + GitHub Actions

## How to run locally
newman run postman/collection.json -e postman/environment.json

## CI
- Runs on push to main

## Notes
- token auth (if needed)
- env variables