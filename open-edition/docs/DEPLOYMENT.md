# Publishing and deployment

## Add the edition to the existing repository

Keep the legacy `index.html` at the repository root. This release is scoped to the separate `open-edition/` directory and does not change the legacy application's license. Publishing copies under MIT gives recipients continuing rights under that license.

1. Restrict or revoke access to any public production candidate spreadsheet endpoint before publishing or promoting the repository. Browser-side hiding is not access control.
2. Clone the existing repository, create a feature branch, and copy the upgrade contents into its root without replacing the root `index.html` or deleting historical commits.
3. Run `node --test open-edition/tests/matcher.test.js` from the root, commit the new files, and open a pull request for review.
4. Review the diff, including the license scope, and merge when ready. If root-level GitHub Pages is already enabled, the edition can be accessed under the `open-edition/` path without changing the legacy page. Verify after deployment; do not change an existing Pages configuration unnecessarily.
5. Enable Issues and private vulnerability reporting if appropriate.
6. Create a release for the Open Edition after checking the code, CI, screenshots and the public-data boundary. Use `open-edition-v0.1.0` as its suggested release tag. Do not represent the legacy production app as MIT-licensed.

## Initial release checklist

- [ ] Review the complete Git history, included data, and license.
- [ ] Verify the dashboard demo and sample CSV files in a current browser.
- [ ] Run all tests and confirm they pass.
- [ ] Check mobile layout and keyboard navigation.
- [ ] Publish release `v0.1.0` with truthful release notes from `CHANGELOG.md`.
- [ ] Share with real recruiters and developers for optional feedback. Do not buy stars, fabricate usage, or create misleading contributions.

The project supports static hosting; an authenticated production dashboard should remain separate. Never put a production candidate database or spreadsheet access URL in static client-side code.

## For maintainers applying to a support program

Use the actual public repository URL if the project is genuinely open source. State your real role and current project maturity. The presence of a README, MIT license, or release does not establish adoption or guarantee eligibility. If asked for evidence, provide only real usage, feedback and maintenance records that you can verify. Continue maintaining the project in accordance with applicable program rules.
