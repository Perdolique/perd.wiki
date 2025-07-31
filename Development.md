# Required actions

1. Install Docker (required for the local database)
2. `docker compose up -d`
4. `echo "DATABASE_URL=postgresql://perd:perd@db.localtest.me:5432/perd"" >> .env`
5. `echo "LOCAL_DATABASE=true" >> .env` 
6. `npm run db:migrate:local`

# Preview changes locally

~To build a project locally and run it in preview mode before deployment (close to the product environment) you need to create [`.dev.vars`](https://developers.cloudflare.com/workers/configuration/environment-variables/#add-environment-variables-via-wrangler) file with the following content:~ Do not need since [`wrangler@4.27.0`](https://github.com/cloudflare/workers-sdk/releases/tag/wrangler%404.27.0) release. Having `.env` file should be enough.

```env
DATABASE_URL=postgresql://perd:perd@db.localtest.me:5432/perd
LOCAL_DATABASE=true
OAUTH_TWITCH_CLIENT_ID = "woofBark14"
OAUTH_TWITCH_CLIENT_SECRET = "pooqueSrenque88"
SESSION_SECRET = "WoofBarkWoofBarkWoofBarkWoofBaofBarkWoofBarkWoofBark"
WRANGLER_DEV = "true"
```