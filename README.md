### Elias Bakhtani

Hardware and GPU infrastructure engineer in Fremont, CA. Mostly bringing up multi-GPU servers, chasing PCIe and 800G optical link flakes, and writing offline Python/SQLite diagnostic tools so repeat failures don't eat whole shifts.

- [gpu-preflight-gate](https://github.com/eliasbakhtani/gpu-preflight-gate): pre-burn-in check for 8-GPU nodes (`nvidia-smi`, Xid, full-host `lspci -vv`, `ibstat`, `ipmitool`, `ethtool -m`) with `rev ff` gating, structural fault-identity repeat tracking, and corpus rulebook replay
- [optic-link-triage](https://github.com/eliasbakhtani/optic-link-triage): offline 400G/800G DOM, multi-sample switch PRBS31/BER, KP4 RS-FEC, A/B swap isolation, and multi-port switch transcript extraction (including `ret=7` unreadable-EEPROM fallback)
- [rack-cable-audit](https://github.com/eliasbakhtani/rack-cable-audit): rack cabling and BOM verification engine with minimal physical swap solving, verdict precedence (storm vs incomplete reads), +/-1U label-offset scoring, and ONIE, busy-console, and baud-mismatch guards

[LinkedIn](https://www.linkedin.com/in/eliasbakhtani)
