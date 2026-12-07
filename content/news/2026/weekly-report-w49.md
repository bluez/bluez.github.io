---
title: "linux-bluetooth Weekly Report - Week 49"
date: 2026-12-06
summary: "Total messages: 499 (366 human, 133 CI/bot)"
draft: false
---

**Total messages: 499 (366 human, 133 CI/bot)**

Note: Of the 499 messages, 366 are human-generated, 133 are CI/bot (bluez.test.bot: 83, patchwork-bot+bluetooth: 36, bugzilla-daemon: 7, Sasha Levin: 4, kernel test robot: 2, patchwork-bot+netdevbpf: 1).

---

## Summary
During week 49 (30 November - 6 December 2026) the linux-bluetooth mailing list carried 499 messages, 366 from contributors and 133 from CI and bots. There were 140 human-initiated threads: 75 kernel patch series, 60 BlueZ userspace series and 5 discussions or reports. 36 patches were applied via patchwork and 0 commits were pushed to bluez repositories. The most active contributor was Luiz Augusto von Dentz (Intel) with 92 messages. 23 series went through more than one revision during the week.

---

## Key Patch Series & Discussions

### Kernel Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261203221405.682222-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 2 |
| [Bluetooth: qca: add WCN7861 support](https://lore.kernel.org/linux-bluetooth/20261205050048.2994538-1-xiaqinghuan@mail.ustc.edu.cn/) | Qianhui Xu | Independent | 2 | Version 2 |
| [Bluetooth: LE connection event length requests](https://lore.kernel.org/linux-bluetooth/20261203015454.3566161-1-cochcoder@proton.me/) | Kyle Pepper | Independent | 2 | Version 2 |
| [Bluetooth: 6lowpan: fix netdev teardown UAF and registration rollback GPF](https://lore.kernel.org/linux-bluetooth/20261130102854.1553-1-luob87709@gmail.com/) | Bin Luo (University of Electronic Science and Technology of China) | Independent | 2 | Initial version |
| [Bluetooth: L2CAP: Restrict LE credits to connected CoCs](https://lore.kernel.org/linux-bluetooth/20261201022855.1483888-1-cochcoder@proton.me/) | Kyle Pepper | Independent | 2 | Version 16 |
| [Bluetooth: btintel_pcie: Add yoyo configuration for trigger tlv](https://lore.kernel.org/linux-bluetooth/20261202113103.69237-1-ajay.k.v@intel.com/) | Ajay KV | Intel | 3 | Version 2 |
| [Bluetooth: L2CAP: Fix LE credits resuming channels pending security](https://lore.kernel.org/linux-bluetooth/20261203181401.774560-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 2 | Version 17 |
| [Bluetooth: L2CAP: Fix LE credits resuming channels pending security](https://lore.kernel.org/linux-bluetooth/20261203204620.930964-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 2 | Version 18 |
| [Bluetooth: L2CAP: Fix LE credits resuming channels pending security](https://lore.kernel.org/linux-bluetooth/20261204140210.1149344-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 2 | Version 19 |
| [Bluetooth: L2CAP: Fix LE credits resuming channels pending security](https://lore.kernel.org/linux-bluetooth/20261204153105.1183145-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 2 | Version 20 |
| [Bluetooth: L2CAP: Fix LE credits resuming channels pending security](https://lore.kernel.org/linux-bluetooth/20261204202912.1336184-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 2 | Version 21 |
| [Bluetooth: L2CAP: Restrict LE credits to connected CoCs](https://lore.kernel.org/linux-bluetooth/20261203183345.111691-1-cochcoder@proton.me/) | Kyle Pepper | Independent | 1 | Version 17 |

### BlueZ Userspace Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261203221532.682750-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 12 | Version 3 |
| [Fix GATT over BR/EDR](https://lore.kernel.org/linux-bluetooth/20261201195313.3564498-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 9 | Version 3 |
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261202125241.348452-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 9 | Version 2 |
| [Accept HoG Report Map longer than 512 octets](https://lore.kernel.org/linux-bluetooth/20261203153408.31769-1-seb.witt@googlemail.com/) | Sebastian | Independent | 6 | Version 3 |
| [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/20261201190325.110874-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 6 | Version 12 |
| [Enable bluetooth on BeagleV-Ahead](https://lore.kernel.org/linux-bluetooth/20261130152100.164892-1-thomas.gerner@muenchen-mail.de/) | Thomas Gerner | Independent | 2 | Version 3 |
| [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/20261201151958.1111284-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 6 | Version 10 |
| [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/20261201152853.1118148-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 6 | Version 11 |
| [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261130091052.383139-1-frederic.danis@collabora.com/) | Frédéric Danis | Collabora | 6 | Version 6 |
| [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261202145219.834372-1-frederic.danis@collabora.com/) | Frédéric Danis | Collabora | 6 | Version 7 |
| [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261204160416.1254097-1-frederic.danis@collabora.com/) | Frédéric Danis | Collabora | 6 | Version 8 |
| [tools/test-runner: Add arm64 support with QEMU](https://lore.kernel.org/linux-bluetooth/20261203-tr_arm64-v3-0-8677b013899a@oss.qualcomm.com/) | Zijun Hu | Qualcomm | 6 | Version 3 |

### Discussions & Bug Reports

| Topic | From | Notes |
|-------|------|-------|
| [[REGRESSION] Bluetooth: btmtk: MT7921 (13d3:3563) drops off USB and cannot re-en...](https://lore.kernel.org/linux-bluetooth/1667259847.243881.1796458856195@mail.yahoo.com/) | Presiyan Kostov | 3 messages |
| [[GIT PULL] bluetooth 2026-11-30](https://lore.kernel.org/linux-bluetooth/20261130173722.334272-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | 2 messages |
| [[REGRESSION] Bluetooth: no MGMT Device Connected when encryption completes befor...](https://lore.kernel.org/linux-bluetooth/CAAjxo7GbpbPe-TXto73g0n9bXZ8z3LeOF7OB-+DWzR7zLWJ_KQ@mail.gmail.com/) | Utku Helvacı | 1 message |
| [mediatek MT7922: update bluetooth firmware to 20261202143719](https://lore.kernel.org/linux-bluetooth/20261204062706.3105772-1-chris.lu@mediatek.com/) | Chris Lu | 1 message |
| [mediatek MT7928: Add bluetooth firmware for MT7928 BT](https://lore.kernel.org/linux-bluetooth/20261203111612.2317050-1-chris.lu@mediatek.com/) | Chris Lu | 1 message |

---

## Series Revised This Week

| Topic | Revisions |
|-------|-----------|
| [Accept HoG Report Map longer than 512 octets](https://lore.kernel.org/linux-bluetooth/20261203153408.31769-1-seb.witt@googlemail.com/) | v1->v2->v3 |
| [Bluetooth: Allow custom matching of synchronous LE events](https://lore.kernel.org/linux-bluetooth/20261204010225.3029996-2-cochcoder@proton.me/) | v3->v4 |
| [Bluetooth: L2CAP: Fix LE credits resuming channels pending security](https://lore.kernel.org/linux-bluetooth/20261204202912.1336184-1-luiz.dentz@gmail.com/) | v17->v18->v19->v20->v21 |
| [Bluetooth: L2CAP: Restrict LE credits to connected CoCs](https://lore.kernel.org/linux-bluetooth/20261204202912.1336184-2-luiz.dentz@gmail.com/) | v15->v16->v17->v18->v19->v20->v21 |
| [Bluetooth: LE connection event length requests](https://lore.kernel.org/linux-bluetooth/20261203015454.3566161-1-cochcoder@proton.me/) | v1->v2 |
| [Bluetooth: Load LE connection event length hints through MGMT](https://lore.kernel.org/linux-bluetooth/20261204010225.3029996-1-cochcoder@proton.me/) | v3->v4 |
| [Bluetooth: Match LE connection update completions](https://lore.kernel.org/linux-bluetooth/20261203015454.3566161-2-cochcoder@proton.me/) | v1->v2 |
| [Bluetooth: RFCOMM: Serialize tty unparenting with hci_conn_del_sysfs()](https://lore.kernel.org/linux-bluetooth/20261130173508.78016-1-loreferro01@gmail.com/) | v1->v2 |
| [Bluetooth: btintel_pcie: Add yoyo configuration for trigger tlv](https://lore.kernel.org/linux-bluetooth/20261202113103.69237-1-ajay.k.v@intel.com/) | v1->v2 |
| [Bluetooth: hci_core: lookup hci_conn on RX path on protocol side](https://lore.kernel.org/linux-bluetooth/20261130041916.132-2-junzheyu1@gmail.com/) | v2->v3 |
| [Bluetooth: hci_event: Disconnect if the encryption key size is not val](https://lore.kernel.org/linux-bluetooth/20261201190325.110874-2-luiz.dentz@gmail.com/) | v8->v9->v10->v11->v12 |
| [Bluetooth: hci_event: Fix not emitting Device Connected event](https://lore.kernel.org/linux-bluetooth/20261204140627.1150694-1-luiz.dentz@gmail.com/) | v1->v2 |

---

## Top Contributors (by message count)

| Contributor | Affiliation | Messages |
|-------------|-------------|----------|
| Luiz Augusto von Dentz | Intel | 92 |
| Leon Romanovsky | Independent | 37 |
| Roland Schober | Independent | 30 |
| Frédéric Danis | Collabora | 23 |
| Simon Mikuda | Independent | 20 |
| Kyle Pepper | Independent | 18 |
| Sebastian | Independent | 18 |
| Zijun Hu | Qualcomm | 10 |
| Ajay KV | Intel | 7 |
| Manivannan Sadhasivam | Independent | 6 |

---

## Merged to master (BlueZ & bluetooth-next)

### Applied to bluetooth-next (kernel, via patchwork notifications)

- [Bluetooth: hci_event: Requeue failed name resolutions](https://lore.kernel.org/linux-bluetooth/179606882099.3991376.4250760495505839764.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel_pcie: Fix RX hdev publication race](https://lore.kernel.org/linux-bluetooth/179606881949.3991376.868806568356954733.git-patchwork-notify@kernel.org/)
- [Bluetooth: MGMT: Fix Read Advertising Features hiding instances](https://lore.kernel.org/linux-bluetooth/179606881799.3991376.11787369999469899091.git-patchwork-notify@kernel.org/)
- [Bluetooth: virtio_bt: fix skb double-free when send fails](https://lore.kernel.org/linux-bluetooth/179606881649.3991376.4330037797610160331.git-patchwork-notify@kernel.org/)
- [Bluetooth: btmrvl_sdio: Bound fw dump count by memory table size](https://lore.kernel.org/linux-bluetooth/179606881499.3991376.8331723329467468105.git-patchwork-notify@kernel.org/)
- [Bluetooth: L2CAP: Don't lower the MPS of a credit based channel](https://lore.kernel.org/linux-bluetooth/179606881349.3991376.15319663032893898937.git-patchwork-notify@kernel.org/)
- [Bluetooth: btusb: Add QCA Rome support for Surface Laptop 3 AMD (0cf3:](https://lore.kernel.org/linux-bluetooth/179606881199.3991376.8523639166368215539.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_serdev: Unregister HCI before freeing the TX buffer](https://lore.kernel.org/linux-bluetooth/179606881049.3991376.12957225047269891763.git-patchwork-notify@kernel.org/)
- [Bluetooth: btusb: free skb and setup packet of deferred TX URBs](https://lore.kernel.org/linux-bluetooth/179606880899.3991376.17081504395699932788.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: Use the fallback address when no Local RPA](https://lore.kernel.org/linux-bluetooth/179606880749.3991376.13341118875384697268.git-patchwork-notify@kernel.org/)
- [Bluetooth: RFCOMM: Fix listener shutdown and TTY setup](https://lore.kernel.org/linux-bluetooth/179606880626.3991376.3477721808425144328.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel_pcie: Add support for paging over DRAM](https://lore.kernel.org/linux-bluetooth/179615220475.949304.17347921301540490317.git-patchwork-notify@kernel.org/)
- [Bluetooth: L2CAP: Fix accepting channels with insufficient security](https://lore.kernel.org/linux-bluetooth/179615820749.1001355.15016576357622425984.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel: Gate UEFI configuration on GUID lock status](https://lore.kernel.org/linux-bluetooth/179623380699.2098082.9429983511476740214.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel_pcie: Add yoyo configuration for trigger tlv](https://lore.kernel.org/linux-bluetooth/179623380575.2098082.7121855335681830045.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: Fix not emitting Device Connected event](https://lore.kernel.org/linux-bluetooth/179639880490.1232901.12641050965610717250.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_qca: Reset the in-band sleep state on power off](https://lore.kernel.org/linux-bluetooth/179640061015.1250723.18422103884077012703.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_conn: Don't leak hci_conn when dequeuing its create com](https://lore.kernel.org/linux-bluetooth/179640060865.1250723.9288427602692734170.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel_pcie: Fix context analysis errors on req_lock](https://lore.kernel.org/linux-bluetooth/179640060715.1250723.2148150903362749738.git-patchwork-notify@kernel.org/)
- [Bluetooth: 6lowpan: fix netdev teardown UAF and registration rollback](https://lore.kernel.org/linux-bluetooth/179640120515.1256076.15826189904661657971.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel_pcie: Rename yoyo enable flag to ENABLE_YOYO](https://lore.kernel.org/linux-bluetooth/179641680739.1879734.3568044036716981779.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_qca: Wait for baudrate change event on WCN6750/6855/785](https://lore.kernel.org/linux-bluetooth/179641680615.1879734.4368723458009162837.git-patchwork-notify@kernel.org/)

### Applied to BlueZ (via patchwork notifications)

- [obexd/map: Populate new messages with event data](https://lore.kernel.org/linux-bluetooth/179614201124.849110.9279125118328518442.git-patchwork-notify@kernel.org/)
- [input: Do not re-page HID devices that disconnected on purpose](https://lore.kernel.org/linux-bluetooth/179614200974.849110.5682211477460465672.git-patchwork-notify@kernel.org/)
- [obexd: Request the bus name after initialisation](https://lore.kernel.org/linux-bluetooth/179614200824.849110.569372516464889101.git-patchwork-notify@kernel.org/)
- [adapter: Load defaults before probing drivers](https://lore.kernel.org/linux-bluetooth/179614200700.849110.14148731820139318295.git-patchwork-notify@kernel.org/)
- [asha: Notify connection interval changes](https://lore.kernel.org/linux-bluetooth/179614260674.858264.5102212823908119707.git-patchwork-notify@kernel.org/)
- [avrcp: Defer init until service discovery completes](https://lore.kernel.org/linux-bluetooth/179614260550.858264.4618714495195390169.git-patchwork-notify@kernel.org/)
- [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/179615820625.1001355.13416179778202339023.git-patchwork-notify@kernel.org/)
- [Add tests for security of deferred setup](https://lore.kernel.org/linux-bluetooth/179624100799.2151521.7369975226277546058.git-patchwork-notify@kernel.org/)
- [Fix mgmt endianness on big-endian hosts](https://lore.kernel.org/linux-bluetooth/179624100675.2151521.11767974995808543715.git-patchwork-notify@kernel.org/)
- [midi: Fix stall when timestampHigh is zero](https://lore.kernel.org/linux-bluetooth/179632980689.648684.9837053074953677542.git-patchwork-notify@kernel.org/)
- [Accept HoG Report Map longer than 512 octets](https://lore.kernel.org/linux-bluetooth/179632980565.648684.11377610717097237357.git-patchwork-notify@kernel.org/)
- [mgmt-tester: Add test for Device Connected with missing remote feature](https://lore.kernel.org/linux-bluetooth/179639880764.1232901.16809298596907304525.git-patchwork-notify@kernel.org/)
- [Enable bluetooth on BeagleV-Ahead](https://lore.kernel.org/linux-bluetooth/179640060590.1250723.3545398333493615094.git-patchwork-notify@kernel.org/)
- [doc/ci.config: Enable CONFIG_BT_INTEL_PCIE](https://lore.kernel.org/linux-bluetooth/179641681036.1879734.3526455316750404081.git-patchwork-notify@kernel.org/)

### Pushed to bluez repositories

- None recorded this week.

---

## Company Focus Areas

### Independent Contributors

- [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261203221532.682750-1-rolandschober1968@gmail.com/)
- [Fix GATT over BR/EDR](https://lore.kernel.org/linux-bluetooth/20261201195313.3564498-1-simon.mikuda@streamunlimited.com/)
- [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261202125241.348452-1-rolandschober1968@gmail.com/)
- [Accept HoG Report Map longer than 512 octets](https://lore.kernel.org/linux-bluetooth/20261203153408.31769-1-seb.witt@googlemail.com/)

### Intel

- [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/20261201190325.110874-1-luiz.dentz@gmail.com/)
- [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/20261201151958.1111284-1-luiz.dentz@gmail.com/)
- [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/20261201152853.1118148-1-luiz.dentz@gmail.com/)
- [L2CAP: Fix channels being established with insufficient security](https://lore.kernel.org/linux-bluetooth/20261130195654.560637-1-luiz.dentz@gmail.com/)

### Qualcomm

- [tools/test-runner: Add arm64 support with QEMU](https://lore.kernel.org/linux-bluetooth/20261203-tr_arm64-v3-0-8677b013899a@oss.qualcomm.com/)
- [Bluetooth: hci_qca: Wait for baudrate change event on WCN6750/6855/7850/QCC2072](https://lore.kernel.org/linux-bluetooth/20261202110933.2986272-1-shuai.zhang@oss.qualcomm.com/)
- [Bluetooth: hci_qca: Detect QCC2072 on WCN7850 M.2 slot](https://lore.kernel.org/linux-bluetooth/20261202-gly_hmt_clg-v1-1-894499b77db1@oss.qualcomm.com/)
- [Bluetooth: hci_qca: Wait for baudrate change event on WCN6750/6855/7850](https://lore.kernel.org/linux-bluetooth/20261203024327.2187822-1-shuai.zhang@oss.qualcomm.com/)

### Collabora

- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261130091052.383139-1-frederic.danis@collabora.com/)
- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261202145219.834372-1-frederic.danis@collabora.com/)
- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261204160416.1254097-1-frederic.danis@collabora.com/)

### Google

- [midi: Fix stall when timestampHigh is zero](https://lore.kernel.org/linux-bluetooth/20261203164225.3278460-1-nauta@google.com/)
- [midi: Fix stall when timestampHigh is zero](https://lore.kernel.org/linux-bluetooth/20261202180142.3189154-1-nauta@google.com/)
- [sbc: Fix SBC_ALIGNED attribute order in sbv_priv](https://lore.kernel.org/linux-bluetooth/20261201231851.2801255-1-durandal@google.com/)

### MediaTek

- [mediatek MT7922: update bluetooth firmware to 20261202143719](https://lore.kernel.org/linux-bluetooth/20261204062706.3105772-1-chris.lu@mediatek.com/)
- [mediatek MT7928: Add bluetooth firmware for MT7928 BT](https://lore.kernel.org/linux-bluetooth/20261203111612.2317050-1-chris.lu@mediatek.com/)
