# Support

MuliOS is maintained by a small team. Support is best effort and has no guaranteed response time.

## Support channels

- GitHub issues on the affected repository under [MuliOS-dev](https://github.com/MuliOS-dev).
- Discord: https://discord.gg/3FzUdGbWMf
- Security reports: use the private reporting process in the [security policy](security.md).
- Documentation fixes: open an issue or pull request in the [docs repository](https://github.com/MuliOS-dev/docs).

## Supported versions

Check the [End of Support policy](eos.md) for the current unsupported version list. The list lives in `MuliOS-dev/update/EoS_Policy` and takes precedence over this page.

Unsupported versions may still boot, but current software and profile packages are not recommended for them. Major changes can require a clean install.

## Before you report a bug

Collect this information:

- MuliOS version from `cat /etc/os-release`.
- Kernel release from `uname -r`.
- Desktop and hardware details from `mulios-profile hardware`.
- Profile state from `mulios-profile status --json` and `mulios-profile doctor`.
- MShield status from `cat /sys/kernel/security/lsm` and `journalctl -k -b | grep -i MShield`.
- Logs from `/var/log/mulios/install.log`, `/var/log/mulios/setup.log`, or `/var/log/mupdate.log`.
- Exact steps that reproduce the problem.
- Whether the issue happens in a VM, on physical hardware, or both.

Remove passwords, tokens, personal data, and unrelated logs before posting.

## Known unverified areas

The release notes mark these areas `UNTESTED` on target hardware:

- MShield runtime policy and QEMU boot smoke tests.
- sched_ext scheduler switching and GameMode hooks.
- APU and handheld performance, power, suspend, and scheduler behavior.
- Settings C++/QML builds in some release phases.
- Profile performance claims. Schema outcomes remain `unverified` until measured.

## Hardware limits

- NVIDIA Pascal GPUs need a legacy proprietary driver branch. `nvidia-open` requires Turing or newer.
- Intel GPU live statistics are not available in Task Manager yet.
- AMD GPU live statistics in Task Manager need root or passwordless `sudo -n radeontop`.

## Related pages

- [Troubleshooting](../development/troubleshooting.md)
- [End of Support policy](eos.md)
- [Security policy](security.md)
- [FAQ](../reference/faq.md)
