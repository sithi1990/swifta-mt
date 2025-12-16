## Identify 2-3 specific security vulnerabilities in this implementation. Explain each one clearly.
### Answers:
-	No authentication and authorization logic implemented
-	Any user can access records belonging to any organization. 
-	Return all columns of the items table.

## What would an attacker be able to do with these vulnerabilities?
### Answers:
-	Any user can access items even without login to the system.
-	User can pass any other organizationId which he/she does not belong to. 
-	Users can read any columns of the items table even if there is sensitive information

## Beyond this specific endpoint, what other parts of the system might have similar issues?
### Answers:
-	Passing organization is as query string parameter: Instead, better to use organizationId from user access token. 
-	Accessing data access related logic in API endpoint itself. It is better to move it to a separate data access layer.

# Write the SQL statements to implement RLS policies for the items table:

## Enable RLS on the table
`ALTER TABLE items FORCE ROW LEVEL SECURITY;`

## Create policies for SELECT, INSERT, UPDATE operations

`CREATE POLICY items_select_policy
ON items
FOR SELECT
USING (
  organization_id = current_setting('app.organization_id')::int
);`

`CREATE POLICY items_insert_policy
ON items
FOR INSERT
WITH CHECK (
  organization_id = current_setting('app.organization_id')::int
);`

`CREATE POLICY items_update_policy
ON items
FOR UPDATE
USING (
  organization_id = current_setting('app.organization_id')::int
);`


`CREATE POLICY items_delete_policy
ON items
FOR DELETE
USING (
  organization_id = current_setting('app.organization_id')::int
); `

## Ensure each organization can only access their own data

Login to the DB server as a user instead of user with a superuser role and execute following command. Then it will return only records belongs to organization_id = 1. 

`SET app.organization_id = '1';`

`SELECT * FROM public.items`

# Explain how you would set the tenant context for each request:

## Where in the application flow does this happen?
Better implement a middleware to inject the app.organization_id extrat from the access token claims.
## What PostgreSQL features would you use? 

## Show example code

Middleware code.

```export function dbTenantInjector(req, res, next) {
  db.connect().then(async (client) => {
    req.db = client;

    res.once("finish", () => {
      client.query("ROLLBACK").catch(() => {}).finally(() => client.release());
    });

    await client.query("BEGIN");
    await client.query("SET LOCAL app.organization_id = $1", [
      req.user.organizationId,
    ]);

    next();
  }).catch(next);
}
```


Configure middleware pipeline to use dbTenantInjector

```
import { dbTenantInjector } from "./dbTenantInjector.js";

app.use(authMiddleware);
app.use(dbTenantInjector);

app.get("/api/items", async (req, res) => {
  const { rows } = await req.db.query("SELECT * FROM items");
  res.json(rows);
});
```


# Rewrite the API endpoint to use your RLS solution:

## What changes are needed in the code?
need to configure middleware pipeline.

## How does authentication fit in?
Authentication middleware should be fit prior to the dbTenantInjector since we set the user context by reading the access token using the authMiddleware. The user is accessed in the dbTenantInjector to read the organizationId.

## What happens to the WHERE clause?
Don't need to put the where clause since it is haddled by RLS

## Bonus: How would you handle a "super admin" user who needs to see all organizations' data?
Use defferent user login to the connect to the database with the role with BYPASSRLS.

# Describe your testing strategy for verifying tenant isolation:

## What specific test cases would you write?
Test organization_id = 1 should return items of only organization 1
Test organization_id = 2 should return items of only organization 2
Test organization_id = 2 should not return items of organization 1
Test superuser senario should return all the organization items.
Test insert only belongs to organization context.
Test update only belongs to organization contaxt.
Test delete only belongs to organization context.

## How would you simulate different tenant contexts?
Use 3 different access tokens belongs to org 1 org 2 and admin and do the select/insert/update/delete related integration test with that access tokens.

## What tools would you use?

Use API integration test using Jest test runner and *supertest* to write HTTP integration tests.
Manual check in DB level using pgAdmin

## What edge cases should we be concerned about?
Provide meaningful validations if the invalid organizationId

# Performance implications:

## How does RLS affect query performance at scale?
If not properly indexed full table scan per tenant

## What indexing strategy would you recommend?
Create index for organization_id field
ex:
CREATE INDEX idx_items_org ON items (organization_id);

## Any concerns about RLS overhead?
If requently query across all tenants this will be a overhead. 

# Database migrations:

## How do you safely migrate schema changes across all tenants?
Use the shared schema for all tenants and the schema should be compatable with old version and new version of the application. 
Also it is better if use ORM tool like Prisma to generate migrations and deploy the migrations to the databases.

## What happens if a migration fails halfway through?
If we use Prisma to deploy migration it automatically run the migration within a transaction. So if any error it rollback to the previous state of the DB.

## How do you test migrations before production?
Run migration before snapshot of current production db in staging environment.

# Alternative approaches:

## When might you choose a different tenant isolation strategy?
- Tenant needs hard isolation so it is better to use database per tenant
- If users need custom schemas per tenet it is better to use Schema per tenant.

## What are the trade-offs between RLS vs. schema-per-tenant vs. database-per-tenant?
- RLS: cheapest, easiest migrations, best for many small tenants, weak isolation.
- Schema-per-tenant: stronger isolation, harder migrations
- Database-per-tenant: strongest isolation & compliance, highest cost and ops complexity.



