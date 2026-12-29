# mulios-benchmark

`mulios-benchmark` is a repeated-run comparison tool that ships in `linux-mulios-profiles` at `/usr/bin/mulios-benchmark`. It measures profile runtime settings with controlled repetitions and reports uncertainty.

## Commands

```bash
mulios-benchmark detect
mulios-benchmark detect --json
sudo mulios-benchmark compare <profile> --runs 5 --metrics cpu,memory,wakeup,idle,io,psi --min-effect-percent 1 --output report.json --json
```

`detect` lists optional tools and available probes. Optional tools include `sysbench`, `stress-ng`, `fio`, `cyclictest`, `perf`, `turbostat`, `powertop`, `sensors`, `cpupower`, `nvidia-smi`, and `rocm-smi`.

`compare` takes a profile name: `gaming`, `code`, `ai`, `study`, `privacy`, `casual`, or `custom`.

Options:

| Option | Default | Effect |
| --- | --- | --- |
| `--runs RUNS` | 5 when shown in examples | Number of repeated runs |
| `--metrics METRICS` | `all` | Comma list of `cpu`, `memory`, `wakeup`, `io`, `idle`, `psi`, or `all` |
| `--min-effect-percent PERCENT` | 1 in the example | Minimum effect size for a meaningful result |
| `--output PATH` | none | Write the report to a file |
| `--json` | off | Print JSON output |

## Measurement design

Each run repeats three conditions:

1. Default baseline.
2. Profile applied with runtime settings only. Packages, services, and scheduler are not changed.
3. Profile disabled again.

The tool restores the previous active profile in a `finally` block.

The framework uses installed tools where available and built-in standard-library probes otherwise. Built-in probes cover CPU throughput, memory copy throughput, pipe wake-up latency, temporary-file I/O throughput, system CPU busy percentage, used RAM, and PSI.

## Report fields

Reports keep raw observations and include:

- Mean, median, standard deviation, and 95% t confidence intervals.
- Welch difference intervals.
- Stale-baseline drift checks.
- Classification: `improvement`, `regression`, `no_meaningful_change`, or `unverified`.

A meaningful drift between the two baseline phases marks a result `unverified`.

## Limits

One run does not prove a performance claim. FPS, 1% lows, frame-time variance, GPU throughput, power, and thermal metrics need appropriate external tools and target hardware. They stay unverified when those tools are absent.

Benchmark reports do not replace target hardware testing. Profile schema outcomes remain `unverified` until measured.

## Related pages

- [Profiles](../system/profiles.md)
- [Profile keys](../reference/profile-keys.md)
- [CLI reference](../reference/cli.md)
