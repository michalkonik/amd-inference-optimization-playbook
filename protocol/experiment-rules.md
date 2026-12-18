# Experiment Rules

1. **One variable at a time.** Never change 5 flags in one test — if it regresses, you won't know which flag caused it.
2. **Always benchmark with vendor sampling (`temp > 0`).** Greedy (`temp=0`) inflates speculative decoding acceptance rates and overstates real chat/agent throughput.
3. **Measure both short chat and long-context code (`chat` + `code16k`).** Long context catches KV cache bottlenecks, silent GTT eviction, and prefill PSU spikes that short prompts hide.
4. **Always check `USED_GTT` after long-context tests** (`amd-smi metric -m`). Any discrete GPU with `USED_GTT > 200 MB` is spilling over PCIe.
5. **Log peak 4-GPU wattage** (`/sys/class/drm/card*/device/hwmon/hwmon*/power1_average`) during any new 4-GPU prefill configuration.
6. **Verify OverDrive MCLK with a bit-exact pattern copy across ALL cards.** Never rely on clock readouts alone — GDDR6 ECC retries silently lower effective bandwidth before crashing.
7. **Keep negative results.** Record rejected hypotheses in [`ledger/hypotheses.md`](../ledger/hypotheses.md) with exact numbers and "revisit when" conditions.
8. **Never silently enable lossy shortcuts.** Any change that alters the target output distribution (`WIRE=wht6`, `--experts N`, `DS4_ROUTE_PRIOR > 0`) must be explicitly labeled lossy.
