# ci-lint Specification

## Purpose

How the playbook is linted in CI: ansible-lint at the production profile, with pinned tools, on the cluster's self-hosted runners, and without depending on Ansible Galaxy being up.

## Requirements

### Requirement: The playbook is linted in CI
The `build` job (check name `Ansible Lint`) SHALL run on every push and pull request, install the
`ansible-core` and `ansible-lint` versions pinned in `requirements.txt`, and run
`ansible-lint --offline` from `ansible/` at the profile set in `ansible/.ansible-lint`.

#### Scenario: Pull request is linted
- **WHEN** a pull request is opened or updated
- **THEN** the `Ansible Lint` check runs `ansible-lint --offline` with the pinned versions and its
  result decides the check

### Requirement: The lint does not depend on Ansible Galaxy
The `build` job SHALL install the collections pinned in `ansible/requirements.yml`; when Ansible
Galaxy fails, it SHALL install each one from its GitHub repository at a pinned commit, and it SHALL
fail when an installed version differs from the pinned one.

#### Scenario: Galaxy is unavailable
- **WHEN** Ansible Galaxy answers with an error while the job installs the collections
- **THEN** the job installs each collection from its GitHub repository at the pinned commit and
  ansible-lint runs and decides the result

#### Scenario: Fallback pin out of date
- **WHEN** `ansible/requirements.yml` pins a version the fallback table does not carry
- **THEN** the job fails and names the collection and both versions, whether Galaxy is up or not

### Requirement: CI jobs run on the cluster runners
Every job of the repository's workflows SHALL run on the cluster's self-hosted runners
(`runs-on: yakir`), and `.github/actionlint.yaml` SHALL declare the `yakir` label.

#### Scenario: A job starts
- **WHEN** any workflow job of the repository starts
- **THEN** it runs on a runner of the `yakir-mos` scale set, not on a GitHub-hosted runner
