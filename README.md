# Explicagent Action

Automated DOM refactoring and `/llms.txt` route roadmap generation for React frontends, built to make web apps navigable by text-only AI agents without relying on Vision Language Models (VLMs).

## Usage

1. Add two repository secrets in **Settings > Secrets and variables > Actions**:
   - `EXPLICAGENT_LICENSE_KEY`: Your Explicagent license key.
   - `GEMINI_API_KEY`: Your Google Gemini API key (Bring Your Own Key).

2. Create `.github/workflows/explicagent.yml` in your React repository:

```yaml
name: Explicagent DOM Optimization

on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  optimize-dom:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Run Explicagent
        uses: madhavdonakanti/explicagent-action@v1
        with:
          license_key: ${{ secrets.EXPLICAGENT_LICENSE_KEY }}
          gemini_api_key: ${{ secrets.GEMINI_API_KEY }}
          target_dir: './src'
```

## Inputs

| Input | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `license_key` | Yes | - | Your Explicagent license key. |
| `gemini_api_key` | Yes | - | Your Google Gemini API key (used per request; not stored). |
| `target_dir` | No | `./src` | Directory containing your React/JSX/TSX source files. |

## Security & Key Handling

- Both keys are passed from GitHub Secrets over HTTPS and masked automatically in GitHub Actions logs.
- Your `gemini_api_key` is forwarded via request header for inference only and is not persisted on the server.
