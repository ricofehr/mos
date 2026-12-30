## Why

The `Ansible Lint` check cannot run any more: it uses `ansible/ansible-lint-action@v6`, a repository
that no longer exists, on GitHub-hosted runners, and lets ansible-lint install the collections from
Ansible Galaxy, whose outages turn the check red without linting anything. Every pipeline is meant to
run on the cluster's own runners.

## What Changes

- The `build` job (check name `Ansible Lint`) drops the action. It installs the `ansible-core` and
  `ansible-lint` versions pinned in a new `requirements.txt`, installs the collections of
  `ansible/requirements.yml` into `ansible/collections`, and runs `ansible-lint --offline` from
  `ansible/`, the same command as a local run. The copy of `.ansible-lint` and `requirements.yml` to
  the root goes away.
- Collections come from Galaxy first. When Galaxy fails, each one is installed from its GitHub
  repository at the commit of its release tag, pinned in a new `.github/scripts/install-collections.sh`;
  the script checks that table against `requirements.yml` on every run and fails when an installed
  version differs from the pinned one.
- The job runs on `runs-on: yakir` with pinned actions, a read-only token and a timeout;
  `.github/actionlint.yaml` declares the `yakir` label.
- Lint fixes so profile `production` passes on ansible-core 2.22:
  - `ansible.cfg`: `collections_paths` becomes `collections_path` (the plural key is no longer read,
    so the installed collections were not found);
  - `ansible.posix` pin 1.5.1 becomes 1.5.4 (patch releases only): the 1.5.1 release tag's
    `galaxy.yml` still says 1.5.0, so the GitHub fallback could not match the pin;
  - two role variables get their role prefix (`var-naming[no-role-prefix]`): `k8s_deploy` becomes
    `k8s_deploy_enabled`, `network_is_openstack_route_needed` becomes
    `network_config_is_openstack_route_needed`, with their group_vars.
- OpenSpec is initialised and the shared `openspec-archive` workflow added.

## Capabilities

### New Capabilities
- `ci-lint`: how the repository is linted in CI and where its jobs run.

### Modified Capabilities

## Impact

- Branch: `ci/lint-without-galaxy`
- Files: `.github/workflows/ansible-lint.yml`, `.github/scripts/install-collections.sh` (new),
  `.github/actionlint.yaml` (new), `.github/workflows/openspec-archive.yml` (new, verbatim copy),
  `requirements.txt` (new), `ansible/ansible.cfg`, `ansible/requirements.yml`, the `k8s_deploy` and
  `network_config` roles and their `group_vars`, `openspec/`.
- Deployments (`up`) are affected in three ways: they install `ansible.posix` 1.5.4 instead of
  1.5.1; on ansible-core 2.19 and later `ansible-playbook` now finds the collections `up` installs
  under `ansible/collections` (the plural key was ignored there); and an override of one of the two
  renamed variables (inventory or `--extra-vars`) must use the new name. The `up` script passes neither.
- Needs the `yakir-mos` scale set (added by a separate cluster change); until it exists the check stays queued.
