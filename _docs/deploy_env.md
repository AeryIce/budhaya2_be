# Budhaya2 Deploy Env Cheatsheet

## Branch policy
- `dev` = development (work branch)
- `main` = production (protected; update via PR only)

## Railway (BE) variables (minimum)
Set these in Railway Variables:

- APP_ENV=production
- APP_DEBUG=false
- LOG_CHANNEL=stderr
- APP_KEY=<<copy from local .env APP_KEY>>
- APP_URL=<<railway service URL>>

## Vercel (FE) variables (later, when BE is up)
- NEXT_PUBLIC_API_BASE_URL=<<railway BE base URL>>