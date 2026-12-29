### Elias Bakhtani

Hardware and GPU infrastructure engineer in Fremont, CA. Mostly bringing up multi-GPU servers, chasing PCIe and 800G optical link flakes, and writing small Python/SQLite tools so the repeat failures don't eat whole shifts.

- [gpu-preflight-gate](https://github.com/eliasbakhtani/gpu-preflight-gate) — pre-burn-in check for 8-GPU nodes (`nvidia-smi`, Xid, `lspci -vv`, `ibstat`, `ipmitool`, `ethtool -m`) that fails closed on `rev ff`, missing enumeration, and cross-subsystem faults
- [optic-link-triage](https://github.com/eliasbakhtani/optic-link-triage) — offline 400G/800G DOM, switch PRBS31/BER, KP4 RS-FEC, and A/B swap-isolation triage for `ethtool -m`, EOS, `mlxlink`, and switch console logs
- [rack-cable-audit](https://github.com/eliasbakhtani/rack-cable-audit) — diffs live switch/host transceiver EEPROM and LLDP/IB neighbor dumps against rack cutsheets to catch swapped ports, wrong cable lengths, bogus serials, and switches stuck in ONIE

[LinkedIn](https://www.linkedin.com/in/eliasbakhtani)
