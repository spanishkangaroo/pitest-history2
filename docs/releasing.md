# Releasing

This project uses [Release Please](https://github.com/googleapis/release-please)
to automate versioning, changelog updates and GitHub releases, and publishes to
Maven Central when a release is published.

## Commit conventions

All commits merged to `main` must follow
[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(optional scope)!: <description>
```

Allowed types are `feat`, `fix`, `perf`, `revert`, `docs`, `refactor`, `build`,
`ci`, `test` and `chore`. Pull request titles are validated by the
`PR title` workflow, so each PR title must use the same format.

Pull requests are merged with **squash merges only**, so the PR title becomes the
commit message Release Please reads on `main`.

## Semantic versioning

Release Please derives the next version from the commits since the last release:

| Commit | Bump |
| --- | --- |
| `feat` | minor |
| `fix`, `perf` (and other non-breaking fixes) | patch |
| breaking change (`!` or `BREAKING CHANGE:` footer) | major |

While the project is pre-1.0, `bump-minor-pre-major` is enabled in
`release-please-config.json`, so a breaking change bumps the **minor** version
instead of jumping to `1.0.0` (e.g. `0.1.0` -> `0.2.0` rather than `1.0.0`).

## Release Please flow

The `Release Please` workflow runs on every push to `main` (and can be run
manually). It opens or updates a release pull request that:

- bumps the version in `version.txt` and `.release-please-manifest.json`
- updates `CHANGELOG.md` with the generated release notes

When that pull request is merged, the next run creates the git tag (without a
`v` prefix) and a GitHub release. The files involved are:

- `release-please-config.json` — Release Please configuration, changelog
  sections and package name
- `.release-please-manifest.json` — current released version
- `version.txt` — current version, checked against the release tag before publish
- `CHANGELOG.md` — generated changelog

## GitHub App and secrets

Release Please authenticates with a GitHub App so that releases created by it
can trigger other workflows (such as the publish workflow). Configure a GitHub
App installed on this repository with permissions to read and write contents,
pull requests and issues, then add the following repository secrets:

| Secret | Purpose |
| --- | --- |
| `RELEASE_APP_ID` | GitHub App ID used by Release Please |
| `RELEASE_APP_PRIVATE_KEY` | GitHub App private key (PEM) |
| `GPG_SECRET_KEY` | ASCII-armored GPG private key for signing artifacts |
| `GPG_PASSPHRASE` | Passphrase for the GPG key |
| `CENTRAL_USERNAME` | Maven Central (Central Portal) token username |
| `CENTRAL_PASSWORD` | Maven Central (Central Portal) token password |

Until `RELEASE_APP_ID` and `RELEASE_APP_PRIVATE_KEY` are configured, the
`Release Please` workflow skips the token and release steps and prints a message
instead of failing.

## Maven Central namespace verification

The artifact coordinates are `es.cuadril:pitest-history-plugin`. Before the
first publish, the `es.cuadril` namespace must be verified in the
[Central Portal](https://central.sonatype.com/) for the `cuadril.es` domain
(for example with a DNS TXT record), and a portal user token generated for
`CENTRAL_USERNAME` / `CENTRAL_PASSWORD`.

## Publishing

Publishing is triggered automatically when a GitHub release is published
(`release: types: [published]`). The `Release` workflow:

1. validates the release tag is a semantic version and exports it as `VERSION`
2. checks out the tag and verifies `version.txt` matches `VERSION`
3. sets up Java 17, imports the GPG key and runs `mvn -B verify`
4. runs `./scripts/check-pitest-compatibility.sh`
5. deploys with `mvn -B -Dgpg.passphrase=... -Prelease deploy -Drevision="$VERSION"`
   (tests are **not** skipped)
6. uploads the jar, sources jar and javadoc jar to the GitHub release

## Recovery

Maven Central versions are immutable: a published version can never be
overwritten or deleted. If a publish fails partway through or produces a broken
release, do not retry the same version — fix the problem and release the next
patch version instead.

The `Release` workflow can also be run manually with `workflow_dispatch` and a
`tag` input to republish an existing tag. If no GitHub release exists for that
tag, the artifact upload step is skipped with a warning while the Maven Central
deploy still runs.

## Snapshots

The `Deploy snapshot` workflow is currently maintained in the repository and can
be re-enabled for snapshot publishing on `main` once the first release has been
published and the `CENTRAL_USERNAME` / `CENTRAL_PASSWORD` secrets are configured.
