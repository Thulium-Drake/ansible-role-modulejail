# modulejail

Installs and configures [ModuleJail](https://modulejail.com), a single POSIX
shell script that blacklists every kernel module the host is not using. It
snapshots `/proc/modules`, subtracts a built-in baseline profile and a
sysadmin whitelist, and writes `install` directives into
`/etc/modprobe.d/modulejail-blacklist.conf` for the rest. The blacklist is read
by `modprobe` at load time, so it takes effect immediately and needs no reboot.
Upstream: <https://github.com/jnuyens/modulejail>.

## What the role does

- Installs modulejail from the host's configured repositories, or from a git
  checkout of the release tag.
- Renders a module whitelist from a plain list
- Runs the generator with the defined whitelist
- Installs the initramfs strip hook so a kernel upgrade cannot leave a renamed
  storage driver blacklisted inside a freshly built initramfs.
- Installs `modulejail-blocked`, which answers "why did that module not load?".

## Repositories

The `package` method uses whatever repos the host already has, so whether modulejail
is available depends on the distribution's archive and on the mirrors configured
for that host.
When the package is not there, the task fails; use `modulejail_install_method:
'source'` for that host, or make the package available in a custom repo.

## Requirements

The role assumes it is the only thing driving modulejail on the host. It
renders the whitelist and regenerates the blacklist on every run, which needs a
host where modulejail itself can run: `/proc/modules` and
`/lib/modules/$(uname -r)` for the running kernel, and an initramfs builder for
the strip hook. Containers are not supported targets.

## Installation methods

| `modulejail_install_method` | Where it comes from |
| --- | --- |
| `package` (default) | `ansible.builtin.package` against the repositories already configured on the host. |
| `source` | `git clone` of the release tag; the script is installed to `/usr/local/bin/modulejail`. |

## Example

```yaml
- name: 'Harden the kernel module surface'
  hosts: 'all'
  become: true
  roles:
    - role: 'modulejail'
      vars:
        modulejail_profile: 'hypervisor'
        modulejail_whitelist:
          - 'xt_owner'
          - 'zfs'
          - 'nfs'
```

A trial run on an unfamiliar host uses the audit mode, which logs
`would-block: <module>` and still loads everything:

```yaml
        modulejail_warn_only: true
```

## Whitelist

The role renders `/etc/modulejail/whitelist.conf` from `modulejail_whitelist`,
one module per line. The entries are additive to the profile's baseline; a
module in neither is blacklisted unless it is loaded at generation time.

Keep the list to features the host may use but has not loaded right now, such as
an unmounted LUKS volume, a network filesystem, a VFIO guest or a firewall rule
set. Whitelisting does not pull in dependencies; check the full closure with
`modprobe --show-depends <module>`.

## Variables

| Variable | Default | Meaning |
| --- | --- | --- |
| `modulejail_install_method` | `package` | `package` or `source`. |
| `modulejail_version` | `1.6.4` | Release tag for `source`. |
| `modulejail_profile` | `conservative` | `minimal`, `conservative`, `desktop`, `firewall`, `hypervisor`, `none`. Not cumulative. |
| `modulejail_whitelist` | `[]` | Modules to keep on top of the baseline. |
| `modulejail_warn_only` | `false` | Audit mode: log `would-block:`, load anyway. |
| `modulejail_blocked_json_path` | `/var/lib/modulejail/blocked.json` | JSON snapshot written by `modulejail-blocked`. |

`modulejail_package_name`, `modulejail_package_state`,
`modulejail_install_report_helper`, `modulejail_output_format`,
`modulejail_quiet` and `modulejail_no_update_check` cover the remaining knobs;
see `defaults/main.yml`.

## Why a module did not load

Every blocked load is one journal event tagged `modulejail`, produced by the
install line the generator wrote:

```sh
journalctl -t modulejail --since '1 hour ago'
modulejail-blocked 2d
```

The role makes those events answer the question by itself:

- The install line logs the caller (`ppid`, `loginuid`, `pcomm`, `pexe`), so
  the event names the process that asked for the module.
- The role always passes `-f`, so a blocked load makes `modprobe` return
  non-zero and the caller reports a failure instead of continuing as if the
  load had worked. Upstream leaves this off by default because scripts that
  check `modprobe`'s exit code break; the role's alternative is the explicit
  audit mode, `modulejail_warn_only: true`, which logs `would-block:` and loads
  the module anyway.
- `modulejail-blocked` prints the recent events and, per module, the package
  that ships the `.ko`, which is usually the feature that pulled it in. It also
  writes a JSON snapshot, `modulejail_blocked_json_path` (default
  `/var/lib/modulejail/blocked.json`), on every run, so a monitoring agent can
  scrape it without parsing stdout:

  ```json
  {
    "timestamp": "2026-12-29T14:12:00Z",
    "mode": "enforcing",
    "blocked_modules": [
      "nfsv4",
      "vfio_pci"
    ]
  }
  ```

  `mode` mirrors `modulejail_warn_only`: `permissive` for the audit mode that
  logs `would-block:`, `enforcing` otherwise. A run with no events still writes
  the file, with an empty list.
- The generator refuses to run (exit 66) when `logger(1)` is missing, so the
  silent `/bin/true` form cannot be written.

The message text itself is written by modulejail and cannot be configured: the
body is either `logger -t modulejail "blocked: <module>"` or
`logger -t modulejail "would-block: <module>"` in audit mode. Enrichment, not
wording, is the adjustable part.

## Caveats

- The generated file is rewritten on every play; `changed_when` is therefore
  false. Two runs on an unchanged host produce byte-identical files, and the
  header fingerprint identifies the inputs (kernel, loaded set, baseline,
  whitelist, profile) that produced it.
- The initramfs hook removes `modulejail-blacklist.conf` by name, so the role
  writes the blacklist only to `/etc/modprobe.d/modulejail-blacklist.conf` and
  offers no override. The hook does not rebuild images; schedule that yourself.
- `.ansible-sign/sha256sum.txt` is stale after any change to the role; re-run
  the signing step.
