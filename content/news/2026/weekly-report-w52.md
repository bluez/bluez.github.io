---
title: "linux-bluetooth Weekly Report - Week 52"
date: 2026-12-27
summary: "Total messages: 317 (223 human, 94 CI/bot)"
draft: false
---

**Total messages: 317 (223 human, 94 CI/bot)**

Note: Of the 317 messages, 223 are human-generated, 94 are CI/bot (bluez.test.bot: 66, Sasha Levin: 19, bugzilla-daemon: 6, syzbot: 2, kernel test robot: 1).

---

## Summary
During week 52 (21 - 27 December 2026) the linux-bluetooth mailing list carried 317 messages, 223 from contributors and 94 from CI and bots. There were 100 human-initiated threads: 60 kernel patch series, 28 BlueZ userspace series and 12 discussions or reports. The most active contributor was Roland Schober (Independent) with 36 messages. 9 series went through more than one revision during the week.

---

## Key Patch Series & Discussions

### Kernel Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [Bluetooth: Fix L2CAP, SMP, and HCI issues (batch 2)](https://lore.kernel.org/linux-bluetooth/20261223161304.2290575-1-lee@kernel.org/) | Lee Jones | Independent | 9 | Version 3 |
| [Bluetooth: PA: Periodic advertising sockets](https://lore.kernel.org/linux-bluetooth/20261223124020.355308-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 2 |
| [Bluetooth: PA: Periodic advertising sockets](https://lore.kernel.org/linux-bluetooth/20261222140718.653612-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 7 | Initial version |
| [Bluetooth: PA: Periodic advertising sockets](https://lore.kernel.org/linux-bluetooth/20261225121533.2049115-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 7 | Version 3 |
| [Bluetooth: hci_serdev: fix hang when unbinding during setup](https://lore.kernel.org/linux-bluetooth/20261226112640.1319452-1-arsenova@a7snv.com/) | Yun Wang | Independent | 5 | Version 2 |
| [Bluetooth: PA: Periodic advertising sockets](https://lore.kernel.org/linux-bluetooth/20261227102623.3485585-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 4 |
| [Bluetooth: hci_serdev: fix hang when unbinding during setup](https://lore.kernel.org/linux-bluetooth/20261224174346.3616894-1-arsenova@a7snv.com/) | Yun Wang | Independent | 4 | Initial version |
| [Bluetooth: dt-bindings: add qcom,qca6595-bt](https://lore.kernel.org/linux-bluetooth/20261225-qca6595-bt-support-v5-1-e46f548b0d61@oss.qualcomm.com/) | Junlin Zhang | Qualcomm | 2 | Version 5 |
| [Bluetooth: hci_serdev: fix hang when unbinding during setup](https://lore.kernel.org/linux-bluetooth/20261226113021.1323598-1-arsenova@a7snv.com/) | Yun Wang | Independent | 3 | Version 2 |
| [Bluetooth: hci_serdev: fix hang when unbinding during setup](https://lore.kernel.org/linux-bluetooth/20261226113552.1325999-1-arsenova@a7snv.com/) | Yun Wang | Independent | 3 | Version 2 |
| [Bluetooth: btnxpuart: Fix power handling and reopen](https://lore.kernel.org/linux-bluetooth/20261224031519.1159248-1-alex.zhou@oss.nxp.com/) | Alex Zhou | Independent | 2 | Version 2 |
| [Bluetooth: hci_serdev: fix hang when unbinding during setup](https://lore.kernel.org/linux-bluetooth/20261224180335.3999269-1-arsenova@a7snv.com/) | Yun Wang | Independent | 2 | Initial version |

### BlueZ Userspace Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [x86/cpu: Replace X86_FEATURE_ZEN with X86_FEATURE_HYGON on Hygon](https://lore.kernel.org/linux-bluetooth/20261223065800.470334-1-wanglin@open-hieco.net/) | Lin Wang | Independent | 11 | Initial version |
| [client/btpclient: Security Level reporting](https://lore.kernel.org/linux-bluetooth/20261221162142.1373440-1-frederic.danis@collabora.com/) | Frédéric Danis | Collabora | 5 | Version 9 |
| [Add RoleSwitch option for profile listeners](https://lore.kernel.org/linux-bluetooth/20261223223648.190146-1-hector@hectorzelaya.dev/) | Hector Zelaya | Independent | 2 | Initial version |
| [monitor: Harden print_packet against untrusted input](https://lore.kernel.org/linux-bluetooth/20261223094410.321251-1-akolesnik@astralinux.ru/) | Andrey Kolesnik | Independent | 2 | Initial version |
| [btusb: MT7925 (0e8d:e025) ACL throughput degrades until reconnect, gone with ena...](https://lore.kernel.org/linux-bluetooth/21bfdbf2-c13f-4f23-a26f-d69e5e87c3cc@attekmi.com/) | Oleh Kurudz | Independent | 1 | Initial version |
| [shared/ad: Fix regression in pattern matching](https://lore.kernel.org/linux-bluetooth/20261226034234.509114-1-jason@dickson.st/) | Jason Lewis | Independent | 2 | Initial version |
| [shared/hog: Use Write Long for long Report values](https://lore.kernel.org/linux-bluetooth/20261221120338.89899-1-jgallegohijo@gmail.com/) | Juan Gallego Soler | Independent | 2 | Initial version |
| [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261224-qca6595-bt-support-v1-0-a03ed9e00cf6@oss.qualcomm.com/) | Junlin Zhang | Qualcomm | 2 | Initial version |
| [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261224-qca6595-bt-support-v2-0-7c2117cba675@oss.qualcomm.com/) | Junlin Zhang | Qualcomm | 2 | Version 2 |
| [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261224-qca6595-bt-support-v3-0-49834b21deec@oss.qualcomm.com/) | Junlin Zhang | Qualcomm | 2 | Version 3 |
| [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261224-qca6595-bt-support-v4-0-a83e8662037d@oss.qualcomm.com/) | Junlin Zhang | Qualcomm | 2 | Version 4 |
| [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261225-qca6595-bt-support-v5-0-e46f548b0d61@oss.qualcomm.com/) | Junlin Zhang | Qualcomm | 2 | Version 5 |

### Discussions & Bug Reports

| Topic | From | Notes |
|-------|------|-------|
| [PAwR support in BlueZ: D-Bus API or PA sockets?](https://lore.kernel.org/linux-bluetooth/CAMuMMbpaW4fW8of9du4qtiCQ5AumNcXZ0ijKZf6kCBhEN67Tqg@mail.gmail.com/) | Kazem Firouzmandi | 5 messages |
| [[BUG] Bluetooth: Realtek RTL8852BE-VT (0bda:b86a) serializes equal-interval dual...](https://lore.kernel.org/linux-bluetooth/CAL5LVLX+oKJssTbtHCrWOywGWX7EKm+OvbjqQh3w=2GY-LKirw@mail.gmail.com/) | Shubh Panchal | 2 messages |
| [RTL8852BT (13d3:3619): A2DP stalls with firmware 0x06EBC65F, works with 0x1881BA...](https://lore.kernel.org/linux-bluetooth/e8e75902-4d31-454f-af1e-c1527af565ea@gmail.com/) | Lorenzo Cozzaglio | 1 message |
| [[BUG] Bluetooth: btusb: BT DONGLE10 (0a12:0001) drops off USB after Inquiry](https://lore.kernel.org/linux-bluetooth/CAELOtO4uo5nHSc+7Jw58SH8U1hZ=nZps53ToJaR7p=64f0VD=g@mail.gmail.com/) | Carlos Dourado | 1 message |
| [[BUG] Bluetooth: mgmt: deadlock cancelling discov_off synchronously under hdev->...](https://lore.kernel.org/linux-bluetooth/179786175489.243262.6848034149942584182@whu.edu.cn/) | Keqin Zhang | 1 message |
| [[BUG] L2CAP: HID ctrl connect refused with "security block" while encryption is ...](https://lore.kernel.org/linux-bluetooth/CA+QFmyYSmaxwLcbF5ZGhjp99cb86DpR5L8nnh=cAjserXARD4A@mail.gmail.com/) | Dmitriy Potapov | 1 message |
| [[BUG] MediaTek MT7902 (13d3:3579): HCI scan/inquiry return Success with zero rep...](https://lore.kernel.org/linux-bluetooth/6ce1083a-8372-4846-9cae-9dd8641cc8ef@gmail.com/) | Ange | 1 message |
| [[BUG] btrtl: RTL8852CU (13d3:3586) stops reporting LE Connection Complete while ...](https://lore.kernel.org/linux-bluetooth/CAPkAZdwNZNtk_LNnS_bYGYLYr1XtnFsyEKE7g0fdn73b64ZJtA@mail.gmail.com/) | Chad Spensky | 1 message |

---

## Series Revised This Week

| Topic | Revisions |
|-------|-----------|
| [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261225-qca6595-bt-support-v6-0-873611105267@oss.qualcomm.com/) | v1->v2->v3->v4->v5->v6 |
| [Bluetooth: PA: Periodic advertising sockets](https://lore.kernel.org/linux-bluetooth/20261227102623.3485585-1-rolandschober1968@gmail.com/) | v1->v2->v3->v4 |
| [Bluetooth: btintel: Add FSEQ support to the Intel BT driver](https://lore.kernel.org/linux-bluetooth/20261221090326.235024-1-aluvala.sai.teja@intel.com/) | v1->v2 |
| [Bluetooth: dt-bindings: add qcom,qca6595-bt](https://lore.kernel.org/linux-bluetooth/20261225-qca6595-bt-support-v6-1-873611105267@oss.qualcomm.com/) | v5->v6 |
| [Bluetooth: hci_qca: Do not write to the serial port after it is closed](https://lore.kernel.org/linux-bluetooth/20261226112640.1319452-2-arsenova@a7snv.com/) | v1->v2 |
| [Bluetooth: hci_serdev: fix hang when unbinding during setup](https://lore.kernel.org/linux-bluetooth/20261226112640.1319452-1-arsenova@a7snv.com/) | v1->v2 |
| [Bluetooth: hci_sync: Disable PA before removing an advertising set](https://lore.kernel.org/linux-bluetooth/20261227102623.3485585-2-rolandschober1968@gmail.com/) | v1->v2->v3->v4 |
| [Bluetooth: hci_sync: Fix missing random address of set 0x00](https://lore.kernel.org/linux-bluetooth/20261226115635.2872663-1-rolandschober1968@gmail.com/) | v1->v2->v3 |
| [dt-bindings: bluetooth: add qcom,qca6595-bt](https://lore.kernel.org/linux-bluetooth/20261224-qca6595-bt-support-v4-1-a83e8662037d@oss.qualcomm.com/) | v1->v2->v3->v4 |

---

## Top Contributors (by message count)

| Contributor | Affiliation | Messages |
|-------------|-------------|----------|
| Roland Schober | Independent | 36 |
| Yun Wang | Independent | 29 |
| Junlin Zhang | Qualcomm | 20 |
| Lin Wang | Independent | 12 |
| Lee Jones | Independent | 10 |
| Frédéric Danis | Collabora | 6 |
| Dmitry Baryshkov | Qualcomm | 6 |
| Wei Deng | Qualcomm | 5 |
| Kazem Firouzmandi | Independent | 4 |
| Andrey Kolesnik | Independent | 4 |

---

## Merged to master (BlueZ & bluetooth-next)

### Applied to bluetooth-next (kernel, via patchwork notifications)

- None recorded this week.

### Pushed to bluez repositories

- None recorded this week.

---

## Company Focus Areas

### Independent Contributors

- [x86/cpu: Replace X86_FEATURE_ZEN with X86_FEATURE_HYGON on Hygon](https://lore.kernel.org/linux-bluetooth/20261223065800.470334-1-wanglin@open-hieco.net/)
- [Bluetooth: Fix L2CAP, SMP, and HCI issues (batch 2)](https://lore.kernel.org/linux-bluetooth/20261223161304.2290575-1-lee@kernel.org/)
- [Bluetooth: PA: Periodic advertising sockets](https://lore.kernel.org/linux-bluetooth/20261223124020.355308-1-rolandschober1968@gmail.com/)
- [Bluetooth: PA: Periodic advertising sockets](https://lore.kernel.org/linux-bluetooth/20261222140718.653612-1-rolandschober1968@gmail.com/)

### Qualcomm

- [Bluetooth: dt-bindings: add qcom,qca6595-bt](https://lore.kernel.org/linux-bluetooth/20261225-qca6595-bt-support-v5-1-e46f548b0d61@oss.qualcomm.com/)
- [Bluetooth: qca: add QCA6595 support](https://lore.kernel.org/linux-bluetooth/20261225-qca6595-bt-support-v5-2-e46f548b0d61@oss.qualcomm.com/)
- [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261224-qca6595-bt-support-v1-0-a03ed9e00cf6@oss.qualcomm.com/)
- [Add QCA6595 Bluetooth support](https://lore.kernel.org/linux-bluetooth/20261224-qca6595-bt-support-v2-0-7c2117cba675@oss.qualcomm.com/)

### Intel

- [Bluetooth: btintel: Add FSEQ support to the Intel BT driver](https://lore.kernel.org/linux-bluetooth/20261221082445.201586-1-aluvala.sai.teja@intel.com/)
- [Bluetooth: btintel: Add FSEQ support to the Intel BT driver](https://lore.kernel.org/linux-bluetooth/20261221090326.235024-1-aluvala.sai.teja@intel.com/)

### Collabora

- [client/btpclient: Security Level reporting](https://lore.kernel.org/linux-bluetooth/20261221162142.1373440-1-frederic.danis@collabora.com/)
