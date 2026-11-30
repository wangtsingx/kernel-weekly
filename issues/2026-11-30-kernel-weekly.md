> 自动爬取 lore.kernel.org 邮件列表，AI 分析生成
> 覆盖时间：2026-11-23 至 2026-11-30
> 数据源：linux-kernel, netdev, linux-mm, linux-block, linux-pm, linux-security-module, stable, regressions

## 📊 本周概览

| 指标 | 数量 |
|------|------|
| 邮件总数 | 12387 |

### 各邮件列表分布

- stable: 8353
- linux-mm: 2137
- linux-pm: 806
- linux-security-module: 544
- linux-block: 411
- regressions: 136

### 类型分布

- bug/崩溃: 410
- 安全漏洞: 37
- 性能问题: 97
- 回归问题: 49
- 功能补丁: 23
- 修复补丁: 7610
- 代码重构: 3
- 文档/测试: 6
- 讨论/RFC: 135
- 其他: 65

### 严重程度分布

- 🔴 严重: 300
- 🟠 高: 1149
- 🟡 中: 447
- 🟢 低: 6539

## 🔴 严重问题

> 本周发现 5 个严重问题

### 1. mm/vmscan: legacy memcg reclaim deadlock against filesystem freeze
- **邮件列表**: linux-mm
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: mm/vmscan
- **描述**: legacy memcg reclaim 路径中存在与文件系统 freeze 的死锁问题。reclaim 过程中可能持有锁并尝试获取 freeze 保护，而 freeze 路径反向持有锁，形成 AB-BA 死锁。
- **修复方案**: 通过调整锁获取顺序或使用 trylock 机制避免死锁，已提交 [PATCH RESEND] 修复。
- **补丁链接**: [link](https://lore.kernel.org/linux-mm/72f2ef6fc28f98193d5b5e951f25797c5ee6a8e8/)

### 2. keys: crash on big_key read or revoke after a failed update
- **邮件列表**: linux-security-module
- **类型**: 安全漏洞
- **严重程度**: 🔴 严重
- **影响子系统**: keys
- **描述**: big_key 在更新失败后执行 read 或 revoke 操作会触发内核 crash。更新失败后内部状态不一致，后续操作访问已释放或无效的资源。
- **修复方案**: 修复更新失败后的状态清理逻辑，确保 big_key 在失败路径上正确释放资源。已提交 [PATCH v2] 修复。
- **补丁链接**: [link](https://lore.kernel.org/linux-security-module/075ce7b7728a1f82c07f0f7a5f2f5aca976b52cb/)

### 3. mm: list_lru UAF for memory cgroup
- **邮件列表**: linux-mm
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: mm/list_lru
- **描述**: list_lru 在 memory cgroup reparenting 过程中存在 use-after-free，cgroup 销毁后 list_lru 仍引用已释放的 memcg 结构。
- **修复方案**: 确保 reparenting 操作正确同步 list_lru 引用。已提交 [PATCH 6.6.y] 回溯修复。
- **补丁链接**: [link](https://lore.kernel.org/linux-mm/d55cb2ebaf73b5c6bd4c7a63a318a44a98bb1550/)

### 4. mm: PFN leak of CoW PFNMAP mappings to user space
- **邮件列表**: linux-mm
- **类型**: 安全漏洞
- **严重程度**: 🔴 严重
- **影响子系统**: mm
- **描述**: CoW PFNMAP 映射的 PFN 可能泄漏到用户空间，构成信息泄露风险。攻击者可借此获取物理内存布局信息。
- **修复方案**: 修复 CoW 路径中的 PFN 处理逻辑，阻止 PFN 泄漏。已提交 [PATCH 0/2] 修复。
- **补丁链接**: [link](https://lore.kernel.org/linux-mm/84196e880206f90ac28d769560f49709dc5670a1/)

### 5. media: verisilicon: kernel panic due to __initconst misuse
- **邮件列表**: stable
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: media/verisilicon
- **描述**: verisilicon 驱动中 __initconst 被误用于运行时仍需访问的数据，模块加载后访问已释放的 init section 导致 kernel panic。
- **修复方案**: 将误用 __initconst 标记的数据改为常规 const。已提交 [PATCH 6.6.y] 修复。
- **补丁链接**: [link](https://lore.kernel.org/stable/2c7ad022f37155b09589735016f0b0d02fd51bf5/)

## 🟠 高优先级问题

> 本周发现 11 个高优先级问题

### 1. [REGRESSION] 6.1.191+: list_del corruption in hci_chan_del from l2cap_chan_destroy
- **邮件列表**: stable
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: bluetooth
- **描述**: 6.1.191+ 版本中 Bluetooth L2CAP 销毁路径存在 list_del 损坏，导致 hci_chan_del 中链表操作异常。
- **修复方案**: 修复 hci_chan_del 中的链表操作顺序，已提交 [PATCH 6.1] 回溯修复。
- **补丁链接**: [link](https://lore.kernel.org/stable/9c583c358913a1aeefb7535a36228752f025527a/)

### 2. [REGRESSION] 6.12.y: HugeTLB vmemmap restore corrupts LRU links after THP split
- **邮件列表**: stable
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: mm/hugetlb
- **描述**: 6.12.y 内核中 HugeTLB vmemmap 恢复操作在 THP split 后破坏 LRU 链表链接，可能导致内存管理异常。
- **修复方案**: 修正 vmemmap 恢复路径中的 LRU 链表处理。已报告并待修复。
- **补丁链接**: [link](https://lore.kernel.org/stable/c40c86de9d9980457bed28c6863fc08343b03b1d/)

### 3. [REGRESSION] DMAR fault by Intel H97 SATA controller since block: Increase BLK_DEF_MAX_SECTORS_CAP
- **邮件列表**: linux-block
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: block
- **描述**: 6.17-rc1 中增加 BLK_DEF_MAX_SECTORS_CAP 导致 Intel H97 SATA 控制器出现 DMAR fault，IOMMU 检测到非法 DMA 事务。
- **修复方案**: 社区讨论中，可能需要限制默认 max sectors 上限或添加控制器特定的 quirk。
- **补丁链接**: [link](https://lore.kernel.org/linux-block/a645694bf6ede9c3b0e5d1a95e5acd2698b906f9/)

### 4. [BUG] AMD Strix Point USB4: mid-s2idle pciehp hot-add causes D3cold->D0 failure and hard hang
- **邮件列表**: linux-pm
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: pm/s2idle
- **描述**: AMD Strix Point USB4 设备在 s2idle 过程中 pciehp hot-add 触发 D3cold->D0 转换失败，导致系统硬挂起。
- **修复方案**: 可能需要在 s2idle 路径中禁用 hot-add 或修复电源状态转换逻辑。调查中。
- **补丁链接**: [link](https://lore.kernel.org/linux-pm/122d28873c2f9bb0b05dbf20a30ee196ddddd605/)

### 5. [BUG] intel_idle: Arrow Lake-H hard freezes, stopped by max_cstate=1 but not =2
- **邮件列表**: linux-pm
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: pm/intel_idle
- **描述**: Intel Arrow Lake-H 平台使用 intel_idle 时出现硬死锁，max_cstate=1 可规避但 max_cstate=2 不行，说明深层 C-state 存在问题。
- **修复方案**: 可能需要为 Arrow Lake-H 添加 C-state 限制或禁用特定深层 C-state。调查中。
- **补丁链接**: [link](https://lore.kernel.org/linux-pm/9f7c2f111beb0ec0a99445dd01cd261bc1c0a29d/)

### 6. [REGRESSION] rtw89: Bluetooth A2DP link stalls/drops while Wi-Fi is on (v7.2 -> v7.3)
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: wifi/rtw89
- **描述**: v7.3 内核中 rtw89 WiFi 驱动与蓝牙 A2DP 共存时出现音频卡顿/断连，v7.2 不存在此问题。
- **修复方案**: 需 bisect 确定引入回归的提交，可能涉及 WiFi/BT 共存调度逻辑变更。
- **补丁链接**: [link](https://lore.kernel.org/regressions/227b81691c644a03d95fbafc5759b7cbe0aba933/)

### 7. [REGRESSION] platform/x86: hp-wmi: Victus 15-fb0xxx stuck at 400 MHz on battery since 7.3
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: platform/hp-wmi
- **描述**: HP Victus 15-fb0xxx 笔记本在电池模式下 CPU 卡在 400 MHz，7.3 内核引入的回归导致 CPU 频率限制异常。
- **修复方案**: 需检查 hp-wmi 驱动中电源管理相关变更，可能需要调整频率限制逻辑。
- **补丁链接**: [link](https://lore.kernel.org/regressions/f374c9d84f4f147867ceb3377ce5ad63983d7801/)

### 8. [REGRESSION] rtnetlink: RTM_GETLINK race returning device data from wrong netns since v7.2
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: net/rtnetlink
- **描述**: v7.2 起 RTM_GETLINK 请求与 netns move 操作存在竞态，可能返回设备在新 netns 中的数据。同时 RTM_GETLINK 回复可能在更新的 RTM_NEWLINK 之后排队。
- **修复方案**: 在 RTNL 锁保护下完成完整的 rtnl_getlink() 请求处理。已提交 [PATCH net 0/3] 修复。
- **补丁链接**: [link](https://lore.kernel.org/regressions/aff884899d8365269fb7d72a9a3f5f4b8747b10e/)

### 9. [REGRESSION] Commit 16f52863b2ec broke the IOAPIC check in ESXi guests
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: x86/ioapic
- **描述**: 提交 16f52863b2ec 破坏了 ESXi 虚拟机客户机中的 IOAPIC 检查，可能导致中断处理异常。
- **修复方案**: 需修正或回退相关 IOAPIC 检查逻辑。
- **补丁链接**: [link](https://lore.kernel.org/regressions/0ba9682ae9309a40cd6598559f9bb048d238e192/)

### 10. speakup: hang and use-after-free around synth removal
- **邮件列表**: stable
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: speakup
- **描述**: speakup 驱动在 synth 设备移除过程中存在挂起和 use-after-free 问题。
- **修复方案**: 已提交 [PATCH RESEND v3 0/4] 修复 synth 移除路径的锁和引用计数问题。
- **补丁链接**: [link](https://lore.kernel.org/stable/cca25aff8e8b56fc96c6b5a66c5be00458e64643/)

### 11. hugetlbfs: fix deadlock between hole punching and memory failure
- **邮件列表**: linux-mm
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: mm/hugetlb
- **描述**: hugetlbfs hole punching 与 memory failure 处理之间存在死锁。
- **修复方案**: 已提交 [PATCH 06/21] 修复锁顺序。
- **补丁链接**: [link](https://lore.kernel.org/linux-mm/33ed0ea15abdf84fb1cc7090620c0a4d1a99fb2b/)

## 🟡 中等问题

> 本周发现 10 个中等问题（选取重点）

### 1. mm/damon: idle_time overflow and damos_walk() hang
- **邮件列表**: linux-mm
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: mm/damon
- **描述**: DAMON idle_time 存在 32 位溢出，damos_walk() 可能挂起。已提交 3 个修复补丁。

### 2. mm: folio lock deadlock when migrating and splitting folios
- **邮件列表**: linux-mm
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: mm/migrate
- **描述**: folio 迁移和 split 过程中的 folio lock 死锁。已提交 [PATCH v2 0/2] 修复。

### 3. null_blk: device size and zone count overflow
- **邮件列表**: linux-block
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: block/null_blk
- **描述**: null_blk 设备大小和 zone 数量可能溢出 unsigned int。已提交 [PATCH v3] 拒绝溢出值。

### 4. blk-iolatency: stale latency samples when group goes offline
- **邮件列表**: linux-block
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: block/blk-iolatency
- **描述**: group 下线时未清理过期延迟采样。已提交 [PATCH] 修复。

### 5. NTB: ntb_transport: deadlock when cancelling link work
- **邮件列表**: stable
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: ntb
- **描述**: ntb_transport 取消 link work 时存在死锁。已提交 [PATCH v4] 修复。

### 6. syzbot: possible deadlock in rds_tcp_recv_path
- **邮件列表**: linux-block
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: net/rds
- **描述**: RDS TCP 接收路径可能存在死锁。syzbot 报告。

### 7. syzbot: WARNING in scsi_device_dev_release
- **邮件列表**: linux-block
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: scsi
- **描述**: SCSI 设备释放路径存在 WARNING。syzbot 报告。

### 8. syzbot: lock held when returning to user space in blk_mq_freeze_queue
- **邮件列表**: linux-block
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: block/blk-mq
- **描述**: blk_mq_freeze_queue 返回用户空间时仍持有锁。syzbot 报告。

### 9. Lunar Lake: s2idle randomly misses S0ix when PCH xHCI runtime-suspended
- **邮件列表**: linux-pm
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: pm/s2idle
- **描述**: Lunar Lake 平台 xHCI runtime suspend 导致 s2idle 随机无法进入 S0ix，7.3 后恶化。

### 10. ALSA: hda/realtek: mute LED regression on ThinkPad T440/T450
- **邮件列表**: regressions
- **类型**: bug/崩溃/修复
- **严重程度**: 🟡 中
- **影响子系统**: sound/hda
- **描述**: ThinkPad T440/T450 静音 LED 回归。已提交 [PATCH] 修复。

## 🟢 低优先级

> 本周部分低优先级项目：

- slab: fix kernel-doc of kmalloc_flex() on counter overflow
- rust: bug: add warn_once! macro
- PM: EM: Fix netlink performance-domain dump pagination
- tools/power turbostat: Fix average format for CPU/core perf counters
- selftests/damon/sysfs_memcg_path_leak: use common check_dependencies()
- ntb: ntb_tool: accept hexadecimal addresses in peer_mw_trans again

## 📋 本周补丁统计

- 总补丁数（非回复邮件）: 8435
- stable 回溯补丁: 6621

### stable 版本补丁分布

| 内核版本 | 补丁数 |
|----------|--------|
| 6.18 | 1125 |
| 7.3 | 1059 |
| 6.12 | 968 |
| 5.15 | 454 |
| 5.10 | 395 |
| 6.1 | 135 |
| 6.6 | 135 |
| 7.1 | 9 |

## 🔗 关键链接

- [linux-mm 列表](https://lore.kernel.org/linux-mm/)
- [linux-block 列表](https://lore.kernel.org/linux-block/)
- [linux-pm 列表](https://lore.kernel.org/linux-pm/)
- [linux-security-module 列表](https://lore.kernel.org/linux-security-module/)
- [stable 列表](https://lore.kernel.org/stable/)
- [regressions 列表](https://lore.kernel.org/regressions/)

### 本周重点线程

- [DMAR fault regression 讨论（Intel H97 SATA）](https://lore.kernel.org/linux-block/a645694bf6ede9c3b0e5d1a95e5acd2698b906f9/)
- [MM vmscan deadlock 修复](https://lore.kernel.org/linux-mm/72f2ef6fc28f98193d5b5e951f25797c5ee6a8e8/)
- [keys crash 修复](https://lore.kernel.org/linux-security-module/075ce7b7728a1f82c07f0f7a5f2f5aca976b52cb/)
- [Bluetooth L2CAP list_del corruption 回归](https://lore.kernel.org/stable/9c583c358913a1aeefb7535a36228752f025527a/)
- [rtnetlink RTM_GETLINK 竞态修复](https://lore.kernel.org/regressions/aff884899d8365269fb7d72a9a3f5f4b8747b10e/)

## 📝 本周技术趋势分析

本周内核社区活动非常活跃，共抓取 **12387** 封邮件。以下是主要技术趋势：

1. **内存管理（mm）持续为热点**：本周 linux-mm 列表收到 2137 封邮件，远超其他子系统。David Hildenbrand 提交了多个重要修复，包括 hugetlbfs 死锁、folio 迁移死锁、PFN 泄漏等。DAMON 子系统也有多个溢出和挂起修复。

2. **stable 内核大规模回溯**：Greg Kroah-Hartman 和 Sasha Levin 本周推送了大量 stable 补丁，覆盖 5.10 至 7.3 多个版本，其中 6.18（1125 补丁）和 7.3（1059 补丁）数量最多，反映新版本稳定化工作密集。

3. **回归问题集中爆发**：regressions 列表本周收到 136 封邮件，多个回归涉及 v7.2/v7.3 版本。 notable 回归包括：Intel H97 SATA DMAR fault、rtw89 BT/WiFi 共存、hp-wmi CPU 频率锁定、rtnetlink 竞态等。

4. **电源管理问题突出**：AMD Strix Point USB4 s2idle 硬挂起、Intel Arrow Lake-H 深层 C-state 死锁、Lunar Lake S0ix 随机失败等多个平台特定电源管理问题被报告，反映新一代硬件在 Linux 电源管理支持上仍有不足。

5. **安全相关修复**：keys 子系统 big_key crash 修复、CoW PFNMAP PFN 泄漏修复、LSM（Linux Security Module）相关 RFC 讨论（包括 userland LSM hooks 和 Kernel Assurance Plane 设计）值得关注。

6. **syzbot 持续发现新问题**：syzbot 本周报告了 ocfs2_evict_inode 死锁、rds_tcp_recv_path 死锁、scsi_device_dev_release WARNING 等多个问题，持续为内核稳定性提供 fuzzing 支持。

---
*由 Multica autopilot 自动生成于 2026-11-30*