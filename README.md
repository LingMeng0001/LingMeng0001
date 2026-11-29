# Hi, I'm LM

I build tools for Android at the system level — root modules, system property manipulation, and static analysis utilities.

Most of my work targets the layer between the Android framework and the Linux kernel: how the system stores device state, how it decides what runs in the background, and how applications package and load their code.

---

## Projects

### Root Modules

<table>
<tr>
<td width="50%">

**[android-memory-recycle](https://github.com/LingMeng0001/android-memory-recycle)**

Memory management module. Takes over the system's app lifecycle events and reclaims background processes according to configurable rules, reducing idle memory pressure.

`Android` `Shell` `v6.2`

</td>
<td width="50%">

**[android-device-spoof](https://github.com/LingMeng0001/android-device-spoof)**

Device identity module. Rewrites `ro.product.*` properties in memory via `resetprop` — nothing is written to partitions, everything reverts on reboot.

`Android` `resetprop` `v6.2`

</td>
</tr>
<tr>
<td width="50%">

**[android-ota-block](https://github.com/LingMeng0001/android-ota-block)**

System OTA update blocker for vivo and iQOO devices. Applies three layers of protection: disabling updater components, blocking outbound traffic by UID through `iptables`, and a watchdog that re-disables restored components within 60 seconds.

`Android` `iptables` `v1.0`

</td>
<td width="50%">

</td>
</tr>
</table>

### System Utilities

| Project | Description | Version |
|---|---|---|
| **[android-spoof-restore](https://github.com/LingMeng0001/android-spoof-restore)** | Backup and restore toolkit for property changes. Handles `display.id` residue and AppOps trace cleanup | v3.0 |
| **[android-login-snapshot](https://github.com/LingMeng0001/android-login-snapshot)** | App login state snapshots. Backs up `shared_prefs` and `databases`, ships with 6 layered tests | v1.0 |

### Tooling & Frameworks

| Project | Description | Highlights |
|---|---|---|
| **[dex-toolkit](https://github.com/LingMeng0001/dex-toolkit)** | Pure-Python DEX parser and analyzer | Zero dependencies · ULEB128 · Dalvik decoding |
| **[android-remote-actions](https://github.com/LingMeng0001/android-remote-actions)** | Server-driven action framework (skeleton) | HTTP over raw `nc` · SHA-256 self-verification |

---

## What I Work On

<table>
<tr><td width="140"><b>System properties</b></td><td>Reading, rewriting and safely reverting <code>ro.*</code> properties, including partition copies, fingerprints and persistence behaviour</td></tr>
<tr><td><b>Process &amp; memory</b></td><td>App lifecycle tracking, cgroup-based reclamation, background policy</td></tr>
<tr><td><b>Shell engineering</b></td><td>HTTP clients without <code>curl</code>, JSON parsing without <code>jq</code>, atomic self-updates, retry and integrity checking</td></tr>
<tr><td><b>Static analysis</b></td><td>DEX format parsing, Dalvik bytecode, APK structure</td></tr>
<tr><td><b>Data &amp; state</b></td><td>App-private storage layout, SQLite consistency, SELinux contexts, ownership on restore</td></tr>
</table>

---

## Notes

- Every project here is an original implementation and is released under the MIT license.
- System-level projects are documented with their tested environment and known limits. Where something has not been verified on a given setup, the README says so explicitly.
- Projects that touch device state ship with a restore path. Back up before you change anything.

---

## Contact

- **Issues**: please open an issue in the relevant repository and include device model, Android version, root environment, and logs.
- **Email**: xilet-cn@foxmail.com

---

<sub>All projects are provided for technical research and learning. Anything that modifies system state should be backed up first — use at your own risk.</sub>
