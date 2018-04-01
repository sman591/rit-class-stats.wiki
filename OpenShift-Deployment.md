To deploy:

```bash
oc new-app config/openshift.yml
````

Updating a resource is as simple as `oc delete`-ing the old resource and re-running the above command. This will automatically re-create the missing resources.

## PostgreSQL Extensions

The `citext` extension is required, and can only be enabled via the admin postgres user.

SSH into the running PostgreSQL container and open a psql session:

```bash
$ oc rsh dc/postgresql
$ PGPASSWORD=$POSTGRESQL_ADMIN_PASSWORD psql -h postgresql $POSTGRESQL_DATABASE postgres
```

From there, execute `create extension citext;` and quit. Then, rollout a new web deployment:

```bash
$ oc rollout latest web
```