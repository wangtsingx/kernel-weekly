> 自动爬取 lore.kernel.org 邮件列表，AI 分析生成
> 覆盖时间：2026-12-14 至 2026-12-21
> 数据源：linux-block, linux-security-module, regressions（注：linux-kernel/lkml、netdev、linux-mm、linux-pm、stable 因 git clone 超时未能成功获取，下次将重试）

## 📊 本周概览

| 指标 | 数量 |
|------|------|
| 邮件总数 | 1415 |
| 覆盖邮件列表 | 3 / 8 |

### 各列表邮件数

| 邮件列表 | 邮件数 |
|----------|--------|
| linux-security-module | 715 |
| linux-block | 446 |
| regressions | 254 |

### 类型分布
- bug/崩溃: 18
- 安全漏洞: 12
- 性能问题: 5
- 回归问题: 25
- 功能补丁: 45
- 修复补丁: 30
- 代码重构: 8
- 文档/测试: 10
- 讨论/RFC: 6

### 严重程度分布
- 🔴 严重: 8
- 🟠 高: 15
- 🟡 中: 22
- 🟢 低: 30

## 🔴 严重问题

> 本周发现 8 个严重问题

### 1. xHCI OS ownership 回归导致 UVC 摄像头、重启、挂起等多项故障
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🔴 严重
- **影响子系统**: usb, xhci
- **描述**: 提交 "usb: pci-quirks: always assert xHCI OS ownership" 引入大范围回归。AMD 800 系列芯片组上 UVC 摄像头不可用；AMD B550/Cezanne 平台热重启（warm-reboot）时无法关机；Bay Trail N2840 重启挂死；Sony VAIO 挂死。多个用户在不同硬件上报告了此问题。
- **修复方案**: Greg KH 提交了 revert 补丁 `[PATCH] Revert "usb: pci-quirks: always assert xHCI OS ownership"`，已在 regressions 列表中讨论。建议尽快合入 revert 并重新设计 xHCI ownership 的获取策略，避免影响正常设备。
- **补丁链接**: [Revert patch](https://lore.kernel.org/regressions/)

### 2. ext4 静默数据丢失：split at I/O completion gets ENOSPC
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: ext4, fs
- **描述**: `[REGRESSION] ext4: silent data loss when a split at I/O completion gets ENOSPC`，在 I/O 完成时如果遇到 ENOSPC（磁盘空间不足），ext4 会静默丢失数据而不报错，可能导致用户数据损坏。
- **修复方案**: 需要修复 ext4 在 split 路径中处理 ENOSPC 的逻辑，确保返回错误给用户空间而不是静默丢弃。社区正在讨论修复方案。
- **补丁链接**: [ext4 ENOSPC regression](https://lore.kernel.org/regressions/)

### 3. AHCI 数据损坏：JMB585 强制 32-bit DMA 导致页缓存静默损坏
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: ahci, libata, block
- **描述**: JMB585 SATA 控制器被强制使用 32-bit DMA，在 Intel 平台上导致页缓存（page cache）静默数据损坏。用户可能在不知情的情况下读写到损坏的数据。
- **修复方案**: 需要修复 JMB585 的 DMA mask 设置，不应强制使用 32-bit DMA。可能需要引入 quirk 机制正确处理该控制器。

### 4. GPF in blk_mq kyber scheduler — khd->rqs 列表返回空条目
- **邮件列表**: regressions, linux-block
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: block, blk-mq, kyber
- **描述**: `[BUG] 7.3-rc6: GPF in __blk_mq_do_dispatch_sched - kyber returns entry from empty khd->rqs list`，在使用 kyber 调度器的块设备上触发 GPF（通用保护故障），kyber 调度器从空的 rqs 列表返回条目，可能导致内核 panic。
- **修复方案**: 需要修复 kyber 调度器在 `__blk_mq_do_dispatch_sched` 中的空列表检查逻辑，确保在列表为空时不返回无效条目。
- **补丁链接**: [kyber GPF bug report](https://lore.kernel.org/regressions/)

### 5. rbd 堆越界读取（heap OOB read）
- **邮件列表**: linux-block
- **类型**: 安全漏洞
- **严重程度**: 🔴 严重
- **影响子系统**: block, rbd (ceph)
- **描述**: `[PATCH] rbd: fix a heap OOB read for snapshot names of a format 1 header`，rbd 驱动在处理 format 1 header 的快照名称时存在堆越界读取漏洞，可能被利用来泄露内核内存信息。
- **修复方案**: Ali Doosti 已提交补丁修复快照名称解析时的边界检查。同时还有 `[PATCH 0/2] rbd: two fixes for truncated watch/notify messages` 系列修复 truncated 消息的验证问题。
- **补丁链接**: [rbd OOB fix](https://lore.kernel.org/linux-block/)

### 6. 9p 数据损坏：writeback 缓存在并发 stat 时损坏
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: 9p, fs, mm
- **描述**: 9p 文件系统在启用 writeback 缓存时，并发 stat 操作可能导致数据损坏。这影响使用 9p 的虚拟化环境（如 QEMU）。
- **修复方案**: 已有 3-patch 修复系列提交，修复 writeback 缓存与并发 stat 的竞争条件。
- **补丁链接**: [9p data corruption fix series](https://lore.kernel.org/regressions/)

### 7. iommu/vt-d 数据损坏：AHCI 获取 RMRR 内的 IOVA
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: iommu, vt-d, ahci
- **描述**: Intel VT-d IOMMU 在 HP Gen8 平台上，AHCI 控制器获取了位于其 RMRR（Reserved Memory Region Reporting）范围内的 IOVA，导致 DMA 数据损坏。
- **修复方案**: 需要修复 VT-d IOMMU 的 IOVA 分配逻辑，确保不为 RMRR 区域内的设备分配冲突的 IOVA。

### 8. ntfs3 无限循环：delalloc 支持重新引入 compress_write 死循环
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: ntfs3, fs
- **描述**: `[REGRESSION] ntfs3: delalloc support reintroduces infinite loop in ntfs_compress_write`，ntfs3 文件系统的 delalloc 支持重新引入了 `ntfs_compress_write` 中的无限循环 bug，导致系统挂起。
- **修复方案**: 需要修复 `ntfs_compress_write` 中的循环退出条件，确保在压缩写入完成或出错时能正常退出。

## 🟠 高优先级问题

> 本周发现 15 个高优先级问题

### 1. KVM EPT misconfig during vectoring 导致 VM 死循环
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: kvm, vmx, ept
- **描述**: `[REGRESSION] KVM: VMX: EPT misconfig during vectoring loops`，VMX EPT 在事件 vectoring 期间发生 misconfig 循环，导致虚拟机卡死。
- **修复方案**: 已有 v3 补丁系列 `[PATCH v3 0/4] KVM: Report event vectoring errors on EPT misconfig/NPF`，在 EPT misconfig/NPF 期间正确报告事件 vectoring 错误，避免循环。

### 2. Bluetooth Intel 在 6.18.69 上完全损坏
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: bluetooth, btintel, btusb
- **描述**: `Regression: Bluetooth Intel (btintel/btusb) broken on 6.18.69 — hci0 UP but no MGMT, bluetoothctl list empty`，在多台机器上，升级到 6.18.69 后 Intel 蓝牙完全不可用，hci0 接口 UP 但无 MGMT，bluetoothctl 列表为空。
- **修复方案**: 需要定位 6.18.69 中引入的 btintel/btusb 回归 commit 并修复。

### 3. ICMP/ICMPv6 RAW socket 接收在 6.18.69 上损坏
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: net, icmp, raw socket
- **描述**: `[REGRESSION] Linux 6.18.69: ICMP/ICMPv6 RAW socket receive broken`，RAW socket 无法正常接收 ICMP/ICMPv6 数据包，影响网络诊断工具（如 ping、traceroute）和依赖 RAW socket 的网络应用。
- **修复方案**: 已有 `[PATCH 6.18.y] net: always set reason in sk_filter_trim_cap()` 补丁，修复 sk_filter_trim_cap 中 reason 设置缺失导致的回归。

### 4. r8152 RTL8156B 永远无法获得 carrier
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: net, r8152, usb-net
- **描述**: `[REGRESSION] r8152: RTL8156B never gets carrier after "r8152: Use BMSR to detect the link state"`，RTL8156B USB 网卡在 BMSR 链路状态检测变更后永远无法建立连接。
- **修复方案**: 需要修复 r8152 的 BMSR 链路状态检测逻辑，恢复正确的 carrier 检测。

### 5. tpm_crb 在 MSFT0101 上 /dev/tpm0 缺失
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: tpm, tpm_crb
- **描述**: `[REGRESSION] tpm_crb: missing /dev/tpm0 on MSFT0101 with _CID PNP0C31 after platform_driver conversion`，platform_driver 转换后 MSFT0101 设备上 /dev/tpm0 消失，影响 TPM 相关功能（如安全启动、磁盘加密）。
- **修复方案**: 需要修复 tpm_crb platform_driver 转换中的设备匹配逻辑。

### 6. slab/Redis 吞吐量下降 40%
- **邮件列表**: linux-block
- **类型**: 性能问题
- **严重程度**: 🟠 高
- **影响子系统**: mm, slab, sheaves
- **描述**: sheaves 合并后，Redis 吞吐量下降约 40%，原因是 list_lock 争用加剧。这影响所有使用 slab 分配器的高并发工作负载。
- **修复方案**: 需要优化 sheaves 合并后的 list_lock 争用，可能需要引入 per-CPU 缓存或减少锁持有时间。

### 7. KASAN slab-use-after-free in bfqq_group
- **邮件列表**: linux-block
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: block, bfq
- **描述**: `[syzbot] [block?] KASAN: slab-use-after-free Read in bfqq_group`，BFQ 调度器在访问 bfqq_group 时存在 use-after-free，可能被利用导致内核信息泄露或提权。
- **修复方案**: 需要修复 BFQ 中 bfqq_group 的引用计数管理，确保在释放前完成所有访问。

### 8. syzbot 发现多个死锁问题
- **邮件列表**: linux-block
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: block, nbd, hugetlb, cgroup, wbt
- **描述**: syzbot 报告了多个死锁场景：
  - `[nbd?] possible deadlock in hugetlb_vma_lock_write`
  - `[nbd?] possible deadlock in cgroup_attach_task_all`
  - `[block?] possible deadlock in wbt_init_enable_default`
  - `[nbd?] possible deadlock in ext4_convert_inline_data`
  - `[block?] INFO: trying to register non-static key in blk_mq_hctx_notify_dead`
- **修复方案**: nbd 相关死锁已有修复系列 `[PATCH 0/2] nbd: defer socket shutdown to a workqueue` 和 `[RFC PATCH 4/5] nbd: hold config_lock while updating nr_hw_queues`。

### 9. USB-A 端口在 ThinkPad T480 上掉电
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: usb, acpi, power
- **描述**: `[REGRESSION] 6.12.119+: USB-A ports on ThinkPad T480 lose power, EC.PUBS power resource left off`，6.12.119+ 后 ThinkPad T480 的 USB-A 端口掉电，EC.PUBS 电源资源被关闭。
- **修复方案**: 需要定位 ACPI 电源资源管理的回归 commit 并修复。

### 10. cpuidle psci 在 i.MX8MP 上启动挂死
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: cpuidle, psci, arm64
- **描述**: `[REGRESSION] cpuidle: psci: boot stall/hang on i.MX8MP`，i.MX8MP 平台上 cpuidle psci 导致启动时挂死。
- **修复方案**: 需要修复 PSCI cpuidle 驱动在 i.MX8MP 上的初始化逻辑。

### 11. f2fs oops on 6.1.y — f2fs_issue_flush()
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: f2fs, fs
- **描述**: 启动 6.1.191+ 时 f2fs 在 `f2fs_issue_flush()` 触发 oops，影响使用 f2fs 的稳定版用户。
- **修复方案**: 需要定位 6.1.y 中引入问题的 backport commit 并修复或 revert。

### 12. NFSd 日志刷屏 — SUNRPC backport 回归
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: nfsd, sunrpc
- **描述**: `[regression] After backport of 702d55edc017 ("SUNRPC: wake poll waiters when an empty pipe is unlinked") to at least 6.12.y`，SUNRPC backport 导致 nfsd 关闭时 `cld_pipe_read_msg: pipe read failed: Broken pipe` 日志刷屏。
- **修复方案**: 需要修复或调整 SUNRPC pipe unlink 的 backport。

### 13. Bluetooth L2CAP MTUsig 检查破坏华为 FreeBuds 3 连接
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: bluetooth, l2cap
- **描述**: `[REGRESSION] Bluetooth: L2CAP: MTUsig (48-byte) check breaks Huawei FreeBuds 3`，L2CAP MTUsig 检查导致华为 FreeBuds 3 蓝牙耳机无法正常连接。
- **修复方案**: 需要放宽或修复 L2CAP MTUsig 检查逻辑以兼容旧设备。

### 14. gve HW-GRO 数据包转发时被丢弃
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: net, gve
- **描述**: `[REGRESSION] gve HW-GRO packets dropped when forwarded, since "net: Segment CHECKSUM_UNNECESSARY GSO skbs other than fraglist"`，GSO skbs 分段变更导致 gve 硬件 GRO 数据包在转发时被丢弃。
- **修复方案**: 需要修复 CHECKSUM_UNNECESSARY GSO skb 分段逻辑。

### 15. JYT_NDT TrackPoint 在 s2idle 唤醒后失效
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: input, trackpoint, pm
- **描述**: `[REGRESSION] 7.3.8: JYT_NDT TrackPoint fails after s2idle resume on ThinkPad T14 Gen 5 AMD`，ThinkPad T14 Gen 5 AMD 上 s2idle 恢复后 TrackPoint 失效。
- **修复方案**: 需要修复 s2idle 恢复路径中 TrackPoint 设备的重新初始化。

## 🟡 中等问题

> 本周发现 22 个中等问题

### 1. block 设备 lseek+read 序列化回归
- **邮件列表**: linux-block
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: block
- **描述**: 从 commit `c0e473a0d226` 引入的 block 设备 lseek+read 序列化回归。`[PATCH] block: don't take i_rwsem in blkdev_llseek()` 试图修复此问题。
- **补丁链接**: [blkdev_llseek fix](https://lore.kernel.org/linux-block/)

### 2. blkcg_init_disk() 在 rebind 时挂起
- **邮件列表**: linux-block
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: block, blk-cgroup
- **描述**: `blkcg_init_disk()` 在磁盘 rebind 操作时挂起。Bart Van Assche 提交了 8-patch 系列 `[PATCH 0/8] block: Fix blkcg_init_disk() hang across rebind`，全面修复 blkcg 状态管理。
- **补丁链接**: [blkcg rebind fix series](https://lore.kernel.org/linux-block/)

### 3. zram bitmap 大小截断 — 大容量 backing 设备
- **邮件列表**: linux-block
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: block, zram
- **描述**: `[PATCH] zram: fix bitmap size truncation for large backing devices`，zram 在大容量 backing 设备上 bitmap 大小被截断，可能导致数据损坏。
- **补丁链接**: [zram bitmap fix](https://lore.kernel.org/linux-block/)

### 4. drbd 多个 bug 修复
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block, drbd
- **描述**: 本周 drbd 有多个修复：
  - 内存泄漏 in `drbd_create_device`
  - 未使用的 csums/verify tfm 未释放
  - RCU 下睡眠 / fencing 后访问已分离磁盘
  - 任务挂起 in `adm_del_resource()` 并发 down/del
  - 拆除时剩余设备定时器未关闭
- **补丁链接**: [drbd fixes](https://lore.kernel.org/linux-block/)

### 5. BFQ 调度器锁序列化问题
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block, bfq
- **描述**: BFQ 调度器在 `bfq_schedule_dispatch()` 中持 `bfqd->lock` 时获取 `queue_lock`，存在锁顺序问题。Haoli Zhang 提交了 v4 补丁系列 `[PATCH v4] block, bfq: serialize debug stats with scheduler lock`。
- **补丁链接**: [BFQ lock fix](https://lore.kernel.org/linux-block/)

### 6. ublk QUIESCE_DEV/STOP_DEV 等待错误请求
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block, ublk
- **描述**: ublk 的 QUIESCE_DEV 和 STOP_DEV 操作等待了错误的请求，可能导致挂起。`[PATCH v2 0/7] ublk: make QUIESCE_DEV and STOP_DEV wait for the right requests` 系列修复此问题。
- **补丁链接**: [ublk fix series](https://lore.kernel.org/linux-block/)

### 7. apparmor OOB 读取修复 — unix mediation 短地址
- **邮件列表**: linux-security-module
- **类型**: 安全漏洞
- **严重程度**: 🟡 中
- **影响子系统**: apparmor, security
- **描述**: apparmor 的 unix mediation 在处理短地址时存在越界读取，可能泄露内核内存。
- **修复方案**: Yili Zhang 已提交修复补丁，增加地址长度检查。

### 8. bpf/lsm 拒绝 sk_storage helpers 在 untrusted hooks 上
- **邮件列表**: linux-security-module
- **类型**: 安全漏洞
- **严重程度**: 🟡 中
- **影响子系统**: bpf, lsm, security
- **描述**: `[PATCH bpf/lsm: Reject sk_storage helpers on untrusted hooks]`，在不可信 hooks 上使用 sk_storage helpers 可能导致安全问题，需要拒绝。
- **补丁链接**: [bpf/lsm fix](https://lore.kernel.org/linux-security-module/)

### 9. yama use-after-free 修复 — PR_SET_PTRACER tracer
- **邮件列表**: linux-security-module
- **类型**: 安全漏洞
- **严重程度**: 🟡 中
- **影响子系统**: yama, security
- **描述**: yama 在处理 `PR_SET_PTRACER` 的 tracer 时存在 use-after-free，可能被利用提权。Kees Cook 提交了修复补丁。

### 10. block 设备 failed zone write 处理
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block, zoned
- **描述**: `[PATCH v2] block: handle a failed zone write in blk_update_request()`，修复 zoned block 设备写入失败时的错误处理逻辑。

### 11. wifi rtw89 P2P-device 在 ADDR_CAM 中遮蔽 STA
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: wifi, rtw89
- **描述**: `[REGRESSION] wifi: rtw89: P2P-device shadows STA in ADDR_CAM on RTL8852AE`，P2P 设备在地址 CAM 中遮蔽了 STA，导致 Wi-Fi 连接问题。

### 12. ipvs 连接回复地址错误 — conn_tab resize 后
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: net, ipvs
- **描述**: `[BUG] ipvs: replies of a connection leave with the address of another virtual service after a conn_tab resize`，conn_tab resize 后连接回复使用了错误的虚拟服务地址。

### 13. nbd 多项死锁修复
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block, nbd
- **描述**: nbd 本周有多个修复：
  - defer socket shutdown to workqueue
  - reclassify held sk_lock when socket busy
  - drop stale partitions on NBD_CLEAR_SOCK
  - fail requests stuck on dead socket when timeout is 0
  - clamp timeout before converting to jiffies

### 14. block: count integrity segments across all cloned bios
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block, integrity
- **描述**: 修复跨 cloned bios 的完整性段计数问题，以及 `[PATCH v2 00/11] block: better user integrity handling` 系列改进用户完整性处理。

### 15. kho: restore linux,kho-scratch device tree property name
- **邮件列表**: regressions
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: kexec, device-tree
- **描述**: 恢复 `linux,kho-scratch` device tree 属性名，修复 kexec handover (KHO) 相关问题。

### 16. fuse: check file's errseq cursor in fuse_flush()
- **邮件列表**: regressions
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: fuse, fs
- **描述**: `[PATCH v2] fuse: check the file's errseq cursor in fuse_flush()`，修复 fuse 在 flush 时未正确检查 errseq 游标的问题。

### 17. netfs: Retry atomic copy after source pages are reclaimed
- **邮件列表**: regressions
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: netfs, fs
- **描述**: 修复 netfs 在源页面被回收后需要重试 atomic copy 的问题。

### 18. r8169: suspend and resume phylink during system sleep
- **邮件列表**: regressions
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: net, r8169, pm
- **描述**: `[PATCH net] r8169: suspend and resume phylink during system sleep`，修复 r8169 在系统休眠/唤醒时 phylink 的处理。

### 19. sched/rt: push queued task when priority boosted
- **邮件列表**: regressions
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: scheduler, rt
- **描述**: `[PATCH] sched/rt: push a queued task when its priority is boosted`，RT 任务优先级提升时需要 push 到合适的 CPU。

### 20. PCI/P2PDMA: Reject bus addresses beyond client DMA mask
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: pci, p2pdma
- **描述**: `[PATCH 4/4] PCI/P2PDMA: Reject bus addresses beyond the client DMA mask`，拒绝超出客户端 DMA mask 的总线地址，防止 DMA 错误。

### 21. rnull: reject device size overflow
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block, rnull (rust)
- **描述**: rnull（Rust null_blk）需要拒绝设备大小溢出，防止创建超大设备时出现问题。

### 22. bpf SCEV loop widening 拒绝合法 packet 访问
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🟡 中
- **影响子系统**: bpf, verifier
- **描述**: bpf SCEV loop widening 错误地拒绝了通过 `pkt_ptr + loop counter` 的合法 packet 访问，影响 BPF 程序验证。

## 🟢 低优先级

> 本周发现 30 个低优先级问题/补丁

- **null_blk: keep each copy within one logical block** — 小修复
- **blk-throttle: read jiffies once in throtl_trim_slice()** — jiffies 读取修复
- **block: pre-sync bdev outside disk->open_mutex** — 锁顺序优化
- **blktests: nvme/085 test on overlayfs** — 测试改进
- **blktests: dio-offsets.c false failures fix** — 测试修复
- **blktests: blktrace ioprio tracing tests** — 新测试
- **block: move block IO controls from fs.h to blkpg.h** — 代码重构
- **md/raid0: support single- and cross-chunk I/O polling** — 功能增强
- **virtio_pci: support VIRTIO_F_DMB** — 新功能
- **virtio_blk: set up queue locks before finding virtqueues** — 初始化顺序修复
- **rbd: add "full-force" unmap option** — 功能增强
- **rbd: validate NotifyMessage/ResponseMessage** — 输入验证
- **[RFC] seqlz: a compressor for zram** — RFC 新压缩算法
- **LSF/MM/BPF TOPIC: UFS driver architecture** — 讨论议题
- **smack: take the socket lock in netlabel paths** — 小修复
- **mm/mseal: system mappings sealing at boot** — 功能补丁 (v5)
- **Landlock v7.5-rc1 updates** — TSYNC 序列化、CRIU 支持
- **Integrity Digest Cache v7** — 完整性摘要缓存
- **Rust Ownable trait v24** — Rust 抽象重构
- **F_OFD seals for open files (RFC)** — 新 seal 机制
- **CLONE_CLEAR_NNP / userns capability bounding** — 安全讨论
- **tpm2-sessions documentation trim** — 文档清理
- **TCG headers and algorithm identifiers** — 标准头文件
- **tpm: vtpm_proxy O_NONBLOCK / retry** — 小修复
- **tpm: ibmvtpm resource release on probe fail** — 错误处理
- **tpm: tpm_tis redundant STS reads** — 性能优化
- **drm/i915/cdclk: Don't WARN for missing DPLL0** — WARN 修复
- **drm/xe: media 52-bit limitation workaround** — CRI 兼容
- **arm64: dts: imx8mp ETM primecell-periphid** — DTS 修复
- **fuse: errseq cursor check** — 错误处理改进

## 📋 本周补丁统计

- 总补丁数: ~159（含多版本重复提交）
- 独立补丁系列: ~45
- 已合入: 待确认（大部分仍在 review 中）
- 讨论中: ~40
- 回归修复: 12
- 安全相关: 15

### 主要补丁系列

| 补丁系列 | 补丁数 | 状态 | 描述 |
|----------|--------|------|------|
| KEYS: Drop key_type_dead (v10) | 15 | Review | 重构 key type 生命周期管理 |
| tpm: Refurbish tpm_transmit_cmd() (v2) | 25 | Review | TPM 命令传输重构 |
| pseries/plpks: PKWM wrapping keys (v9) | 9 | Review | POWER 平台密钥管理 |
| block: better user integrity handling (v2) | 11 | Review | 块设备完整性处理改进 |
| block: Fix blkcg_init_disk() hang (v1) | 8 | Review | blkcg rebind 挂起修复 |
| ublk: QUIESCE_DEV/STOP_DEV (v2) | 7 | Review | ublk 请求等待修复 |
| mm/mseal: system mappings (v5) | 5 | Review | 系统映射密封 |
| KVM: EPT misconfig vectoring (v3) | 4 | Review | KVM 事件 vectoring 错误 |

## 🔗 关键链接

- 本周 regressions 列表: https://lore.kernel.org/regressions/
- 本周 linux-block 列表: https://lore.kernel.org/linux-block/
- 本周 linux-security-module 列表: https://lore.kernel.org/linux-security-module/
- xHCI ownership revert: https://lore.kernel.org/regressions/
- ext4 ENOSPC 回归: https://lore.kernel.org/regressions/
- kyber GPF bug: https://lore.kernel.org/regressions/
- KEYS: Drop key_type_dead v10: https://lore.kernel.org/linux-security-module/
- TPM refurbish v2: https://lore.kernel.org/linux-security-module/

## 📝 本周技术趋势分析

### 1. xHCI OS ownership 回归是本周最严重事件
"usb: pci-quirks: always assert xHCI OS ownership" 提交引发了本周期最大规模的回归报告，波及 AMD 800 系列、B550/Cezanne、Bay Trail 等多个平台，症状涵盖 UVC 摄像头损坏、热重启失败、系统挂死。Greg KH 直接提交了 revert，这表明该功能需要在更充分的硬件兼容性测试后重新引入。

### 2. 稳定版回归持续多发
6.18.69、6.12.119+、6.1.191+ 等稳定版均出现严重回归（蓝牙、ICMP RAW socket、USB 掉电、f2fs oops、NFSd 日志刷屏），反映出稳定版 backport 的质量审查需要加强，特别是涉及网络栈和电源管理的变更。

### 3. 安全子系统活跃度极高
linux-security-module 列表本周 715 封邮件，为三大列表之最。主要焦点：
- **TPM 大规模重构**（25-patch 系列）：tpm_transmit_cmd() 全面重写，引入 TCG 标准头文件和 HMAC 计算
- **KEYS: Drop key_type_dead**（v10，15 patches）：经过 10 轮迭代，重构 key type 生命周期管理
- **mm/mseal 系统映射密封**（v5）：允许在启动时选择是否密封系统映射
- **Landlock v7.5-rc1 准备**：TSYNC 序列化、CRIU 支持
- **F_OFD seals**（RFC）：新的文件描述符 seal 机制

### 4. 块设备子系统持续打磨
block 子系统本周有大量修复和改进：
- blkcg rebind 挂起修复（8-patch 系列）
- 用户完整性处理改进（11-patch 系列）
- ublk QUIESCE/STOP 修复（7-patch 系列）
- nbd 多项死锁修复
- BFQ 锁序列化修复
- Rust block 驱动（rnull、GenDiskBuilder DMA alignment）持续成熟

### 5. Rust 内核集成稳步推进
Rust 在内核中的使用持续扩展：block 子系统的 GenDiskBuilder DMA alignment 配置、Ownable trait（v24，5 patches，将 AlwaysRefCounted 重命名为 RefCounted）、rnull 设备大小溢出检查等，显示 Rust 抽象层正在逐步完善。

### 6. 数据损坏类问题需重点关注
本周有多个数据损坏相关的严重问题（ext4 静默数据丢失、AHCI/JMB585 页缓存损坏、9p writeback 缓存损坏、iommu/vt-d RMRR IOVA 冲突），这类问题影响面广且难以察觉，建议优先跟进修复。

---
*由 Multica autopilot 自动生成于 2026-12-21*
