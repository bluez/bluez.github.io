---
title: "linux-bluetooth Weekly Report - Week 48"
date: 2026-11-29
summary: "Total messages: 724 (557 human, 167 CI/bot)"
draft: false
---

**Total messages: 724 (557 human, 167 CI/bot)**

Note: Of the 724 messages, 557 are human-generated, 167 are CI/bot (bluez.test.bot: 124, patchwork-bot+bluetooth: 32, Sasha Levin: 6, kernel test robot: 2, bugzilla-daemon: 2, patchwork-bot+netdevbpf: 1).

---

## Summary
During week 48 (23 - 29 November 2026) the linux-bluetooth mailing list carried 724 messages, 557 from contributors and 167 from CI and bots. There were 210 human-initiated threads: 116 kernel patch series, 83 BlueZ userspace series and 11 discussions or reports. 32 patches were applied via patchwork and 0 commits were pushed to bluez repositories. The most active contributor was Simon Mikuda (Independent) with 105 messages. 34 series went through more than one revision during the week.

---

## Key Patch Series & Discussions

### Kernel Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261127085401.263615-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 5 | Initial version |
| [Bluetooth: hci_conn: Fix BIG cleanup while BISes are still bound](https://lore.kernel.org/linux-bluetooth/20261124114010.1696510-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 3 | Version 2 |
| [Bluetooth: hci_core: lookup hci_conn on the RX path](https://lore.kernel.org/linux-bluetooth/20261126075554.106-1-junzheyu1@gmail.com/) | Yu Junzhe | Independent | 3 | Initial version |
| [Bluetooth: hci_bcm4377: resume after ACPI S3 and ASPM](https://lore.kernel.org/linux-bluetooth/20261127132501.262651-1-dev@deq.rocks/) | Andre Eikmeyer | Independent | 3 | Version 3 |
| [Bluetooth: hci_sync: Unfiltered scan for peers outside resolving list](https://lore.kernel.org/linux-bluetooth/20261127054519.3146135-1-weihong.guan@gmail.com/) | Weihong Guan | Independent | 1 | Initial version |
| [Bluetooth: Broadcom controllers of the Apple T2 Macs](https://lore.kernel.org/linux-bluetooth/20261127132513.262754-1-dev@deq.rocks/) | Andre Eikmeyer | Independent | 2 | Version 3 |
| [Bluetooth: L2CAP: Fix corrupted list in hci_chan_del](https://lore.kernel.org/linux-bluetooth/20261127080307.3214776-1-dominique.martinet@atmark-techno.com/) | Dominique Martinet | Independent | 1 | Initial version |
| [Bluetooth: btrtl: Add firmware format v3 support and RTL8922D](https://lore.kernel.org/linux-bluetooth/20261125084703.1578601-1-hildawu@realtek.com/) | Hilda Wu | Independent | 2 | Version 11 |
| [Bluetooth: btusb: Fix MediaTek ISO claim locking](https://lore.kernel.org/linux-bluetooth/20261124-device-trust-core-v4-2-037eb0d17b1f@nvidia.com/) | Leon Romanovsky | Independent | 33 | Version 4 |
| [Bluetooth: connect to an RPA as to the identity behind it](https://lore.kernel.org/linux-bluetooth/20261124-for-upstream-le-conn-params-rpa-v4-2-f2dd5eb41f45@podgorny.cz/) | Radek Podgorny | Independent | 4 | Version 4 |
| [Bluetooth: fix bonded LE peripheral reconnect completion and holds](https://lore.kernel.org/linux-bluetooth/20261124140956.15296-1-andreiab9019@gmail.com/) | Andrei A. Bykov | Independent | 2 | Version 2 |
| [Bluetooth: fix bonded LE peripheral reconnect completion and holds](https://lore.kernel.org/linux-bluetooth/20261124211127.41609-1-andreiab9019@gmail.com/) | Andrei A. Bykov | Independent | 2 | Version 3 |

### BlueZ Userspace Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [Channel Sounding and RAP fixes](https://lore.kernel.org/linux-bluetooth/20261123175125.3642617-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 18 | Version 5 |
| [Channel Sounding and RAP fixes](https://lore.kernel.org/linux-bluetooth/20261124153856.216054-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 18 | Version 6 |
| [Add meson build system, tool unit tests, and HTML docs](https://lore.kernel.org/linux-bluetooth/20261124155319.1752879-1-hadess@hadess.net/) | Bastien Nocera | Red Hat | 14 | Version 11 |
| [docs: ioctl-number: update entries](https://lore.kernel.org/linux-bluetooth/20261125061340.3402300-1-rdunlap@infradead.org/) | Randy Dunlap | Independent | 12 | Version 3 |
| [AVRCP browsing fixes](https://lore.kernel.org/linux-bluetooth/20261124121904.3267700-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 10 | Version 4 |
| [AVRCP browsing fixes, and browsing and cover art in the target role](https://lore.kernel.org/linux-bluetooth/20261123165932.470612-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 8 | Version 2 |
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261127085525.264299-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 9 | Initial version |
| [avrcp: Fix not checking browsing PDU parameter length](https://lore.kernel.org/linux-bluetooth/20261124092833.1191053-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 10 | Version 3 |
| [tools/test-runner: Add arm64 host support](https://lore.kernel.org/linux-bluetooth/20261125-tr_arm64-v2-0-4f02989f17ba@oss.qualcomm.com/) | Zijun Hu | Qualcomm | 7 | Version 2 |
| [Fix GATT over BR/EDR](https://lore.kernel.org/linux-bluetooth/20261124144642.298366-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 8 | Initial version |
| [Fix GATT over BR/EDR](https://lore.kernel.org/linux-bluetooth/20261125165906.1645581-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 8 | Version 2 |
| [Add tests for security of deferred setup](https://lore.kernel.org/linux-bluetooth/20261125211200.1955466-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 6 | Version 4 |

### Discussions & Bug Reports

| Topic | From | Notes |
|-------|------|-------|
| [[GIT PULL] bluetooth 2026-11-23](https://lore.kernel.org/linux-bluetooth/20261123173408.3632176-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | 3 messages |
| [[regression 6.1.y] 967473b1e8bb ("Bluetooth: L2CAP: Fix slab-use-after-free Read...](https://lore.kernel.org/linux-bluetooth/179567271700.947722.15185762256491350563@eldamar.lan/) | Salvatore Bonaccorso | 3 messages |
| [[REGRESSION] 6.1.191+: list_del corruption in hci_chan_del from l2cap_chan_destr...](https://lore.kernel.org/linux-bluetooth/505718284.984961.1795905405648@mail.yahoo.com/) | metatron320 | 2 messages |
| [Bonded LE device reconnecting by directed advertising cannot connect while disco...](https://lore.kernel.org/linux-bluetooth/7f613ea3-8402-496a-91d2-c405f995372b@renegat.net/) | Claude Brisson | 1 message |
| [Incoming BR/EDR ACL links never get EDR packet types; A2DP stutters (MediaTek MT...](https://lore.kernel.org/linux-bluetooth/CABMMkDOX1Q92yq98+Jhr9D+VgrC128bcY13cvA-KhC5r6x5ZNA@mail.gmail.com/) | Sandeep Datta | 1 message |
| [MT7925: LE Enhanced Connection Complete reports resolved public identity as Rand...](https://lore.kernel.org/linux-bluetooth/CALSm0xTGVTRd+YuFArsoxmhscS-fg_GP9k98ZkYyQPQEGiuugQ@mail.gmail.com/) | Martin Stark | 1 message |
| [RTL8761BU / TP-Link UB500 (2357:0604): persistent USB reset loop after warm rebo...](https://lore.kernel.org/linux-bluetooth/CABo4nEvLVN2W2hDaQJ20QjzpJf3AwsTVvra7=9wiZhG0fnbi3Q@mail.gmail.com/) | dkl rozyccy | 1 message |
| [[BUG] Bluetooth: MT7921 (0e8d:0608): no LE advertising reports during active dis...](https://lore.kernel.org/linux-bluetooth/20261123041631.15263-1-warrennicolet@gmail.com/) | Warren Nicolet | 1 message |

---

## Series Revised This Week

| Topic | Revisions |
|-------|-----------|
| [Add tests for security of deferred setup](https://lore.kernel.org/linux-bluetooth/20261125162825.1409753-1-luiz.dentz@gmail.com/) | v3->v4 |
| [Bluetooth: L2CAP: Fix accepting channels with insufficient security](https://lore.kernel.org/linux-bluetooth/20261125185857.1666852-2-luiz.dentz@gmail.com/) | v4->v5->v6 |
| [Bluetooth: L2CAP: Restrict LE credits to connected CoCs](https://lore.kernel.org/linux-bluetooth/6aff9cb5ebb1f1512734d5ecdac876a2cc0c86bc.1795650070.git.github.filter194@slmail.me/) | v13->v14 |
| [Bluetooth: RFCOMM: serialize RFCOMM_CONNINFO dlc->session dereference](https://lore.kernel.org/linux-bluetooth/179550683515.38654.13328780695859519079@gmail.com/) | v1->v2 |
| [Bluetooth: btintel: Add UEFI BPMO support for PeP](https://lore.kernel.org/linux-bluetooth/20261124055627.250718-1-catherine.l@intel.com/) | v2->v3->v4 |
| [Bluetooth: btintel_pcie: Add support for paging over DRAM](https://lore.kernel.org/linux-bluetooth/20261127132114.3481678-1-chandrashekar.devegowda@intel.com/) | v2->v3 |
| [Bluetooth: copy the peer's RPA out of its IRK under RCU](https://lore.kernel.org/linux-bluetooth/20261126-for-upstream-le-conn-params-rpa-v5-1-b7f015a35023@podgorny.cz/) | v4->v5 |
| [Bluetooth: find an RPA peer's connection parameters by its identity](https://lore.kernel.org/linux-bluetooth/20261126-for-upstream-le-conn-params-rpa-v5-0-b7f015a35023@podgorny.cz/) | v4->v5 |
| [Bluetooth: fix bonded LE peripheral reconnect completion and holds](https://lore.kernel.org/linux-bluetooth/20261125130828.18441-1-andreiab9019@gmail.com/) | v2->v3->v4 |
| [Bluetooth: hci_qca: Add M.2 Bluetooth device support using pwrseq](https://lore.kernel.org/linux-bluetooth/20261123-monza-wireless-v9-1-450d7d764aea@oss.qualcomm.com/) | v8->v9 |
| [Bluetooth: hci_sync: keep unrelated replies away from event waiters](https://lore.kernel.org/linux-bluetooth/20261125130828.18441-2-andreiab9019@gmail.com/) | v2->v3->v4 |
| [Bluetooth: l2cap: prefer compatible local LE intervals](https://lore.kernel.org/linux-bluetooth/20261124140405.3096828-1-cochcoder@proton.me/) | v4->v5 |

---

## Top Contributors (by message count)

| Contributor | Affiliation | Messages |
|-------------|-------------|----------|
| Simon Mikuda | Independent | 105 |
| Luiz Augusto von Dentz | Intel | 96 |
| Frédéric Danis | Collabora | 59 |
| Leon Romanovsky | Independent | 36 |
| Kyle Pepper | Independent | 27 |
| Roland Schober | Independent | 25 |
| Loic Poulain | Qualcomm | 21 |
| Bastien Nocera | Red Hat | 20 |
| Zijun Hu | Qualcomm | 15 |
| Randy Dunlap | Independent | 14 |

---

## Merged to master (BlueZ & bluetooth-next)

### Applied to bluetooth-next (kernel, via patchwork notifications)

- [Bluetooth: RFCOMM: Fix slab-use-after-free in rfcomm_dev_add()](https://lore.kernel.org/linux-bluetooth/179546102276.3063022.6621548034236747071.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_sync: Don't make a periodic advertising set connectable](https://lore.kernel.org/linux-bluetooth/179546102127.3063022.3369263066403108201.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_conn: Terminate a PA sync while other PA syncs are open](https://lore.kernel.org/linux-bluetooth/179546101977.3063022.11381743809812262957.git-patchwork-notify@kernel.org/)
- [Bluetooth: SMP: Check the key size against le_min_key_size](https://lore.kernel.org/linux-bluetooth/179546101826.3063022.15655460068815072023.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: Terminate PA sync transferred while not pending](https://lore.kernel.org/linux-bluetooth/179546101676.3063022.14593586282489977003.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: Don't report a cancelled PA sync as failed](https://lore.kernel.org/linux-bluetooth/179546101526.3063022.16275260322304330469.git-patchwork-notify@kernel.org/)
- [Bluetooth: RFCOMM: Protect sockets during teardown and TTY handoff](https://lore.kernel.org/linux-bluetooth/179546101376.3063022.11282483479057094356.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_sync: Sync to an RPA broadcaster without its IRK](https://lore.kernel.org/linux-bluetooth/179546101227.3063022.4751899348080563501.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_sync: Write the default page timeout to the controller](https://lore.kernel.org/linux-bluetooth/179546101076.3063022.1483348650610357584.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_h4: Ignore the RFU bits of the ISO data load length](https://lore.kernel.org/linux-bluetooth/179546100927.3063022.13155835076768217377.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_sync: invoke destroy callbacks outside lock](https://lore.kernel.org/linux-bluetooth/179546100789.3063022.8839982539012275088.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_serdev: stop write_work before closing the port](https://lore.kernel.org/linux-bluetooth/179546100678.3063022.795592949676110880.git-patchwork-notify@kernel.org/)
- [Bluetooth: btbcm: Add entries for BCM4364B3 UART Bluetooth](https://lore.kernel.org/linux-bluetooth/179546281026.3078240.5509562284219485596.git-patchwork-notify@kernel.org/)
- [Bluetooth: btbcm: Add default address for BCM4345C0](https://lore.kernel.org/linux-bluetooth/179546280877.3078240.14570837249148130076.git-patchwork-notify@kernel.org/)
- [arm64: dts: monaco-arduino-monza: Add support for LGA WiFi/BT module](https://lore.kernel.org/linux-bluetooth/179546280752.3078240.14805483957076909592.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_bcm4377: Use named initializers for pci_device_id array](https://lore.kernel.org/linux-bluetooth/179546400452.3090992.2341650194008923425.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_conn: Fix BIG cleanup while BISes are still bound](https://lore.kernel.org/linux-bluetooth/179554081201.3669449.1345811024201004625.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: Terminate a PA sync nobody accepts](https://lore.kernel.org/linux-bluetooth/179554081051.3669449.8260616423896629775.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: Don't keep the handle of a failed PA sync](https://lore.kernel.org/linux-bluetooth/179554080901.3669449.3906824046778217245.git-patchwork-notify@kernel.org/)
- [Bluetooth: RFCOMM: serialize RFCOMM_CONNINFO dlc->session dereference](https://lore.kernel.org/linux-bluetooth/179554080777.3669449.2938682800558673060.git-patchwork-notify@kernel.org/)
- [Bluetooth: request LE data length for MT7922](https://lore.kernel.org/linux-bluetooth/179555281351.41195.13261911767623406964.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel: Add UEFI BPMO support for PeP](https://lore.kernel.org/linux-bluetooth/179555281202.41195.14026446846487771844.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_conn: Fix BIG cleanup while BISes are still bound](https://lore.kernel.org/linux-bluetooth/179555281051.41195.6219902611296992385.git-patchwork-notify@kernel.org/)

### Applied to BlueZ (via patchwork notifications)

- [avdtp: Fix error parsing from failed delay report request](https://lore.kernel.org/linux-bluetooth/179545680977.3023180.10492649728549711152.git-patchwork-notify@kernel.org/)
- [bap: Sync to the BISes of a broadcast in ascending order](https://lore.kernel.org/linux-bluetooth/179545680827.3023180.2228334174771061663.git-patchwork-notify@kernel.org/)
- [advertising: Refresh only advertisements that depend on discoverable](https://lore.kernel.org/linux-bluetooth/179545680677.3023180.5669263420904450604.git-patchwork-notify@kernel.org/)
- [adapter: Notify adapter drivers of settings changes](https://lore.kernel.org/linux-bluetooth/179545680552.3023180.15660573361491200011.git-patchwork-notify@kernel.org/)
- [Revert "Bluetooth: btintel_pcie: sync mbox tlv parsing with GP0 alive](https://lore.kernel.org/linux-bluetooth/179546281177.3078240.11094667377301570869.git-patchwork-notify@kernel.org/)
- [shared/bap: Remove broadcast sink PACs in bt_bap_remove_pac()](https://lore.kernel.org/linux-bluetooth/179562661063.1207837.9138567383887194432.git-patchwork-notify@kernel.org/)
- [shared/bap: Remove broadcast sink PACs in bt_bap_remove_pac()](https://lore.kernel.org/linux-bluetooth/179562660940.1207837.11592746206680106533.git-patchwork-notify@kernel.org/)
- [shared/bap: Don't fail an ASE CP write with an unknown opcode](https://lore.kernel.org/linux-bluetooth/179562660826.1207837.2761269908450253334.git-patchwork-notify@kernel.org/)
- [shared/vcp: Notify Volume State on Mute](https://lore.kernel.org/linux-bluetooth/179562660705.1207837.13801506021223915525.git-patchwork-notify@kernel.org/)

### Pushed to bluez repositories

- None recorded this week.

---

## Company Focus Areas

### Independent Contributors

- [docs: ioctl-number: update entries](https://lore.kernel.org/linux-bluetooth/20261125061340.3402300-1-rdunlap@infradead.org/)
- [AVRCP browsing fixes](https://lore.kernel.org/linux-bluetooth/20261124121904.3267700-1-simon.mikuda@streamunlimited.com/)
- [AVRCP browsing fixes, and browsing and cover art in the target role](https://lore.kernel.org/linux-bluetooth/20261123165932.470612-1-simon.mikuda@streamunlimited.com/)
- [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261127085525.264299-1-rolandschober1968@gmail.com/)

### Qualcomm

- [tools/test-runner: Add arm64 host support](https://lore.kernel.org/linux-bluetooth/20261125-tr_arm64-v2-0-4f02989f17ba@oss.qualcomm.com/)
- [arm64: dts: monaco-arduino-monza: Add support for LGA WiFi/BT module](https://lore.kernel.org/linux-bluetooth/20261123-monza-wireless-v9-0-450d7d764aea@oss.qualcomm.com/)
- [Bluetooth: hci_qca: Add M.2 Bluetooth device support using pwrseq](https://lore.kernel.org/linux-bluetooth/20261123-monza-wireless-v8-1-a8b38604be6c@oss.qualcomm.com/)
- [Bluetooth: hci_qca: Add M.2 Bluetooth device support using pwrseq](https://lore.kernel.org/linux-bluetooth/20261123-monza-wireless-v9-1-450d7d764aea@oss.qualcomm.com/)

### Intel

- [Channel Sounding and RAP fixes](https://lore.kernel.org/linux-bluetooth/20261123175125.3642617-1-luiz.dentz@gmail.com/)
- [Channel Sounding and RAP fixes](https://lore.kernel.org/linux-bluetooth/20261124153856.216054-1-luiz.dentz@gmail.com/)
- [Add tests for security of deferred setup](https://lore.kernel.org/linux-bluetooth/20261125211200.1955466-1-luiz.dentz@gmail.com/)
- [Add tests for security of deferred setup](https://lore.kernel.org/linux-bluetooth/20261124205102.737384-1-luiz.dentz@gmail.com/)

### Collabora

- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261124092248.207565-1-frederic.danis@collabora.com/)
- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261124145653.336273-1-frederic.danis@collabora.com/)
- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261125133756.551659-1-frederic.danis@collabora.com/)
- [client/btpclient: Security Level reporting](https://lore.kernel.org/linux-bluetooth/20261126085211.80204-1-frederic.danis@collabora.com/)

### MediaTek

- [Bluetooth: btusb: Do not set BROKEN_ENHANCED_SETUP_SYNC_CONN for newer MediaTek ...](https://lore.kernel.org/linux-bluetooth/20261124022318.663787-2-chris.lu@mediatek.com/)
- [mediatek MT7925: update bluetooth firmware to 20261126113256](https://lore.kernel.org/linux-bluetooth/20261127151903.183649-1-chris.lu@mediatek.com/)

### BayLibre

- [Bluetooth: hci_bcm4377: Use named initializers for pci_device_id array](https://lore.kernel.org/linux-bluetooth/20261123160421.3227994-2-u.kleine-koenig@baylibre.com/)

### Debian

- [[regression 6.1.y] 967473b1e8bb ("Bluetooth: L2CAP: Fix slab-use-after-free Read...](https://lore.kernel.org/linux-bluetooth/179567271700.947722.15185762256491350563@eldamar.lan/)

### Red Hat

- [Add meson build system, tool unit tests, and HTML docs](https://lore.kernel.org/linux-bluetooth/20261124155319.1752879-1-hadess@hadess.net/)
