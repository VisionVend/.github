# Security Policy

This file lives in the VisionVend `.github` repo, so it is the default
security policy for every VisionVend org repo that does not define its
own. A repo's own `SECURITY.md` always takes precedence over this one.

## Reporting a vulnerability

Do **not** open a public issue for a security problem.

Report it privately, either:

- Through GitHub private vulnerability reporting for the affected
  repository, when that repository has it enabled (the "Report a
  vulnerability" option under the repository's Security tab), or
- By email to **info@vision-vend.com**.

Please include:

- The affected repository, and the version, release, or commit if you
  know it
- A description of the vulnerability and its potential impact
- Steps to reproduce, a proof of concept, or any logs that help
  demonstrate the issue, with any secrets redacted

Reports are acknowledged and investigated, and reporters receive updates
during remediation. Reporters are requested to allow a reasonable
opportunity for remediation before public disclosure. Reporters who wish
to be named are credited once a fix is released.

## Acknowledgement window

- Reports are acknowledged within **3 business days** of receipt.
- An initial assessment (whether the report is in scope and its
  apparent severity) is provided within **5 business days** of receipt.
- If no acknowledgement arrives within those windows, please re-send
  the report to **info@vision-vend.com** and say it is a re-send.

## Safe harbor

Good-faith security research carried out under this policy is
authorized. No legal action will be taken against a reporter for
research that:

- Follows this policy and is reported privately as described above
- Makes a good-faith effort to avoid privacy violations, data
  destruction, and interruption or degradation of services
- Accesses only the minimum data needed to demonstrate the vulnerability
- Gives a reasonable opportunity for remediation before any public
  disclosure

If a third party (for example, a hosting or platform provider) takes
action over research that followed this policy, VisionVend will state
that the research was authorized under this policy.

## Scope

This policy covers the software published in VisionVend repositories.
Please report against the current `main` branch, or say which release
or deployed version is affected if the issue is specific to one.

Reports about the security of third-party software that VisionVend
repositories depend on are best sent to that software's own maintainers
as well, so the fix can land upstream.
