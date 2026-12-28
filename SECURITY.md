# Security policy

## Scope

DDEV Manager is a Visual Studio Code extension that manages local
[DDEV](https://ddev.com) projects. It runs commands on your computer and in
DDEV containers, and it assumes that you trust the projects you open, their
`.ddev/` configuration, and their add-ons.

Please report security issues that affect developers using the extension as
intended. Examples include:

- Commands that run on the host or in a container without the developer
  intending it, for example through a crafted project name, path, or setting
- Unauthorized access to host files, credentials, or databases
- Sharing that exposes more than the developer chose to share, or that stays
  active after the developer stops it
- Credentials or private files included in a published extension package, or
  tampering with a release

Running hooks, tasks, or commands from a trusted project, using DDEV's
documented local database credentials, and making a project public with the
Share command are expected behaviors.

Report vulnerabilities in other software to its maintainers:

- DDEV itself: the [DDEV security policy][ddev-security]
- An application running in DDEV, a third-party add-on, a Docker provider, or
  a sharing service such as ngrok or Cloudflare: that project or vendor

If the extension causes the security impact by the way it uses that software,
report it here. For a vulnerable dependency, include the advisory ID if
available and how the issue affects someone using the extension. If you are
unsure whether a finding is in scope, report it privately and describe the
potential impact.

## Supported versions

Security fixes go into a new release of the extension. Please check whether the
issue affects the latest version, if you can do so safely.

## Reporting a vulnerability

Use [**Report a vulnerability**][report] on GitHub. Keep potential
vulnerabilities out of public issues, discussions, and chat so maintainers can
review them privately and coordinate disclosure.

Include the versions of DDEV Manager, VS Code, and DDEV, your operating system,
and your Docker provider. Describe the setup, the steps to reproduce the issue,
whether it occurs with default settings, what access someone would need, and
what they could access or change. Redact credentials, tokens, and private
project data.

[ddev-security]: https://github.com/ddev/ddev/security/policy
[report]: https://github.com/ddev/vscode-ddev-manager/security/advisories/new
