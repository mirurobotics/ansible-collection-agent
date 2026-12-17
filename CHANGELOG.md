# Changelog

## Unreleased

- `provision` role: set the mode of `/etc/apt/sources.list.d/miru.sources`
  to `0644` explicitly, so non-root apt commands such as `apt list` can read
  it. ansible-core's `deb822_repository` already defaults to `0644`; the role
  now states it, and the molecule test checks it.
- `provision` role: skip the apt index refresh when `ca-certificates` and
  `python3-debian` are already installed. The `apt` module refreshes the
  index before it checks what is installed, so every run on a set-up device
  ran a full `apt-get update`. The role now checks with `dpkg-query` first
  and only runs apt when a prerequisite is missing. The `miru-agent` install
  step now refreshes the index itself when it needs to: when the Miru repo
  changed, when the pinned version isn't installed yet, or (at most hourly)
  when `miru_agent_version` is `latest`. A device that already has the pinned
  version runs no `apt-get update` at all.
- `provision` role: trust only the Miru apt signing key shipped in the
  collection (fingerprint `E22364434156326AF2A2E5E700F944031FFB3AA0`). The
  role used to download the key from the same bucket as the packages, so
  anyone who could write the bucket could replace the key and the index
  together and get root on every device the role provisions. The role now
  copies the pinned key to `/etc/apt/keyrings/miru.asc`, the path the
  downloaded key was written to, so existing devices keep the same apt
  source and the downloaded key is overwritten. Breaking: the
  `miru_apt_key_url` variable is removed. Passed as a role parameter, it now
  fails argument validation; set anywhere else (inventory, `vars`,
  `--extra-vars`), it is ignored. A mirror set in `miru_apt_url` must be
  signed by the Miru key, or `apt-get update` fails.

## 0.1.4 (2026-11-11)

- `provision` role: stop the "Unable to use '/home/miru/.ansible/tmp' as
  temporary directory" warning on the tasks that run as `miru`. The `miru`
  user is created without a home dir, so those tasks now use `/tmp` for
  Ansible's temp files.
- `provision` role: pass the provisioning token to `miru-agent provision` on
  stdin instead of through `environment:`. With `become`, Ansible put the
  token on the sudo command line, so other users on the device could read it
  with `ps`, and it showed up in sudo logs and `-vvv` output despite
  `no_log`.

## 0.1.3 (2026-11-07)

- No changes to the collection's roles. The release workflow now posts each
  release to the #deploys Slack channel.

## 0.1.2 (2026-09-08)

- Add `roles/provision/README.md` so Galaxy import succeeds. The 0.1.1
  tarball uploaded but import failed with "No role readme found."

## 0.1.1 (2026-09-08)

- First publish to Ansible Galaxy as `mirurobotics.agent`.
- Install with `ansible-galaxy collection install mirurobotics.agent`.
- Git and GitHub Release tarball installs remain available as fallbacks.
- Tag `v*` publishes the collection tarball to Galaxy and attaches it to a
  GitHub Release.

## 0.1.0 (2026-09-06)

- Initial scaffold of the `mirurobotics.agent` collection.
- `provision` role: apt repository setup, `miru-agent` install (version is
  required and must be `0.10.2` or later; `latest` is an explicit opt-in),
  `provision --check` guard, provisioning-token flow against the Platform API
  (`Miru-Version: 2026-08-17.everglades`).
- Install `python3-debian` (required by the `deb822_repository` module).
- Validate tests (required arguments and the 0.10.2 version floor) and a
  Molecule scenario on Ubuntu 20.04, 22.04, and 24.04 that installs a
  `--check`-capable agent and asserts a fresh host exits 3. Ubuntu 20.04
  runs under ansible-core 2.16 (2.17+ cannot manage Focal's Python 3.8).
- Molecule e2e scenario that mints a provisioning token and provisions a
  device against the production API (CI uses the `MIRU_API_KEY` secret).
- GitHub-only distribution via git or the Release tarball while the
  `mirurobotics` Galaxy namespace was pending.
- Removed `miru_agent_deb_url` now that apt `stable` publishes 0.10.2.
- Removed the shipped `provision` playbook. The role is the collection
  entry point; callers choose their own inventory group.
