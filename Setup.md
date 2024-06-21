# Requirements
- A [PostgreSQL](https://www.postgresql.org) database
  - An easy way to throw up a quick database is using a Docker/[Podman](https://podman.io), but you can also install it systemwide

&nbsp;

# Setup
First: clone the repo, create a Postgres database, and add a `.env` file in the following format to your project root:
```

DATABASE_URL="postgresql://user:password@localhost:5432/dbname?schema=public"
DATABASE_NAME="dbname"
DEBUG=true

```

Then install the dependencies, generate prisma's client code, and run the migrations:
```sh
pnpm install
npx prisma migrate deploy
npx prisma generate
```

Finally, you can start a local development server with:
```sh
pnpm dev
```
