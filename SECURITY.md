# Security policy

## Reporting a vulnerability

Report it privately through GitHub: open the affected repository's **Security** tab and choose
**Report a vulnerability**. Please do not open a public issue or pull request for it.

Include what you found, the versions affected, and a configuration or code that shows it. You
will get an answer in the advisory, and a fix is prepared there before it is published.

## What counts

For example:

- a record that reaches a sink its configuration should keep it from, or a veto that can be
  bypassed;
- the value of a secret sink option showing in diagnostics, dumps or redacted exports;
- a configuration that makes an implementation hang or use excessive memory, such as a regular
  expression in the portable dialect.

Configuration values come from whoever sets the environment. A slow pattern in the native regex
dialect, which the spec documents as a performance risk, is not a vulnerability by itself.

## Supported versions

CLOGD is at 0.x: only the latest release of each package gets fixes.
