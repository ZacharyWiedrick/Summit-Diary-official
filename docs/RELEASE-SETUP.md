# Summit Diary release setup

The owner of this repository, ZacharyWiedrick, is the initial proposed approver. Confirm the creator's identity and ownership before enabling releases. Change CODEOWNERS and the workflow's RELEASE_OWNERS together through review if necessary.

## Required GitHub settings

In Settings → Rules → Rulesets, create an active branch ruleset for main. Require pull requests, one approval, code owner review, dismissal of stale approvals, approval of the latest reviewable push by someone else, resolved conversations, and up-to-date required checks. Block deletion and force pushes. Leave bypass actors empty. Require the successful Netlify preview status from the Netlify GitHub App after connecting the site. Restrict repository write/admin access to trusted human owners. Contributors and AI work in forks. Enable repository auto-merge after protection is active. The included workflow requests native auto-merge for PRs and fails closed when required protections are missing. Review and test its behavior before use.

GitHub Free supports these rules for public repositories. Public code is readable by anyone. Review all files for secrets and confirm the creator agrees to publish source before importing it. Admins can change protections. Do not share owner credentials with agents. Owners cannot approve their own PRs.

## Netlify

The creator connects the official repository in Netlify, selects main as the production branch and enters the actual game build and publish settings. Enable Deploy Previews and GitHub commit status notifications. Disable branch deploys and keep production secrets out of preview builds. Restrict Netlify publishing access to trusted owners. Lock the existing production deploy during initial setup. After checking protections, test a harmless PR and verify the preview, stale approval dismissal and automatic merge. Unlock publishing only after verifying the approved production build.

## Game import

Import the original editable game source, assets and build configuration from the creator through a reviewed branch. The repository currently has no game source. A playable preview requires the source and a working Netlify build.

## Review and rollback

Use the GitHub Pull requests tab as the dashboard. Review Files changed and the Netlify preview for the latest commit. Approve, request changes or close the PR. GitHub merges when all required checks pass. Netlify publishes main. To restore service, lock publishing and publish a previous approved production deploy. Submit a source revert through the same review process before resuming automatic publication.

## Steam

Keep desktop build scripts and shared assets in the repository. Add a required desktop build check when the source is available. Build release artifacts from approved commits and record their hashes. Keep Steam credentials in a protected release environment and use a private Steam beta for testing. An authorized owner promotes the verified Steam build. Steam publishing is not configured.

## Validation

Test with a separate contributor fork. Confirm a direct push to main fails, a PR without owner approval cannot merge, a new commit dismisses the old approval, and a failed preview blocks merging. Verify the approved build and rehearse rollback. The workflow requires GitHub Actions write permission for contents and pull requests; keep fork workflows read-only and do not expose secrets. The privileged workflow uses trusted base code and never runs contributor code.
