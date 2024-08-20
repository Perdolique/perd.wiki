# Required actions

1. Install Docker (required for the local database)
2. `docker compose up -d`
3. `echo "DATABASE_URL=postgres://perd:perd@127.0.0.1:5432/perd" > .env`
4. `npm run db:migrate`