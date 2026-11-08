# Security policy

## Supported versions

Only the latest minor version receives security fixes.

| Version | Supported |
|---------|-----------|
| 0.1.x   | ✅        |
| < 0.1   | ❌        |

Echo runs on PHP 8.1 and later, Symfony 6.4, 7.x and 8.x, Doctrine ORM 2.17+ or 3 and DBAL 3.6+
or 4. The oldest and newest lines are tested on each push (PHP 8.1 with Symfony 6.4, PHP 8.2
with Symfony 7.4, PHP 8.4, PHP 8.5 with Symfony 8; see `.github/workflows/tests.yml`), as well
as `composer audit` on the dependencies.

## Reporting a vulnerability

Please **do not open a public issue** for a vulnerability.

Report it privately through GitHub: on this repository, open the **Security** tab and click
**Report a vulnerability**
(<https://github.com/acencyril/echo-bundle/security/advisories/new>).
If you cannot use GitHub, write to **cdelage.dev@gmail.com** with the subject "Security", in
English or French.

Include what you can: the affected version, the configuration, the steps to reproduce, and
what an attacker gains. You will get an answer within 72 hours. A confirmed vulnerability is
fixed within 7 days. Once a fix is released, a GitHub security advisory is published with
credit to you, unless you prefer otherwise. This is best effort: Echo has a single
maintainer, and the policy says so rather than promise more.

In scope: a value a visitor controls (an event's context, the user agent) that changes an
email beyond its own line (headers, recipients) or reaches the database other than as data,
more immediate emails than `throttle` allows, or an `event()` call that throws into the
application.

The full disclosure policy (timelines, safe harbour, scope):
<https://mirelabs.fr/en/responsible-disclosure>.

## Versions

Echo follows [SemVer](https://semver.org/). While it is in 0.x, a minor version (0.1 → 0.2)
may change behaviour or configuration: every such change is in `CHANGELOG.md`, with what you
have to do. A patch version (0.1.1 → 0.1.2) never does.
