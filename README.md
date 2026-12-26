# clogd/.github

Files shared by every repository in the [clogd](https://github.com/clogd) organization. GitHub
uses them only from `clogd/.github` itself, which must stay public.

## Contents

- `profile/README.md`: shown on the organization's profile page.
- `CODE_OF_CONDUCT.md`: the code of conduct of every repository that has none of its own.
- `SECURITY.md`: how to report a vulnerability, for every repository without a policy of its own.
- `CONTRIBUTING.md`: where a change goes, commit messages and checks, for every repository
  without a guide of its own.
- `.github/ISSUE_TEMPLATE/` and `.github/pull_request_template.md`: the issue forms and pull
  request template of every repository that has none of its own: a bug and a feature form, and
  links that send spec questions and vector disagreements to clogd-spec, which has its own forms.
- `renovate-config.json`: the shared Renovate preset. A repository's `renovate.json` extends
  `github>clogd/.github:renovate-config`.
