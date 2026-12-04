# Netlify release and incident handling

**Date:** 2026-12-04
**Status:** Agreed
**Scope:** Audited DoRoboty.ai training prototype only

## Decision

Use Netlify to host the audited static prototype in `2026-12-03-current-app-source/`. This is a fictional training case. Keep all use on synthetic data; do not enter real CVs, credentials, or applicant information.

Iza Jaglińska is the first person to respond to incident reports. The reporting channel is `izabela.jaglinska@allegro.com`.

## Release and repeatability

1. The release source is the snapshot folder, not the existing application at the repository root. The root `netlify.toml` sets the base directory to `2026-12-03-current-app-source`, runs `npm run build`, and publishes `dist`. Netlify reads the Node version from the snapshot's `.nvmrc`. See [Netlify file-based configuration](https://docs.netlify.com/build/configure-builds/file-based-configuration/) and [build configuration overview](https://docs.netlify.com/build/configure-builds/overview/).
2. Before release, require the root `Audited snapshot CI` workflow to pass for the commit being released. It installs from the snapshot lockfile, runs `./scripts/verify`, and verifies the participant package. The workflow is stored at the repository's root because GitHub does not discover workflow files nested inside the snapshot folder.
3. Review the Netlify Deploy Preview for the candidate commit before promoting it to the production branch. See [Netlify Deploy Previews](https://docs.netlify.com/deploy/deploy-types/deploy-previews/).
4. For each production release, record the Git commit, production URL, Netlify deploy ID, and immutable deploy permalink. Keep this release note with the project.

## Rollback

Rollback if the home page or a key user journey fails, the smoke test fails, or the site exposes unintended data.

In Netlify, open **Deploys**, select the previous successful production deploy, and choose **Publish deploy**. This republishes the retained deploy without rebuilding it. Then lock or pause automatic publishing until the fix is ready, because a later Git-triggered production deploy can overwrite the rollback. Run the smoke test again after rollback. See [managing Netlify deploys](https://docs.netlify.com/deploy/manage-deploys/manage-deploys-overview/).

## Smoke test after publishing

Use a fresh browser profile and synthetic example data only:

1. Open the production URL. Confirm the page, search, filters, fonts, and images load.
2. Select a sample person, open an offer, save it, complete the simulated application, and review the employer-side decision flow.
3. Refresh the page and confirm the expected exercise state remains. In settings, check export, import, and reset using a disposable copy of sample data.
4. Check a narrow phone layout and the browser console for unhandled errors or missing resources.

If a key journey fails, roll back and retest the previous deploy.

## Incident reports and error checks

- **First responder:** Iza Jaglińska. **Contact:** `izabela.jaglinska@allegro.com`.
- Subscribe this address to failed-deploy notifications in Netlify and inspect the deploy status and build log after every release. Limit deploy-log visibility to site members if the repository is public. See [Netlify deploy notifications](https://docs.netlify.com/deploy/deploy-notifications/) and [Netlify logs](https://docs.netlify.com/manage/monitoring/logs/).
- The prototype is a static frontend with no backend. Netlify build/deploy logs do not capture JavaScript errors in a participant's browser. For this first release, use manual reports rather than collecting form contents through telemetry.
- A report should include the time, browser and device, page URL, and steps to reproduce. Remove private details from screenshots. Do not send CVs, exported scenario JSON, passwords, or personal data.

## Readiness boundary

A green CI workflow and Deploy Preview do not mean the production site has been published. The release still needs an approved pull request, a connected Netlify site, a successful production deploy, and the smoke test above.
