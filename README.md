# release-workflow

The workflow that releases a Prodeko app to the cluster. An app's repository
calls `.github/workflows/release.yml` from a workflow of its own; the comment
at the top of that file shows the call and where its three values come from.

The repository is public so that public and private app repositories can both
call the workflow. It holds no secret: a run logs in to Azure as the calling
repository's own release identity.
