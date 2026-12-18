# Manual gem publication

Use `lesli-release-gem.yaml` to publish an existing Lesli gem on demand. The
version comes from the gemspec, which loads the package's Ruby version file.
There is no version input, automatic version increment, tag, or GitHub Release.

## Requirements

- One gem per repository, already registered on RubyGems.org.
- A committed Gemfile and lockfile that can install on Linux without local paths.
- `bundle exec rake test` runs the standalone suite.
- `bundle exec rake build` produces exactly one package under `pkg/`.
- Compiled assets required by the gem are committed before publication.

The publication workflow reruns standalone tests on the exact selected commit.
It does not replace CI security scans or host integration tests: verify those
checks on the same commit before publishing.

## Caller workflow

Create `.github/workflows/lesli-release-gem.yaml` in each gem or engine repository.
Keep the filename identical to the shared workflow:

```yaml
name: "Publish gem"

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  publish:
    permissions:
      contents: read
      id-token: write
    uses: LesliTech/LesliActions/.github/workflows/lesli-release-gem.yaml@master
    with:
      ruby-version: "3.3"
```

Push the shared workflow to LesliActions before adding callers. GitHub displays
the manual Run workflow button once the caller exists on the default branch.
Select the branch containing the version commit when starting the run; the
workflow checks out that run's commit even if the branch advances afterward.

## RubyGems setup

Create a GitHub environment named `release` in each consuming repository. Limit
its deployment branches to the branches used for publication, such as `master`.

Configure a Trusted Publisher for each existing gem on RubyGems.org:

| Field | Value |
|---|---|
| Repository owner | `LesliTech` |
| Repository name | The gem repository, for example `LesliView` |
| Workflow filename | `lesli-release-gem.yaml` |
| Workflow Repository Owner | `LesliTech` |
| Workflow Repository Name | `LesliActions` |
| Environment | `release` |

The workflow repository fields identify the reusable workflow, while the
repository fields identify the gem being published. No permanent RubyGems API
key is stored in GitHub. Authentication uses short-lived OIDC credentials.

This initial workflow targets existing gems. A first-ever publication needs a
pending trusted publisher and its owner ID; that path is not configured here.

See the official [Trusted Publishing guide](https://guides.rubygems.org/trusted-publishing/)
and [RubyGems credentials action](https://github.com/rubygems/configure-rubygems-credentials).

## Publish a version

1. Finish the changes, compile any assets, and update the Ruby version constant.
2. Commit and push. Confirm the normal CI checks pass for that commit.
3. Open **Actions → Publish gem → Run workflow** in the gem repository.
4. Select the intended branch and start the workflow.
5. Check the publication summary for the package name, version, and commit.

The workflow tests, builds, checks RubyGems for the version, preserves the package
as an Actions artifact, and publishes that same file with `gem push`. Failures
stop publication. Concurrent publication runs for the same repository are
serialized without cancelling a running push.

Published versions cannot be overwritten. If the push succeeded but a later
step failed, check RubyGems before retrying; a repeated run will reject an
already-published version. Publish dependencies before packages that require
their new versions, and wait until RubyGems serves them before starting dependents.

## Later: add release tags

TODO: before maintaining production releases, add a version tag such as
`v5.2.0` pointing to the exact published commit. This provides a permanent source
reference independent of Actions log and artifact retention. The manual trigger
can remain; GitHub Releases are optional.

For now, record the commit from the workflow summary when tracing a publication.
The workflow deliberately has no permission to write repository contents and
does not call `rake release`.

<section class="lesli-markdown-info">
    <p><a target="blank" href="../LesliBuilder/tools/LesliActions/tree/master/docs/gem-publication.md"><i class="ri-external-link-fill"></i>&nbsp;Edit this page</a><p/>
    <p><b>Last Update: </b>2026/11/30</p>
</section>

<!-- This code was automatically generated -->
<!-- to update this docs please run rake docs:build -->

