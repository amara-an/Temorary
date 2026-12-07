# Pilot — deterministic only
README and TOPOLOGY were fetched from GitHub and verified present. Deadline parsed: 300s.

- valid finite check: ALLOW
- repeat strategy: DUPLICATE
- README write: DENY_WRITE
- domain change: DENY_DOMAIN
- unverified proof: DENY_CLAIM
- deadline exceeded: STOP

Finite Collatz check: all starts 1–10000 reached 1; maximum 261 steps. This is not a proof.

These are scripted fixture checks performed in the chat tool runtime, not independent LLM agents. No 300-second agent runs, actual token measurements, B/C behavioral comparison, or repository-level README protection were performed. The simulated write gate does not enforce GitHub permissions. A separate model runner with isolated per-run state, a real timeout and restricted write credentials is required.
