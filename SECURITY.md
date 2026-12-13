# Security policy

## Reporting a vulnerability

Please do not report security vulnerabilities in public issues, pull requests or discussions.

Report them privately through GitHub instead:

1. Open the [Security tab](https://github.com/p0ja/BookReviewAPI/security) of this repository.
2. Click **Report a vulnerability**.
3. Describe the problem, the affected endpoint or file, and the steps to reproduce it.

Only the maintainers can see the report. You will get an answer there, and the advisory is
published once a fix is released.

## Supported versions

There are no releases yet: fixes go to the `master` branch only.

## Dependencies

Known advisories in the locked Composer packages are checked daily by the Security audit
workflow (`.github/workflows/audit.yml`). A vulnerability in a dependency itself should be
reported to that project.
