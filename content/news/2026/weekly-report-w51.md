---
title: "linux-bluetooth Weekly Report - Week 51"
date: 2026-12-20
summary: "Total messages: 687 (547 human, 140 CI/bot)"
draft: false
---

**Total messages: 687 (547 human, 140 CI/bot)**

Note: Of the 687 messages, 547 are human-generated, 140 are CI/bot (bluez.test.bot: 98, patchwork-bot+bluetooth: 32, bugzilla-daemon: 8, Sasha Levin: 1, patchwork-bot+netdevbpf: 1).

---

## Summary
During week 51 (14 - 20 December 2026) the linux-bluetooth mailing list carried 687 messages, 547 from contributors and 140 from CI and bots. There were 157 human-initiated threads: 91 kernel patch series, 54 BlueZ userspace series and 12 discussions or reports. 32 patches were applied via patchwork and 0 commits were pushed to bluez repositories. The most active contributor was Luiz Augusto von Dentz (Intel) with 262 messages. 38 series went through more than one revision during the week.

---

## Key Patch Series & Discussions

### Kernel Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [Bluetooth: Fix L2CAP, SMP, and HCI issues (batch 2)](https://lore.kernel.org/linux-bluetooth/20261217122930.2573814-1-lee@kernel.org/) | Lee Jones | Independent | 9 | Version 2 |
| [net: check linear skb access and type Bluetooth reads](https://lore.kernel.org/linux-bluetooth/20261218180609.52-1-deepspace185@gmail.com/) | Jishnav Somisetty | Independent | 7 | Initial version |
| [net: Typed peek and pull of linear skb headers](https://lore.kernel.org/linux-bluetooth/20261218201927.1956829-1-christian.sagstetter@gmail.com/) | Christian Sagstetter | Independent | 5 | Version 2 |
| [net: check linear skb access and type Bluetooth reads](https://lore.kernel.org/linux-bluetooth/20261219181423.3038-1-deepspace185@gmail.com/) | Jishnav Somisetty | Independent | 7 | Version 2 |
| [Bluetooth: btintel_pcie: Add TOP silent reset](https://lore.kernel.org/linux-bluetooth/20261216201026.345685-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 6 | Initial version |
| [Bluetooth: btintel_pcie: Add TOP silent reset](https://lore.kernel.org/linux-bluetooth/20261217023321.504760-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 5 | Version 2 |
| [Bluetooth: btusb: Fix broken HFP over HCI data path for Intel 8087:0a2a](https://lore.kernel.org/linux-bluetooth/20261215-fix_hfp_0a2a-v1-1-c9462f4592d7@oss.qualcomm.com/) | Zijun Hu | Qualcomm | 1 | Initial version |
| [Bluetooth: Disable LL Privacy on Intel JfP (8087:0aaa)](https://lore.kernel.org/linux-bluetooth/20261216214420.339615-1-dfrancio@gmail.com/) | Diego Francio | Independent | 2 | Version 3 |
| [Bluetooth: Fix discoverable timeout and broadcast sink QoS](https://lore.kernel.org/linux-bluetooth/20261214194039.1187754-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 3 | Version 15 |
| [Bluetooth: Fix discoverable timeout handling](https://lore.kernel.org/linux-bluetooth/20261216210756.369575-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 3 | Version 2 |
| [Bluetooth: btintel_pcie: Add TOP silent reset](https://lore.kernel.org/linux-bluetooth/20261217161647.753254-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 4 | Version 3 |
| [Bluetooth: btintel_pcie: Add TOP silent reset](https://lore.kernel.org/linux-bluetooth/20261217173421.918633-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 4 | Version 4 |

### BlueZ Userspace Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261214173255.1070867-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 39 | Version 5 |
| [test: functional: Extend discovery, HoG and LE Audio coverage](https://lore.kernel.org/linux-bluetooth/20261216155413.91596-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 15 | Version 2 |
| [test: functional: Extend discovery, HoG and LE Audio coverage](https://lore.kernel.org/linux-bluetooth/20261215181525.1730655-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 13 | Initial version |
| [Add the YourLand CodeBook](https://lore.kernel.org/linux-bluetooth/20261216135757.2179563-1-weihong.guan@gmail.com/) | Weihong Guan | Independent | 4 | Initial version |
| [test: functional: Cover stereo LC3, broadcast receiver sets, AVRCP and discovery](https://lore.kernel.org/linux-bluetooth/20261217182033.965384-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 10 | Initial version |
| [avrcp: Cover Art in the target role](https://lore.kernel.org/linux-bluetooth/20261216133826.4013638-1-asbjorn@hanafjedle.net/) | Asbjørn Enge | Independent | 5 | Initial version |
| [6lowpan: validate the headers used by IPHC compression](https://lore.kernel.org/linux-bluetooth/cover.1797519720.git.xuyuqiabc@gmail.com/) | Yuqi Xu | Independent | 1 | Initial version |
| [Discoverability across suspend and resume](https://lore.kernel.org/linux-bluetooth/20261217173347.918467-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 6 | Version 3 |
| [Bluetooth management and broadcast sink fixes and tests](https://lore.kernel.org/linux-bluetooth/20261214192527.1170503-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 4 | Version 2 |
| [Fix broadcast discovery after unicast playback](https://lore.kernel.org/linux-bluetooth/20261218172502.2092634-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 5 | Version 2 |
| [avrcp: Cover Art in the target role](https://lore.kernel.org/linux-bluetooth/20261218073523.2713073-1-asbjorn@hanafjedle.net/) | Asbjørn Enge | Independent | 5 | Version 2 |
| [client/btpclient: Security Level reporting](https://lore.kernel.org/linux-bluetooth/20261215072849.2932468-1-frederic.danis@collabora.com/) | Frédéric Danis | Collabora | 5 | Version 8 |

### Discussions & Bug Reports

| Topic | From | Notes |
|-------|------|-------|
| [Fix BlueZ build with HFP-HF support disabled](https://lore.kernel.org/linux-bluetooth/20261215130344.202165-1-k.samburskiy@omp.ru/) | Kirill Samburskiy | 3 messages |
| [[GIT PULL] bluetooth-next 2026-12-18](https://lore.kernel.org/linux-bluetooth/20261218162448.1993124-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | 2 messages |
| [回复: [REGRESSION] Bluetooth: L2CAP: MTUsig (48-byte) check breaks Huawei FreeBuds...](https://lore.kernel.org/linux-bluetooth/TYCPR01MB120215FE27348986EDF7D8E4CA05E2@TYCPR01MB12021.jpnprd01.prod.outlook.com/) | liao ken | 2 messages |
| [AX200 (8087:0029): no remote wakeup from system suspend for LE accept-list devic...](https://lore.kernel.org/linux-bluetooth/0cd626e4-9cee-4ae9-836c-e1372750988f@gmail.com/) | Sebastian Jimenez | 1 message |
| [Fwd: [RFC] device: BR/EDR connections while LE is connected and PreferredBearer=...](https://lore.kernel.org/linux-bluetooth/CAN3prAup=z=F+EmSzRPHk2Vv26oe5nqgWyggAGEZYPeQJN5nBg@mail.gmail.com/) | donggyu lee | 1 message |
| [Information required \| Procedure for upstreaming BlueZ patches](https://lore.kernel.org/linux-bluetooth/KUZPR02MB91374B4657063979121BF256F75E2@KUZPR02MB9137.apcprd02.prod.outlook.com/) | Bharatesha Gouda M Patil | 1 message |
| [MT7920: LE passive scan silent after concurrent btusb/mt7921e init](https://lore.kernel.org/linux-bluetooth/a1758e7e-392a-430c-863e-a5330ba440b2@hartkopp.net/) | Oliver Hartkopp | 1 message |
| [MT7927 (MT6639) Bluetooth firmware missing from linux-firmware](https://lore.kernel.org/linux-bluetooth/179759594709.7.14640405981988203539.1872524480@passmail.com/) | lk.gzpc0 | 1 message |

---

## Series Revised This Week

| Topic | Revisions |
|-------|-----------|
| [6lowpan: validate the headers used by IPHC compression](https://lore.kernel.org/linux-bluetooth/cover.1797568681.git.xuyuqiabc@gmail.com/) | v1->v2 |
| [Bluetooth: Add HCI_QUIRK_BROKEN_LL_PRIVACY](https://lore.kernel.org/linux-bluetooth/20261216214420.339615-2-dfrancio@gmail.com/) | v2->v3 |
| [Bluetooth: Add a management command to update the active LE interval](https://lore.kernel.org/linux-bluetooth/20261219081013.669804-2-cochcoder@proton.me/) | v1->v2 |
| [Bluetooth: Disable LL Privacy on Intel JfP (8087:0aaa)](https://lore.kernel.org/linux-bluetooth/20261216214420.339615-1-dfrancio@gmail.com/) | v2->v3 |
| [Bluetooth: Fix discoverable timeout and broadcast sink QoS](https://lore.kernel.org/linux-bluetooth/20261214194039.1187754-1-luiz.dentz@gmail.com/) | v10->v11->v12->v13->v14->v15 |
| [Bluetooth: Fix discoverable timeout handling](https://lore.kernel.org/linux-bluetooth/20261217173323.914199-1-luiz.dentz@gmail.com/) | v1->v2->v3->v4->v5 |
| [Bluetooth: MGMT: Expire timed discoverability on suspend](https://lore.kernel.org/linux-bluetooth/20261217173323.914199-2-luiz.dentz@gmail.com/) | v3->v4->v5 |
| [Bluetooth: MGMT: Fix discoverable timeout not disabling Inquiry Scan](https://lore.kernel.org/linux-bluetooth/20261214194039.1187754-2-luiz.dentz@gmail.com/) | v10->v11->v12->v13->v14->v15 |
| [Bluetooth: btintel: Avoid completing an exception dump without payload](https://lore.kernel.org/linux-bluetooth/CAP_gZfKz6hLTsYB2r+32i3FYnRcGL+v12-MnfhHjsokRBvnQRA@mail.gmail.com/) | v2->v3 |
| [Bluetooth: btintel_pcie: Add TOP silent reset](https://lore.kernel.org/linux-bluetooth/20261217204451.1120604-1-luiz.dentz@gmail.com/) | v1->v2->v3->v4->v5 |
| [Bluetooth: btintel_pcie: Centralize reset admission and lifetime](https://lore.kernel.org/linux-bluetooth/20261217173421.918633-2-luiz.dentz@gmail.com/) | v2->v3->v4 |
| [Bluetooth: btintel_pcie: Fix recovery from a failed reset](https://lore.kernel.org/linux-bluetooth/20261214203457.1348942-1-luiz.dentz@gmail.com/) | v14->v15->v16->v17->v18->v19->v20 |

---

## Top Contributors (by message count)

| Contributor | Affiliation | Messages |
|-------------|-------------|----------|
| Luiz Augusto von Dentz | Intel | 262 |
| Leon Romanovsky | Independent | 27 |
| Asbjørn Enge | Independent | 21 |
| Kyle Pepper | Independent | 17 |
| Jishnav Somisetty | Independent | 16 |
| Simon Mikuda | Independent | 15 |
| Zijun Hu | Qualcomm | 13 |
| Chris Lu | MediaTek | 12 |
| Lee Jones | Independent | 11 |
| Weihong Guan | Independent | 8 |

---

## Merged to master (BlueZ & bluetooth-next)

### Applied to bluetooth-next (kernel, via patchwork notifications)

- [Bluetooth: Fix discoverable timeout and broadcast sink QoS](https://lore.kernel.org/linux-bluetooth/179728020490.3649188.13061484628129881246.git-patchwork-notify@kernel.org/)
- [Bluetooth: RFCOMM: do not match listener sessions](https://lore.kernel.org/linux-bluetooth/179735821089.581697.10383034564888508215.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_qca: WCN3950: Drop baudrate change vendor event](https://lore.kernel.org/linux-bluetooth/179735820939.581697.4753948642242027414.git-patchwork-notify@kernel.org/)
- [Bluetooth: lib: Map Connection Failed to be Established to ETIMEDOUT](https://lore.kernel.org/linux-bluetooth/179735820789.581697.6398176048989373039.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_aml: initialize aml_dev_data earlier in probe](https://lore.kernel.org/linux-bluetooth/179735820639.581697.6439617779488777938.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_sync: Check the command support of Read Sync Train Para](https://lore.kernel.org/linux-bluetooth/179735820515.581697.11678729459105680224.git-patchwork-notify@kernel.org/)
- [Bluetooth: Fix discoverable timeout handling](https://lore.kernel.org/linux-bluetooth/179747580515.2077775.2727072935618350723.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel_pcie: Add TOP silent reset](https://lore.kernel.org/linux-bluetooth/179752440823.63488.10500683404101717162.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_sync: Wait for RX submissions on failed open](https://lore.kernel.org/linux-bluetooth/179752440673.63488.5727719476460865625.git-patchwork-notify@kernel.org/)
- [Bluetooth: btintel_pcie: Fix recovery from a failed reset](https://lore.kernel.org/linux-bluetooth/179752440549.63488.6097070870875875866.git-patchwork-notify@kernel.org/)
- [Bluetooth: l2cap: drop empty ECRED continuations](https://lore.kernel.org/linux-bluetooth/179752621048.553725.7461074266656800085.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: keep unrelated replies from waking event waiters](https://lore.kernel.org/linux-bluetooth/179752620898.553725.1988107556513118664.git-patchwork-notify@kernel.org/)
- [Bluetooth: Disable LL Privacy on Intel JfP (8087:0aaa)](https://lore.kernel.org/linux-bluetooth/179752620773.553725.4799703548362066379.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_serdev: fix RX teardown race and init/unwind order](https://lore.kernel.org/linux-bluetooth/179752620628.553725.5317175531743903018.git-patchwork-notify@kernel.org/)
- [Bluetooth: btusb: Set HCI_QUIRK_BROKEN_LL_PRIVACY for ATS2851](https://lore.kernel.org/linux-bluetooth/179761081098.1314114.12876428731736295075.git-patchwork-notify@kernel.org/)
- [Bluetooth: btusb: Don't use LE Coded PHY on Barrot 33fa:0010](https://lore.kernel.org/linux-bluetooth/179761080973.1314114.6702720520006608033.git-patchwork-notify@kernel.org/)

### Applied to BlueZ (via patchwork notifications)

- [SECURITY: Update security policy for recent changes](https://lore.kernel.org/linux-bluetooth/179727001141.3080375.13735456037145133902.git-patchwork-notify@kernel.org/)
- [emulator: Fix RFCOMM data length encoding](https://lore.kernel.org/linux-bluetooth/179727001014.3080375.6184934863953281331.git-patchwork-notify@kernel.org/)
- [client: Report waiting for bluetoothd](https://lore.kernel.org/linux-bluetooth/179727000866.3080375.9661905687467430991.git-patchwork-notify@kernel.org/)
- [Bluetooth management and broadcast sink fixes and tests](https://lore.kernel.org/linux-bluetooth/179727960614.3644642.16881030395806632664.git-patchwork-notify@kernel.org/)
- [Broadcast Sink QoS fixes and tests](https://lore.kernel.org/linux-bluetooth/179727960490.3644642.6777585620922657367.git-patchwork-notify@kernel.org/)
- [Auto-accept pairing of coordinated set members](https://lore.kernel.org/linux-bluetooth/179728380490.3678339.14533490601325542248.git-patchwork-notify@kernel.org/)
- [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/179728501190.3686674.7699039163432404541.git-patchwork-notify@kernel.org/)
- [test: functional: Extend discovery, HoG and LE Audio coverage](https://lore.kernel.org/linux-bluetooth/179753160824.613645.2157270892935620240.git-patchwork-notify@kernel.org/)
- [Fix BlueZ build with HFP-HF support disabled](https://lore.kernel.org/linux-bluetooth/179754240598.717760.3159687753752878892.git-patchwork-notify@kernel.org/)
- [network: Fix leaking the BNEP setup socket](https://lore.kernel.org/linux-bluetooth/179754240474.717760.2942286253204257216.git-patchwork-notify@kernel.org/)
- [test: functional: Cover stereo LC3, broadcast receiver sets, AVRCP and](https://lore.kernel.org/linux-bluetooth/179761260599.1336234.5941269000068615728.git-patchwork-notify@kernel.org/)
- [profiles/audio: Add missing null checks](https://lore.kernel.org/linux-bluetooth/179763001899.1970512.1670442013744558001.git-patchwork-notify@kernel.org/)
- [gatt-database: Fix use-after-free after AcquireNotify](https://lore.kernel.org/linux-bluetooth/179763001749.1970512.6224043341023635377.git-patchwork-notify@kernel.org/)
- [avrcp: Target fixes seen with a car](https://lore.kernel.org/linux-bluetooth/179763001599.1970512.1489803784906279862.git-patchwork-notify@kernel.org/)
- [shared/att: Add bt_att_chan_ref/unref](https://lore.kernel.org/linux-bluetooth/179763001449.1970512.10852140611226167882.git-patchwork-notify@kernel.org/)
- [device: Don't remove storage of merged duplicate](https://lore.kernel.org/linux-bluetooth/179763001296.1970512.13214006761026613602.git-patchwork-notify@kernel.org/)

### Pushed to bluez repositories

- None recorded this week.

---

## Company Focus Areas

### Independent Contributors

- [Bluetooth: Fix L2CAP, SMP, and HCI issues (batch 2)](https://lore.kernel.org/linux-bluetooth/20261217122930.2573814-1-lee@kernel.org/)
- [Add the YourLand CodeBook](https://lore.kernel.org/linux-bluetooth/20261216135757.2179563-1-weihong.guan@gmail.com/)
- [net: check linear skb access and type Bluetooth reads](https://lore.kernel.org/linux-bluetooth/20261218180609.52-1-deepspace185@gmail.com/)
- [avrcp: Cover Art in the target role](https://lore.kernel.org/linux-bluetooth/20261216133826.4013638-1-asbjorn@hanafjedle.net/)

### Intel

- [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261214173255.1070867-1-luiz.dentz@gmail.com/)
- [test: functional: Extend discovery, HoG and LE Audio coverage](https://lore.kernel.org/linux-bluetooth/20261216155413.91596-1-luiz.dentz@gmail.com/)
- [test: functional: Extend discovery, HoG and LE Audio coverage](https://lore.kernel.org/linux-bluetooth/20261215181525.1730655-1-luiz.dentz@gmail.com/)
- [test: functional: Cover stereo LC3, broadcast receiver sets, AVRCP and discovery](https://lore.kernel.org/linux-bluetooth/20261217182033.965384-1-luiz.dentz@gmail.com/)

### Qualcomm

- [Bluetooth: btusb: Fix broken HFP over HCI data path for Intel 8087:0a2a](https://lore.kernel.org/linux-bluetooth/20261215-fix_hfp_0a2a-v1-1-c9462f4592d7@oss.qualcomm.com/)
- [Bluetooth: btusb: Fix broken HFP over HCI data path for Intel controllers](https://lore.kernel.org/linux-bluetooth/20261213-fix_hfp-v2-0-2c796cdbe391@oss.qualcomm.com/)
- [tools/test-runner: Add optional log path to -d and fix --emulator](https://lore.kernel.org/linux-bluetooth/20261214-tr_vs-v3-0-cd5a22a86546@oss.qualcomm.com/)
- [tools/test-runner: Add optional log path to -d and fix --emulator](https://lore.kernel.org/linux-bluetooth/20261217-tr_vs-v4-0-b0d2fa9a6dc7@oss.qualcomm.com/)

### MediaTek

- [Bluetooth: btmtk: Faster firmware download over USB bulk](https://lore.kernel.org/linux-bluetooth/20261218054527.3459451-1-chris.lu@mediatek.com/)
- [Bluetooth: btmtk: Faster firmware download over USB bulk](https://lore.kernel.org/linux-bluetooth/20261219021239.2253-1-chris.lu@mediatek.com/)
- [Bluetooth: btmtk: Move the UHW register helpers up](https://lore.kernel.org/linux-bluetooth/20261216030639.984885-1-chris.lu@mediatek.com/)
- [Bluetooth: btmtk: Move the UHW register helpers up](https://lore.kernel.org/linux-bluetooth/20261216084352.1144819-1-chris.lu@mediatek.com/)

### Collabora

- [client/btpclient: Security Level reporting](https://lore.kernel.org/linux-bluetooth/20261215072849.2932468-1-frederic.danis@collabora.com/)
