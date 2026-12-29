# Delta Lake Maintenance

- `VACUUM` removes old unreferenced files after a retention threshold. A retention override below the safe operational window can break time travel or concurrent readers/writers.
- Never recommend disabling retention safety checks without evidence of a controlled maintenance window and verified reader/writer bounds.
- Retention requirements include recovery, audit, streaming lag, and long-running transactions; inspect configured values and workload guarantees.
- `OPTIMIZE` compacts files but costs compute and may affect concurrent workloads; schedule and scope based on measured layout and query needs.
- File cleanup and compaction are different operations; compaction does not itself justify deleting historical files.
- Report destructive maintenance risks only when code/config shows the effective operation and unsafe conditions.
