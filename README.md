# release-workflow

The workflow that releases a Prodeko app to the cluster. An app's repository
calls `.github/workflows/release.yml` from a workflow of its own; the comment
at the top of that file shows the call and where its three values come from.

The repository is public so that public and private app repositories can both
call the workflow. It holds no secret: a run logs in to Azure as the calling
repository's own release identity.

The workflow pushes the image with the tag `<app>-<commit hash>`, and the
release artifact's revision starts with the same tag.

## Building the image

By default the workflow builds the `Dockerfile` at the repository's root. An
app that needs something else passes these inputs besides the three values:

| Input | Value | Default |
| --- | --- | --- |
| `context` | The directory the image is built from | `.` |
| `dockerfile` | The Dockerfile's path from the repository's root, not from the context | `Dockerfile` in the context |
| `build-args` | One `NAME=value` on each line | None |
| `postgres-image` | The Postgres image to run beside the build | None, no database |

Build arguments end up in the image, where anyone who can pull it can read
them. They must not hold secrets.

## A database during the build

With `postgres-image` set, the build reaches an empty Postgres database on port
5432 of `localhost`. The user, the password and the database are all named
`postgres`. The app's Dockerfile decides which build argument takes the URL:

```yaml
postgres-image: postgres:18-alpine
build-args: |
  DATABASE_URL=postgres://postgres:postgres@localhost:5432/postgres
```

Every run starts with an empty database, but a build step can come from an
earlier run's cache. A step that reads tables therefore belongs in the same
`RUN` as the migrations that create them.
