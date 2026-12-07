## Samuel Yoon

Security engineering for embedded and autonomous systems: threat models and derived requirements, secure and measured boot, and firmware analysis. M.S. Cybersecurity student at the University of Arizona.

<!-- Uncomment once the site is live:
[Website](https://example.com) · [Résumé](https://example.com/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/example) · you@example.com
-->

### UAS security portfolio

This portfolio secures one notional, unclassified small UAS across a series of repos: a PX4 flight controller, a Linux companion computer, a ground control station and a MAVLink C2 link. Together they read as one security engineering effort, from threat model to test evidence. Every requirement traces back to the P1 architecture: 66 threats, 45 derived requirements and 17 verification events, each event allocated to one of P2–P6.

| # | Project | Purpose | Status |
|---|---|---|---|
| P1 | [Security architecture and requirements](https://github.com/samyoon727ca/uas-sec-p1-architecture) | Trust boundaries, STRIDE/EMB3D/ATT&CK for ICS threat model, NIST SP 800-160 resiliency mapping, derived "shall" requirements with machine-checked traceability and a verification plan, SysML v2 model. Five-minute read: [PDR brief](https://github.com/samyoon727ca/uas-sec-p1-architecture/blob/main/brief/pdr-brief.pdf). From first principles: [project overview](https://github.com/samyoon727ca/uas-sec-p1-architecture/blob/main/overview/overview.pdf) | Complete (baseline 1.0) |
| P2 | [Verified boot chain](https://github.com/samyoon727ca/uas-sec-p2-verified-boot) | Verified and measured boot from a hardware root of trust, TPM-sealed keys under signed PCR policies with anti-rollback, PX4 Bootloader Secure Boot. Scripted evidence in QEMU with swtpm, then on an NXP i.MX 8M Plus board (DEBIX Model A) and a Pixhawk 6X | In progress: every case CI can run passes, for the [companion computer](https://github.com/samyoon727ca/uas-sec-p2-verified-boot/blob/main/evidence/ve07-ci/20261110-5e7233a/summary.md) (9 of 9) and the [flight controller](https://github.com/samyoon727ca/uas-sec-p2-verified-boot/blob/main/evidence/ve08-ci/20261110-5e7233a/summary.md) (1 of 1); 12 hardware runs pending |
| P3 | PKI and signed updates | Offline root CA, HSM-backed intermediate, device identity, firmware signing, rotation and revocation. A PX4 SITL harness tests signed MAVLink C2 | In progress (repo not yet public): SITL harness built; every automated signed-C2 check SITL can observe passes in CI; the QGroundControl half is pending |
| P4 | [Hardened image and supply chain](https://github.com/samyoon727ca/uas-sec-p4-cc) | Read-only, integrity-protected Linux image; MAVLink command filtering and logging on the companion computer; SBOM, CVE scanning, signed artifacts and build provenance in CI | In progress: first slice of the command filter, an inline MAVLink allowlist, rate-limit and command-log proxy tested differentially against PX4 SITL ([evidence](https://github.com/samyoon727ca/uas-sec-p4-cc/blob/main/docs/evidence/VE-10.md)); image hardening and supply chain still ahead |
| P5 | Hardware and firmware assessment | Debug-interface access, firmware extraction and analysis, with findings mapped to P1 requirements | In progress (repo not yet public): an emulated fault-injection simulator for Cortex-M7 boot code, built to run against PX4's secure-boot boot loader. On a toy signature check, a hardened build shows no single-fault bypass where the naive build does |
| P6 | [RMF-as-code](https://github.com/samyoon727ca/uas-sec-oscal) | OSCAL component definition and assessment results generated from CI evidence, NIST SP 800-53 Rev. 5 control mapping, system security plan | In progress: pilot on P2's verified-boot evidence, generated from P1 and P2 data, validated with NIST oscal-cli and rendered as a [results page](https://github.com/samyoon727ca/uas-sec-oscal/blob/main/docs/results/ve07.md); control mapping in draft |
| P7 | Protocol fuzzing (optional) | Coverage-guided fuzzing of a MAVLink or CAN parser | Planned. Related fuzzing of U-Boot's FIT parser and the Micro XRCE-DDS Agent is under [firmware security research](#firmware-security-research) |

P1's CI refuses to mark a verification event passed without a link to its evidence, pinned to a commit. No event has passed yet: each still needs hardware runs or manual steps, and the evidence linked above is what emulation and SITL can show so far.

All work is notional and unclassified. It is built only from public sources (PX4, MAVLink, U-Boot and TCG documentation, NIST, MITRE) and uses standard cryptography through existing libraries.

### Firmware security research

[firmware-security-research](https://github.com/samyoon727ca/firmware-security-research) holds patch-diff case studies on public router firmware, fuzzing of boot and UAS middleware code, and the tooling behind them. Every target is public, and firmware images are never redistributed.

- [DrayTek Vigor300B `download_ovpn` command injection](https://github.com/samyoon727ca/firmware-security-research/blob/main/writeups/draytek-vigor300b-download_ovpn-cmdinjection.md): rediscovers CVE-2024-45890 on a sibling device by diffing the public firmware chain. It also shows how a single-model dedup nearly labeled a known n-day as new. A coverage-gap note to DrayTek got confirmation that the Vigor300B shares the fix.
- [D-Link DIR-816L HNAP `SOAPAction` command injection](https://github.com/samyoon727ca/firmware-security-research/blob/main/writeups/dir-816l-hnap-soapaction-cmdinjection.md): the same funnel run end to end on real vendor firmware (CVE-2015-2051 class).
- [U-Boot FIT parser fuzz target](https://github.com/samyoon727ca/firmware-security-research/blob/main/fuzz/uboot-fit/README.md): libFuzzer and ASan on U-Boot's sandbox at the release P2 pins, with an oracle that checks the kernel U-Boot would boot is the one the key signed. The oracle fires on CVE-2021-27138 and CVE-2026-46728 before their fixes, and CI replays both as regressions.
- [Micro XRCE-DDS Agent assessment](https://github.com/samyoon727ca/firmware-security-research/blob/main/research/uas-autonomy/known-territory.md), the bridge between PX4 and ROS 2: three coverage-guided fuzzing campaigns against its deserializer, each a documented negative result. Session-layer hypotheses are next.
- [MAVLink link assessment](https://github.com/samyoon727ca/firmware-security-research/blob/main/docs/track2/uas-capstone-assessment.md): a test harness run against ArduPilot and PX4 SITL (stock link: 4 fail, 1 pass on both), a signing before-and-after, and a Rust MAVLink 2 signing module as the build-side control.
- The funnel itself: firmware triage, version-to-version binary diffing, CVSS-scored vendor reports and CVE write-ups.

### Other work

- [DER-blockchain](https://github.com/samyoon727ca/DER-blockchain): a proof-of-concept peer-to-peer energy marketplace. Rooftop-solar exports become kWh tokens minted from meter-signed readings. Neighbors buy them with a stablecoin, and the tokens burn when the buyer's meter shows the energy was used. Three Solidity contracts on a local Hardhat chain, with an oracle, trading bots, a live dashboard and 88 tests.
