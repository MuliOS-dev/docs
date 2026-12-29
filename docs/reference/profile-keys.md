# Profile keys

`profile-schema.json` defines 15 runtime keys: 12 sysctl keys and 3 sysfs keys. The engine validates values against these ranges before writing. It applies sysctl keys through runtime settings and writes current keys to `/etc/sysctl.d/90-mulios-profile.conf`. It applies sysfs keys through sysfs and does not write them to the sysctl file.

A key whose required kernel symbol is disabled or whose hardware interface is unavailable is marked unavailable and skipped. The engine does not change kernel configuration at runtime.

## Sysctl keys

| Key | Range | Default | Unit | Required symbol | Preset values |
| --- | --- | --- | --- | --- | --- |
| `vm.swappiness` | 0 to 200 | 60 | percent | `CONFIG_MMU` | Gaming 10, Code 30, AI 10, Study 60, Privacy 60, Casual 60 |
| `vm.dirty_background_ratio` | 0 to 100 | 10 | percent | `CONFIG_BLOCK` | Gaming 5, Code 10, AI 5, Study 10, Casual 10 |
| `vm.dirty_ratio` | 0 to 100 | 20 | percent | `CONFIG_BLOCK` | Gaming 15, Code 20, AI 15, Study 20, Casual 20 |
| `vm.vfs_cache_pressure` | 0 to 1000 | 100 | percent | `CONFIG_MMU` | Gaming 50, Code 100, AI 100, Study 100, Casual 100 |
| `vm.max_map_count` | 65530 to 2147483647 | 65530 | maps | `CONFIG_MMU` | Gaming, Code, AI 1048576 |
| `vm.compaction_proactiveness` | 0 to 100 | 20 | percent | `CONFIG_COMPACTION` | Gaming 0 |
| `net.core.busy_poll` | 0 to 1000000 | 0 | microseconds | `CONFIG_NET_RX_BUSY_POLL` | Gaming 50 |
| `kernel.dmesg_restrict` | 0 to 1 | 0 | boolean | `CONFIG_PRINTK` | Privacy 1 |
| `kernel.kptr_restrict` | 0 to 2 | 0 | level | `CONFIG_KALLSYMS` | Privacy 2 |
| `kernel.perf_event_paranoid` | -1 to 4 | 2 | level | `CONFIG_PERF_EVENTS` | Privacy 3 |
| `kernel.yama.ptrace_scope` | 0 to 3 | 0 | level | `CONFIG_SECURITY_YAMA` | Privacy 1 |
| `kernel.split_lock_mitigate` | 0 to 1 | 1 | boolean | `CONFIG_X86_BUS_LOCK_DETECT` | Presets leave at 1; Custom only |

An empty preset cell means the preset does not set that key. A profile switch restores keys that the previous profile changed. The baseline never captures values written by MuliOS.

`kernel.split_lock_mitigate` stays at the safe default `1` in all presets and is available only to Custom profiles because `0` can hide unstable or slow legacy code.

## Sysfs keys

| Key | Values | Default | Path | Required symbols | Preset values |
| --- | --- | --- | --- | --- | --- |
| `cpu.epp` | `default`, `performance`, `balance_performance`, `balance_power`, `power` | `default` | `/sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference` | `CONFIG_CPU_FREQ` and either `CONFIG_X86_AMD_PSTATE` or `CONFIG_X86_INTEL_PSTATE` | Gaming performance, Code balance_performance, AI performance, Study balance_power, Privacy balance_power, Casual balance_performance |
| `pcie.aspm` | `default`, `performance`, `powersave` | `default` | `/sys/module/pcie_aspm/parameters/policy` | `CONFIG_PCIEASPM` | Gaming performance, AI performance, Study powersave |
| `zswap.enabled` | `Y`, `N` | `Y` | `/sys/module/zswap/parameters/enabled` | `CONFIG_ZSWAP` | Presets leave at default; Custom can change |

`cpu.epp` also checks the available preferences file for each CPU. If the CPU does not advertise the requested value, the key is reported as unavailable and skipped. Sysfs baseline paths are validated against the schema and must stay under `/sys`.

## Schema metadata

Each key entry includes description, rationale, `safe_runtime`, and kernel requirements. The `[Profile schema](profile-schema.md)` page describes these fields.

## Related pages

- [Profiles](../system/profiles.md)
- [mulios-profile](../tools/mulios-profile.md)
- [Profile schema](profile-schema.md)
