# Hasura GraphQL Engine on DigitalOcean App Platform

Hasura GraphQL Engine is a blazing-fast GraphQL server that gives you **instant, realtime GraphQL APIs over Postgres**, with [webhook triggers](https://github.com/hasura/graphql-engine/blob/master/event-triggers.md) on database events for asynchronous business logic.

Hasura helps you build GraphQL apps backed by Postgres or incrementally move to GraphQL for existing applications using Postgres.

Read more at [hasura.io](https://hasura.io) and the [docs](https://docs.hasura.io).

## Prerequisites

- A DigitalOcean account
- A PostgreSQL database (external or DigitalOcean Managed Database)
- Your database connection string in the format: `postgres://user:password@host:port/database`

## Deployment

### Option 1: Deploy via DigitalOcean Dashboard

1. Push this repository to GitHub, GitLab, or a DigitalOcean-connected Git provider
2. Go to [DigitalOcean App Platform](https://cloud.digitalocean.com/apps)
3. Click **Create App**
4. Select your repository and branch
5. DigitalOcean will auto-detect the `.do/app.yaml` configuration
6. Configure the required environment variables (see below)
7. Click **Create Resources** to deploy

### Option 2: Deploy via doctl CLI

1. Install the [doctl CLI](https://docs.digitalocean.com/reference/doctl/how-to/install/)
2. Authenticate with your DigitalOcean account:
   ```bash
   doctl auth init
   ```
3. Create the app:
   ```bash
   doctl apps create --spec .do/app.yaml
   ```

## Environment Variables

Configure these environment variables in the DigitalOcean App Platform dashboard:

| Variable | Type | Description |
|----------|------|-------------|
| `DATABASE_URL` | Secret | PostgreSQL connection string |
| `HASURA_GRAPHQL_ADMIN_SECRET` | Secret | Admin secret for securing the Hasura console |
| `HASURA_GRAPHQL_ENABLE_CONSOLE` | Runtime | Set to `true` to enable the Hasura console |

## Using Hasura

### 1. Open Hasura Console

Once deployed, navigate to your app URL to access the Hasura Console.

### 2. Create a Table

Navigate to `Data -> Create table` on the console and create a table called `profile` with the following columns:

| name   | type                     |
|--------|--------------------------|
| `id`   | Integer (auto-increment) |
| `name` | Text                     |

Choose `id` as the Primary key and click the `Create` button.

### 3. Insert Sample Data

Once the table is created, go to the `Insert Row` tab and insert some sample rows.

### 4. Try out GraphQL

Switch to the `GraphiQL` tab on top and execute the following GraphQL query:

```graphql
query {
  profile {
    id
    name
  }
}
```

## Support & Troubleshooting

- Support & feedback: [Discord](https://discord.gg/vBPpJkS)
- Issue & bug tracking: [GitHub issues](https://github.com/hasura/graphql-engine/issues)
- Follow product updates: [@HasuraHQ](https://twitter.com/hasurahq)
- Talk to us on our [website chat](https://hasura.io)

## Further Reading

- [Building your schema](https://hasura.io/docs/latest/schema/index/)
- [GraphQL Queries](https://hasura.io/docs/latest/queries/index/)
- [GraphQL Mutations](https://hasura.io/docs/latest/mutations/index/)
- [GraphQL Subscriptions](https://hasura.io/docs/latest/subscriptions/index/)
- [Event Triggers](https://hasura.io/docs/latest/event-triggers/index/)
- [Authentication/Access control](https://hasura.io/docs/latest/auth/index/)
- [Database Migrations](https://hasura.io/docs/latest/migrations-metadata-seeds/index/)
