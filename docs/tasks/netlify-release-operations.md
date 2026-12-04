# Prepare the audited snapshot for Netlify

## Intent

Make the exact audited prototype source repeatable to build and safe to publish from the public fork. Define how to verify, monitor, and roll back a release.

## Acceptance criteria

- Preserve the audited source under `2026-12-03-current-app-source/`; do not replace the fork's existing root application.
- Configure Netlify from the repository root with `netlify.toml`, using the snapshot's Node version, build command, and `dist` output.
- Add a root GitHub Actions workflow that runs the snapshot's full verification and participant-package check when the snapshot or deployment configuration changes.
- Document the pre-release gate, Deploy Preview, release record, post-release smoke test, rollback, incident owner, and reporting channel.
- Use synthetic sample data only. Do not publish the local readiness report, generated build/test output, credentials, or real applicant data.
- Review `FEATURES.md`; this change does not alter application behavior, so the register does not need an update.
- Do not publish or deploy production as part of this preparation. A pull request review, green CI, Netlify connection, and live smoke test remain required before release.

## Validation

The user previously reported a successful `npm run check` for this exact audited snapshot on 2026-12-04: 27 unit tests, 34 Playwright journeys, package verification, and production build. The new root workflow and Netlify configuration were reviewed against the snapshot's existing scripts and lockfile. CI must pass on the pull request before the snapshot is considered ready for release.
