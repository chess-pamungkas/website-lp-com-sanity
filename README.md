# Oqtima website (LP COM)

Gatsby frontend for [oqtimalp.com](https://oqtimalp.com). All builds use **FSA** (`GATSBY_ENTITY=FSA`).

## 1. Local development

1. Copy `.env.example` to `.env.development` (Gatsby loads it for `gatsby develop`).
2. Defaults match dev: API `https://dev-back.oqt-ima.com/` (do not use raw ALB URLs in env files).
3. Default site URL: `http://localhost:8000`

## 2. Environment files (CI / manual deploy)

| File | Use |
|------|-----|
| `.env.example` | Template for local dev; not used in CI |
| `.env_dev_com` | Dev (`dev-lp.oqt-ima.com`) |
| `.env_staging_com` | Staging (`lp.oqt-ima.com`) |
| `.env_prod_com` | Production (`oqtimalp.com`) |

Set `GATSBY_OQTIMA_API_URL` per environment in each file. Workflows copy the matching file to `.env.production` before `npm run build`.

## 3. Deployment

GitHub Actions workflows under `.github/workflows/` deploy to S3.
