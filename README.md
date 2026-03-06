# Personal Website (Lyra Jiang)

Simple static personal website with auto deploy to GitHub Pages.

## Run locally

```bash
cd "/Users/tianmei/Documents/New project"
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## CI/CD + Deploy (GitHub Pages)

1. Create a GitHub repo and push this project to the `main` branch.
2. In GitHub, go to `Settings` -> `Pages`.
3. Set `Build and deployment` source to `GitHub Actions`.
4. Push any commit to `main`.
5. GitHub Actions workflow `.github/workflows/deploy.yml` deploys the site automatically.

Your GitHub profile: `https://github.com/lyrajjj`
