# Development workflow

`main` is the accepted source baseline. Runtime changes reach it after successful
relevant device testing of an approved feature-branch trial. It is not a claim
that every change is currently installed on the TV or Pi. [TRIAL.md](docs/history/initial-trial-2026-11-07.md) and the companion HA deployment
notes identify actual deployed revisions and remaining acceptance checks.
Read [AGENTS.md](AGENTS.md) before acting.

## One coherent change at a time

1. Start a short-lived branch from current `main`, for example
   `feature/bom-weather`, `feature/portrait-layout` or `docs/trial-results`.
2. Keep changes focused, preserve unrelated work and use synthetic test data.
3. Run the relevant local checks and open a pull request describing the problem,
   resulting behaviour, validation and limitations. Link the scope/decision record and
   companion PR when both repositories change.
4. Review the exact diff and CI results. For runtime changes, obtain approval for
   the named trial deployment and device checks, preserving rollback artifacts.
5. Trial-deploy the exact feature-branch commit while keeping the PR open. Record
   its revision, artifact hashes and relevant live/device acceptance results.
   Fix and retest on the same branch if acceptance fails. A relevant untested or
   failed check keeps the acceptance gate open; explicitly scope unrelated checks.
6. Document results, limitations, rollback and testing-session closeout. Then seek
   merge approval, merge the accepted work and retire the incorporated branch.
   A runtime change after testing requires appropriate retesting of that revision.

After a PR merges into `main`, delete its remote source branch unless it is
explicitly retained for active work or device acceptance. Never delete `main`;
keep unrelated unmerged or active branches. This cleanup is a repository-hygiene
step and does not merge, deploy or accept any remaining revision.

Documentation-only changes use review and relevant local checks without an
unnecessary device deployment. Local/CI success alone never establishes physical
acceptance. Deployment approval and merge approval remain separate. This sequence
was selected on 8 November 2026 and replaces merging runtime work before trials.

A coherent feature can use several PRs. No permanent development or staging branch is
needed. Do not rewrite published history to make it look tidy. Old work that is
superseded rather than merged needs an explicit audit and a recoverable reference
before its branch is retired.

Bravia owns reusable Android/host code, packaging, interfaces and tests. HA owns
household configuration and deployment notes. Keep personal location, photos,
options, runtime data, credentials, backups and signing material out of Git.
The repository's visibility is a separate decision; branch consolidation does
not authorise making a private project public.

## Automated and local checks

GitHub Actions runs the Node host tests, local app packaging/server syntax check
and JVM policy assertions on pull requests and pushes to `main`. This refresh adds
local Markdown validation and unsigned Android resources/Java/DEX compilation.
Its token has
read-only repository permissions, and action dependencies are pinned to commits.
It does not sign/publish an APK, connect to HA/TV or deploy anything.

Host checks need Node 22 or later:

```sh
npm test
npm run test:docs
npm run check:docs
node tools/package-addon.mjs
node --check build/bravia_ambient/server.mjs
node --check build/bravia_ambient/notices.mjs
node -e "import('./build/bravia_ambient/server.mjs')"
```

Run the policy harness with JDK 21, creating the output directory first:

```sh
mkdir -p build/policy-tests
javac -d build/policy-tests android/src/au/wright/ambient/Policy.java android/src/au/wright/ambient/PhotoPresentation.java android/test/PolicyTest.java android/test/PhotoPresentationTest.java android/src/au/wright/ambient/WeatherPresentation.java android/test/WeatherPresentationTest.java android/src/au/wright/ambient/NoticePresentation.java android/test/NoticePresentationTest.java
java -cp build/policy-tests PolicyTest
java -cp build/policy-tests PhotoPresentationTest
java -cp build/policy-tests WeatherPresentationTest
java -cp build/policy-tests NoticePresentationTest
```

For a full Windows build without signing:

```powershell
./tools/build-android.ps1 -JavaHome $env:JAVA_HOME -SdkRoot $env:ANDROID_HOME -Unsigned
```

The [setup guide](docs/getting-started.md) covers portable tools and local signed
builds. The CI Windows job calls the same unsigned command; no key or deployment
credential is required. Missing prerequisites fail without SDK version fallback.
For this refresh, `chore/repository-polish` starts from the notice branch; any
later PR targets `feature/household-alerts`, so its review excludes runtime work.
CI policy assertions do not replace Android compilation, signature verification
or Sony rendering/input/performance tests.

## Milestones and releases

Use an appropriate version increment and a release tag for a reviewed software
milestone rather than keeping distinct deployments under the same version string.
Release notes should explain changes, validation, known limitations and upgrade
implications. A tag identifies source; it does not prove a household deployment.
No release, APK publication or signing-key change is part of repository
consolidation. Follow [MAINTENANCE.md](MAINTENANCE.md) for approved device sessions.
