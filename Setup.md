# Requirements
- Node.js
- One of the *many* node package managers, [pnpm](https://pnpm.io) is recommended
- A [PostgreSQL](https://www.postgresql.org) database
  - An easy way to throw up a quick database is using a Docker/[Podman](https://podman.io), but you can also install it systemwide

&nbsp;

# Setup
First: clone the repo, create a Postgres database, and add a `.env` file in the following format to your project root:
```
DATABASE_URL="postgresql://user:password@localhost:5432/dbname?schema=public"
```

Then install the dependencies, generate prisma's client code, and run the migrations:
```sh
pnpm install
pnpm prisma generate
pnpm prisma migrate deploy
```

Finally, you can start a local development server with:
```sh
pnpm dev
```
