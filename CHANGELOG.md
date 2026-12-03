# Changelog

All notable changes to this project will be documented in this file.

## [1.2.1] - 2026-12-03

### Bug Fixes

- **deps:** Update symfony/filesystem for CVE-2026-135803 (#17)

### Build

- **deps-dev:** Bump laravel/pint from 1.32.1 to 1.32.2
- **deps-dev:** Bump laravel/pint from 1.32.2 to 1.32.3
- **deps-dev:** Bump phpstan/phpstan from 2.3.5 to 2.3.6
- **deps-dev:** Bump phpstan/phpstan from 2.3.6 to 2.3.7
- **deps-dev:** Bump predis/predis from 3.7.1 to 3.8.0

### CI/CD

- Auto-merge dependabot github-actions minor/patch (#9)
- Pass release version input through env (#11)
- Sync dependabot-auto-merge with the approved template (#14)

## [1.2.0] - 2026-11-13

### Bug Fixes

- Wrap docker inspect timeout in SshTunnelException

### Features

- Support Redis inside Docker containers over SSH

## [1.1.1] - 2026-11-04

### Bug Fixes

- Make database index optional on connections:add

### Build

- **deps:** Bump shivammathur/setup-php from 2.37.2 to 2.40.0
- **deps:** Bump stefanzweifel/git-auto-commit-action
- **deps:** Bump orhun/git-cliff-action from 4.9.0 to 4.9.1

### CI/CD

- Run tests on PHP 8.4 only, same workflow as db-cli

### Other

- Merge remote-tracking branch 'origin/main' into fix/optional-db

# Conflicts:
#	.github/workflows/run-tests.yml

## [1.1.0] - 2026-11-04

### CI/CD

- Add auto-assign and dependabot auto-merge workflows

### Miscellaneous Tasks

- Upgrade to Laravel Zero 13

## [1.0.0] - 2026-11-04

### Documentation

- Add banner to README

### Features

- Initial kv-cli, read-only Redis inspection CLI


