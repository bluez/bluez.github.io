---
title: "linux-bluetooth Weekly Report - Week 50"
date: 2026-12-13
summary: "Total messages: 941 (766 human, 175 CI/bot)"
draft: false
---

**Total messages: 941 (766 human, 175 CI/bot)**

Note: Of the 941 messages, 766 are human-generated, 175 are CI/bot (bluez.test.bot: 132, patchwork-bot+bluetooth: 32, bugzilla-daemon: 4, syzbot: 2, kernel test robot: 2, patchwork-bot+netdevbpf: 2, Sasha Levin: 1).

---

## Summary
During week 50 (7 - 13 December 2026) the linux-bluetooth mailing list carried 941 messages, 766 from contributors and 175 from CI and bots. There were 200 human-initiated threads: 110 kernel patch series, 74 BlueZ userspace series and 16 discussions or reports. 32 patches were applied via patchwork and 0 commits were pushed to bluez repositories. The most active contributor was Luiz Augusto von Dentz (Intel) with 233 messages. 27 series went through more than one revision during the week.

---

## Key Patch Series & Discussions

### Kernel Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [Bluetooth: Fix 10 critical and high bugs across 6lowpan and HCI drivers](https://lore.kernel.org/linux-bluetooth/20261207154915.2417-1-lee@kernel.org/) | Lee Jones | Independent | 10 | Initial version |
| [Bluetooth: Fix 8 critical and high bugs across 6lowpan and HCI drivers](https://lore.kernel.org/linux-bluetooth/20261208115641.3436920-1-lee@kernel.org/) | Lee Jones | Independent | 8 | Version 2 |
| [Bluetooth: Fix L2CAP, SMP, and HCI issues (batch 2)](https://lore.kernel.org/linux-bluetooth/20261211145535.4008466-1-lee@kernel.org/) | Lee Jones | Independent | 9 | Initial version |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261207141011.388219-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 3 |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261208131301.362874-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 7 | Version 4 |
| [Bluetooth: hci_bcm4377: resume after ACPI S3 and ASPM](https://lore.kernel.org/linux-bluetooth/20261208114537.148960-1-dev@deq.rocks/) | Andre Eikmeyer | Independent | 3 | Version 4 |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209090310.174832-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 5 |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209114119.418767-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 6 |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209125557.602048-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 7 |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209135847.692804-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 6 | Version 8 |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261211092645.139008-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 5 | Version 20 |
| [Bluetooth: Add a default CE length for LE connection parameters](https://lore.kernel.org/linux-bluetooth/20261210-le-conn-ce-len-v2-1-a15b9d02a44d@gmail.com/) | Andrea Mastellone | Independent | 1 | Version 2 |

### BlueZ Userspace Patches

| Topic | From | Affiliation | Patches | Status/Notes |
|-------|------|-------------|---------|--------------|
| [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261210165003.3579200-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 39 | Version 2 |
| [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261210211148.3821870-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 39 | Version 3 |
| [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261211161743.4125097-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 39 | Version 4 |
| [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261209205037.3312681-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | Intel | 17 | Initial version |
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209090449.175073-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 14 | Version 6 |
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209114157.419428-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 14 | Version 7 |
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209125631.602766-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 14 | Version 8 |
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261208131421.363040-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 13 | Version 5 |
| [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261207141331.389383-1-rolandschober1968@gmail.com/) | Roland Schober | Independent | 12 | Version 4 |
| [AVRCP browsing fixes](https://lore.kernel.org/linux-bluetooth/20261210103224.491173-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 10 | Version 5 |
| [Fix GATT over BR/EDR](https://lore.kernel.org/linux-bluetooth/20261208132804.1892773-1-simon.mikuda@streamunlimited.com/) | Simon Mikuda | Independent | 9 | Version 4 |
| [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261207162326.1412997-1-frederic.danis@collabora.com/) | Frédéric Danis | Collabora | 7 | Version 9 |

### Discussions & Bug Reports

| Topic | From | Notes |
|-------|------|-------|
| [[GIT PULL] bluetooth 2026-12-07](https://lore.kernel.org/linux-bluetooth/20261207195347.2245531-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | 6 messages |
| [[GIT PULL] bluetooth-next 2026-12-09](https://lore.kernel.org/linux-bluetooth/20261209172216.3169356-1-luiz.dentz@gmail.com/) | Luiz Augusto von Dentz | 6 messages |
| [[REGRESSION] stable 5.10+: hci_qca oops in qca_close() on unbind; please backpor...](https://lore.kernel.org/linux-bluetooth/G3Xw3NyPAgmXZsDjQH4tU2uS8QdQspfzFZ7_gCKdCbvxt2UOiN87itpBBIrEBVvbcCqNSAy5pguTtfkeVdjuQUXKO8t46Xq3bloTNrM2fqI=@a7snv.com/) | Yun Wang | 3 messages |
| [SECURITY: Update security policy for recent changes](https://lore.kernel.org/linux-bluetooth/20261211085830.38120-1-hadess@hadess.net/) | Bastien Nocera | 2 messages |
| [About your AWS account (suspension 12 December)‌‌](https://lore.kernel.org/linux-bluetooth/010001a25a49c5c7-f571bffd-6288-44a1-abd5-237f8193732e-000000@email.amazonses.com/) | Customer Billing | 1 message |
| [Intel 8265 (8087:0a2b) also affected by 3efdadae3a25 (Transport_Unit_Size = 0)](https://lore.kernel.org/linux-bluetooth/8ae088be-b298-4f6a-8919-ccf81ffe06aa@t-online.de/) | kessmeier | 1 message |
| [LE HID device cannot reconnect during discovery (directed advertising dropped, s...](https://lore.kernel.org/linux-bluetooth/CAPpGUCoeAbaCa3MULR6c2hiHPYL0e_j5mSbtKB83ZWTxDqJ5xg@mail.gmail.com/) | Shaya Klechevsky | 1 message |
| [LE-only discovery blocks reconnection of bonded LE HID device using directed adv...](https://lore.kernel.org/linux-bluetooth/5de6eb01-c234-4d26-bbe2-fe2b4b50ed8b@noblesound.at/) | Peter Lemken | 1 message |

---

## Series Revised This Week

| Topic | Revisions |
|-------|-----------|
| [Auto-accept pairing of coordinated set members](https://lore.kernel.org/linux-bluetooth/20261211163922.4146035-1-luiz.dentz@gmail.com/) | v1->v2 |
| [Bluetooth: 6lowpan: Ensure dispatch byte is linear in recv_pkt()](https://lore.kernel.org/linux-bluetooth/20261208115641.3436920-2-lee@kernel.org/) | v1->v2 |
| [Bluetooth: Fix discoverable timeout and broadcast sink QoS](https://lore.kernel.org/linux-bluetooth/20261211190413.7250-1-luiz.dentz@gmail.com/) | v2->v3->v4->v5->v6->v7->v9 |
| [Bluetooth: MGMT: Fix discoverable timeout not disabling Inquiry Scan](https://lore.kernel.org/linux-bluetooth/20261211190413.7250-2-luiz.dentz@gmail.com/) | v1->v2->v3->v4->v5->v6->v7->v9 |
| [Bluetooth: Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261211092645.139008-1-rolandschober1968@gmail.com/) | v3->v4->v5->v6->v7->v8->v9->v10->v11->v12->v13->v14->v15->v16->v17->v18->v19->v20 |
| [Bluetooth: RFCOMM: release session socket outside lock](https://lore.kernel.org/linux-bluetooth/179699506306.37408.698730296113658077@gmail.com/) | v1->v2->v3 |
| [Bluetooth: btintel: Add TOP silent reset hooks](https://lore.kernel.org/linux-bluetooth/20261210194453.3777417-1-luiz.dentz@gmail.com/) | v8->v9->v10 |
| [Bluetooth: btintel_pcie: Fix recovery from a failed reset](https://lore.kernel.org/linux-bluetooth/20261211202238.46312-1-luiz.dentz@gmail.com/) | v11->v12->v13 |
| [Bluetooth: btrtl: Add firmware format v3 support](https://lore.kernel.org/linux-bluetooth/20261209094715.3018258-2-hildawu@realtek.com/) | v12->v13 |
| [Bluetooth: btrtl: Add firmware format v3 support and RTL8922D](https://lore.kernel.org/linux-bluetooth/20261209094715.3018258-1-hildawu@realtek.com/) | v12->v13 |
| [Bluetooth: btusb: Fix RTL8723DE warm reboot](https://lore.kernel.org/linux-bluetooth/20261213210926.10751-1-shindeswapnil028@gmail.com/) | v4->v5->v6 |
| [Bluetooth: hci: Add Periodic Advertising with Responses definitions](https://lore.kernel.org/linux-bluetooth/20261211092645.139008-2-rolandschober1968@gmail.com/) | v3->v4->v5->v6->v7->v8->v9->v10->v11->v12->v13->v14->v15->v16->v17->v18->v19->v20 |

---

## Top Contributors (by message count)

| Contributor | Affiliation | Messages |
|-------------|-------------|----------|
| Luiz Augusto von Dentz | Intel | 233 |
| Roland Schober | Independent | 189 |
| Simon Mikuda | Independent | 35 |
| Lee Jones | Independent | 31 |
| Leon Romanovsky | Independent | 21 |
| Frédéric Danis | Collabora | 15 |
| Kyle Pepper | Independent | 15 |
| Andrea Mastellone | Independent | 13 |
| Loic Poulain | Qualcomm | 10 |
| Andrey Kolesnik | Independent | 10 |

---

## Merged to master (BlueZ & bluetooth-next)

### Applied to bluetooth-next (kernel, via patchwork notifications)

- [Bluetooth: SCO: avoid deadlock in sco_conn_free()](https://lore.kernel.org/linux-bluetooth/179667901064.271656.12198766588108712883.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_event: Ignore BR/EDR-only events for non-ACL links](https://lore.kernel.org/linux-bluetooth/179667900914.271656.12708440541827731836.git-patchwork-notify@kernel.org/)
- [Bluetooth: btusb: use dev_kfree_skb_any() for deferred TX URBs](https://lore.kernel.org/linux-bluetooth/179667900764.271656.10466163023371668185.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_conn: fix use-after-free in le_conn_timeout()](https://lore.kernel.org/linux-bluetooth/179667900641.271656.369411717594819800.git-patchwork-notify@kernel.org/)
- [Bluetooth: btusb: Do not set BROKEN_ENHANCED_SETUP_SYNC_CONN for newer](https://lore.kernel.org/linux-bluetooth/179667960415.279437.14996083203531912724.git-patchwork-notify@kernel.org/)
- [Bluetooth: hci_bcm: fix NULL pointer dereference in bcm_set_baudrate()](https://lore.kernel.org/linux-bluetooth/179674921614.1324336.336789190830703947.git-patchwork-notify@kernel.org/)
- [Bluetooth: L2CAP: Accept LE Flow Control Credit with identifier 0](https://lore.kernel.org/linux-bluetooth/179674921464.1324336.8354763424044160968.git-patchwork-notify@kernel.org/)
- [Bluetooth: L2CAP: keep queued frame and ERTM state consistent](https://lore.kernel.org/linux-bluetooth/179674921314.1324336.1460321304150019782.git-patchwork-notify@kernel.org/)
- [Bluetooth: L2CAP: Fix remote removal of fixed channels](https://lore.kernel.org/linux-bluetooth/179674921165.1324336.17102012248807928426.git-patchwork-notify@kernel.org/)
- [Bluetooth: Fix 8 critical and high bugs across 6lowpan and HCI drivers](https://lore.kernel.org/linux-bluetooth/179674921015.1324336.17741084905133939596.git-patchwork-notify@kernel.org/)
- [Bluetooth: Fix 10 critical and high bugs across 6lowpan and HCI driver](https://lore.kernel.org/linux-bluetooth/179674920864.1324336.17625329788436070135.git-patchwork-notify@kernel.org/)
- [Bluetooth: L2CAP: Fix LE credits resuming channels pending security](https://lore.kernel.org/linux-bluetooth/179676840640.1486307.15604875502603848858.git-patchwork-notify@kernel.org/)

### Applied to BlueZ (via patchwork notifications)

- [6lowpan: don't take RTNL in the short_addr debugfs getter](https://lore.kernel.org/linux-bluetooth/179667901214.271656.5243092551303320580.git-patchwork-notify@kernel.org/)
- [l2cap-tester: Add tests for changing LE security with SMP pending](https://lore.kernel.org/linux-bluetooth/179676841340.1486307.6308000801626383093.git-patchwork-notify@kernel.org/)
- [device: Add btd_device_get_conn_params](https://lore.kernel.org/linux-bluetooth/179676841189.1486307.2169892325890043742.git-patchwork-notify@kernel.org/)
- [doc/ci.config: Enable CONFIG_BT_INTEL_PCIE](https://lore.kernel.org/linux-bluetooth/179676841041.1486307.3573691351343929213.git-patchwork-notify@kernel.org/)
- [device: Don't rewrite unchanged cache on removal](https://lore.kernel.org/linux-bluetooth/179683502239.2493506.14871734018814354775.git-patchwork-notify@kernel.org/)
- [obexd: Add "IM" filter type](https://lore.kernel.org/linux-bluetooth/179683502089.2493506.18347654120598095387.git-patchwork-notify@kernel.org/)
- [device: Set Address Resolution on bonded devices](https://lore.kernel.org/linux-bluetooth/179683501965.2493506.5357988967261974620.git-patchwork-notify@kernel.org/)
- [Fix CIS handling when disabling a shared CIS](https://lore.kernel.org/linux-bluetooth/179683501815.2493506.9304571673803460030.git-patchwork-notify@kernel.org/)
- [adapter: Record the flags a Set Device Flags request sent](https://lore.kernel.org/linux-bluetooth/179683501664.2493506.11525742885254197599.git-patchwork-notify@kernel.org/)
- [audio: Fix A2DP service stuck connecting after Open collision](https://lore.kernel.org/linux-bluetooth/179683501514.2493506.12449332124919739138.git-patchwork-notify@kernel.org/)
- [l2test: Several ECFC channels and sends on demand](https://lore.kernel.org/linux-bluetooth/179683501364.2493506.5831942439657177424.git-patchwork-notify@kernel.org/)
- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/179683501215.2493506.14226066949337131544.git-patchwork-notify@kernel.org/)
- [gobex: Fix unicode header length for non-BMP chars](https://lore.kernel.org/linux-bluetooth/179683501064.2493506.12028162255123761801.git-patchwork-notify@kernel.org/)
- [gobex: Fix utf16 leak in g_obex_header_encode](https://lore.kernel.org/linux-bluetooth/179683500941.2493506.15097472268541363664.git-patchwork-notify@kernel.org/)
- [iso-tester: Accept ETIMEDOUT for Connection Failed to be Established](https://lore.kernel.org/linux-bluetooth/179700721739.797133.340667684418239892.git-patchwork-notify@kernel.org/)
- [device: Fix att_connect_cb error on ECONNABORTED](https://lore.kernel.org/linux-bluetooth/179700721589.797133.1839158874484872342.git-patchwork-notify@kernel.org/)
- [asha: Unregister endpoint when removing device](https://lore.kernel.org/linux-bluetooth/179700721439.797133.10107989739654641974.git-patchwork-notify@kernel.org/)
- [mgmt-tester: Test a lone advertising instance 2](https://lore.kernel.org/linux-bluetooth/179700721289.797133.14380653394994533554.git-patchwork-notify@kernel.org/)
- [shared/ad: Return NULL instead of false in bt_ad_has_data](https://lore.kernel.org/linux-bluetooth/179700721139.797133.7862294266658409270.git-patchwork-notify@kernel.org/)
- [shared/att: Confirm indications without a registered handler](https://lore.kernel.org/linux-bluetooth/179700720989.797133.11073365969139560148.git-patchwork-notify@kernel.org/)

### Pushed to bluez repositories

- None recorded this week.

---

## Company Focus Areas

### Independent Contributors

- [Bluetooth: Fix 10 critical and high bugs across 6lowpan and HCI drivers](https://lore.kernel.org/linux-bluetooth/20261207154915.2417-1-lee@kernel.org/)
- [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209090449.175073-1-rolandschober1968@gmail.com/)
- [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209114157.419428-1-rolandschober1968@gmail.com/)
- [Periodic advertising and PAwR over MGMT](https://lore.kernel.org/linux-bluetooth/20261209125631.602766-1-rolandschober1968@gmail.com/)

### Intel

- [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261210165003.3579200-1-luiz.dentz@gmail.com/)
- [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261210211148.3821870-1-luiz.dentz@gmail.com/)
- [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261211161743.4125097-1-luiz.dentz@gmail.com/)
- [test: functional: Add GAP, OPP, HoG and LE Audio tests](https://lore.kernel.org/linux-bluetooth/20261209205037.3312681-1-luiz.dentz@gmail.com/)

### Qualcomm

- [Bluetooth: btusb: Fix broken HFP over HCI data path for Intel controllers](https://lore.kernel.org/linux-bluetooth/20261210-fix_hfp-v1-0-b1abf827d314@oss.qualcomm.com/)
- [Bluetooth: HFP broken on two Intel btusb controllers](https://lore.kernel.org/linux-bluetooth/d571fe16-cc17-408d-aba0-c3be3bbb6588@oss.qualcomm.com/)
- [Support for block device NVMEM providers](https://lore.kernel.org/linux-bluetooth/20261207-block-as-nvmem-v15-0-3beab20f0f95@oss.qualcomm.com/)
- [Support for block device NVMEM providers](https://lore.kernel.org/linux-bluetooth/20261209-block-as-nvmem-v16-0-da95d4f75e18@oss.qualcomm.com/)

### Collabora

- [monitor: Add an OBEX protocol decoder to btmon](https://lore.kernel.org/linux-bluetooth/20261207162326.1412997-1-frederic.danis@collabora.com/)
- [client/btpclient: Security Level reporting](https://lore.kernel.org/linux-bluetooth/20261210093036.2403214-1-frederic.danis@collabora.com/)

### MediaTek

- [Bluetooth: btusb: Add USB ID 0e8d:e028 for MediaTek MT7928](https://lore.kernel.org/linux-bluetooth/20261207020345.22917-1-chris.lu@mediatek.com/)
- [mediatek MT7921: update bluetooth firmware to 20261207091133](https://lore.kernel.org/linux-bluetooth/20261211084034.6206-1-chris.lu@mediatek.com/)

### Google

- [shared/ad: Return NULL instead of false in bt_ad_has_data](https://lore.kernel.org/linux-bluetooth/20261209024525.3378545-1-apusaka@google.com/)

### Red Hat

- [SECURITY: Update security policy for recent changes](https://lore.kernel.org/linux-bluetooth/20261211085830.38120-1-hadess@hadess.net/)
