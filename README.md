# CIAG Actions template-injection PoC (CosmosOS/Cosmos)

Minimal public mirror used to dynamically verify GitHub Actions template-injection
findings in `.github/workflows/build-tools.yml` and the
`kernel-tests.yml -> kernel-test-results.yml` `workflow_call` chain of
CosmosOS/Cosmos.

Each `f*.yml` file copies, verbatim, the `pull_request` trigger `paths` filter,
the workflow-level `env` block and one `run:` sink step of the upstream
workflow, plus an independent verification step. The base branch holds the
upstream (benign) values; a pull request branch carries the injected values in
its own copies of those workflow files, exactly like a pull request that edits
`.github/workflows/build-tools.yml` upstream.

The sink steps are the real upstream commands (`curl`, `cp`, `cd`,
`Compress-Archive`, `actions/github-script`), never a simulation.
