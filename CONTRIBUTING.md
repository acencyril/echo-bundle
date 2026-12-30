# Contributing

Thanks for helping with Echo. Small, focused pull requests are the easiest to
review and merge.

## Setting up

```bash
git clone https://github.com/acencyril/echo-bundle
cd echo-bundle
composer install
vendor/bin/phpunit
```

## Trying it in an application

A path repository avoids round trips through GitHub while you work:

```json
{ "repositories": [ { "type": "path", "url": "../echo-bundle" } ] }
```

```bash
composer require acencyril/echo-bundle:@dev
```

## Before a pull request

```bash
vendor/bin/phpunit
composer validate --strict
```

- Add or update a test for every behaviour change.
- Add a line under `## [Unreleased]` in `CHANGELOG.md`.
- When a behaviour changes, update both `README.md` and `README.fr.md`.
- Keep the change scoped to one thing; unrelated clean-ups go in their own
  pull request.

Questions are welcome on the issue before you start, and a short comment there
stops two people from working on the same thing at once.
