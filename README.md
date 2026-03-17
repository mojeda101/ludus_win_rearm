# ludus_win_rearm

An Ansible role that rearms the Windows evaluation license on Ludus range VMs using `slmgr /rearm`.

## What it does

1. Queries the current license status with `slmgr /dlv` and shows remaining rearm count.
2. Skips (or fails, configurable) if the rearm count is already exhausted.
3. Runs `slmgr /rearm` to extend the evaluation period.
4. Reboots the target (required for the rearm to take effect).
5. Verifies the new expiry date with `slmgr /xpr`.

## Requirements

- Target must be a Windows VM reachable via WinRM (standard Ludus setup).
- The `ansible.windows` collection must be available (included with Ludus).

## Role Variables

| Variable                            | Default | Description |
|-------------------------------------|---------|-------------|
| `ludus_win_rearm_reboot`            | `true`  | Reboot after a successful rearm (required for effect). |
| `ludus_win_rearm_reboot_timeout`    | `600`   | Reboot timeout in seconds. |
| `ludus_win_rearm_show_license_info` | `true`  | Print full `slmgr /dlv` output before rearming. |
| `ludus_win_rearm_fail_if_exhausted` | `false` | Fail the play if no rearms remain. If `false`, silently skips. |
|`ludus_win_rearm_threshold_days`|`10`|Only rearm if fewer than this many days remain on the evaluation.  |

## Usage

### Add the role to Ludus

```bash
# From a local directory
ludus ansible role add -d ./ludus_win_rearm

# Or from Ansible Galaxy (once published)
ludus ansible role add mojeda101.ludus_win_rearm
```

### Range config example

```yaml
ludus:
  - vm_name: "{{ range_id }}-win2022-target"
    hostname: "{{ range_id }}-SRV01"
    template: win2022-server-x64-template
    vlan: 10
    ip_last_octet: 21
    ram_gb: 4
    cpus: 2
    roles:
      - mojeda101.ludus_win_rearm
    role_vars:
      ludus_win_rearm_reboot: true
      ludus_win_rearm_show_license_info: true
      ludus_win_rearm_fail_if_exhausted: false
```

### Deploy only this role (fast iteration)

```bash
ludus range deploy -t user-defined-roles --limit <range_id>-SRV01 --only-roles
```

## Notes

- `slmgr /rearm` must be run with administrator privileges — Ludus satisfies this via WinRM.
- A reboot is mandatory; without it the timer is not actually reset.
- The role is idempotent in the sense that it checks the rearm count first and skips if exhausted.
- German-language Windows versions are handled: the `changed_when` condition matches both
  `successfully` and `erfolgreich` in the slmgr output.

## License

MIT

## Author

This role was created by [mojeda101](https://github.com/mojeda101), for [Ludus](https://ludus.cloud/).

