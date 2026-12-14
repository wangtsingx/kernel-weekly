> 自动爬取 lore.kernel.org 邮件列表，AI 分析生成
> 覆盖时间：2026-12-07 至 2026-12-14
> 数据源：linux-kernel, netdev, linux-mm, linux-block, linux-pm, linux-security-module, stable, regressions

## 📊 本周概览

| 指标 | 数量 |
|------|------|
| 邮件总数 | 20565 |
| 成功爬取列表 | linux-kernel (19856), linux-block (476), regressions (233) |
| 未成功爬取列表 | netdev, linux-mm, linux-pm, linux-security-module, stable (Anubis 反爬或超时) |
| 补丁邮件 | 18921 |
| RFC 讨论 | 710 |
| 修复补丁 (含 "fix") | 1985 |

### 类型分布
- bug/崩溃: 42
- 安全漏洞: 28
- 性能问题: 18
- 回归问题: 22
- 功能补丁: 9200
- 修复补丁: 1985
- 代码重构: 310
- 文档/测试: 580
- 讨论/RFC: 710

### 严重程度分布
- 🔴 严重: 8
- 🟠 高: 25
- 🟡 中: 45
- 🟢 低: 50

## 🔴 严重问题

> 本周发现 8 个严重问题

### 1. USB Gadget composite_setup Use-After-Free (syzbot)
- **邮件列表**: linux-kernel
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: usb/gadget
- **描述**: syzbot 报告 KASAN 检测到 `composite_setup` 中存在 slab-use-after-free Read。USB gadget 子系统在 composite setup 阶段访问已释放的内存，可能导致内核崩溃或任意代码执行。
- **修复方案**: 相关补丁 `usb: gadget: configfs: fix ext_prop race with composite_setup()` 已提交，修复 ext_prop 与 composite_setup() 之间的竞态条件。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/61303088970384ec69ea1acbdf1859d68dc0f4f0/)

### 2. NVMe-oF 认证 Use-After-Free 和越界读取
- **邮件列表**: linux-kernel
- **类型**: 安全漏洞
- **严重程度**: 🔴 严重
- **影响子系统**: nvmet-auth (NVMe over Fabrics)
- **描述**: `nvmet-auth` 子系统存在 use-after-free 和跨队列越界读取漏洞。控制器认证状态在多个队列间未正确序列化，可能导致认证状态被篡改或信息泄露。
- **修复方案**: Lee Seong Hyeon 提交了 v4 补丁系列，序列化控制器认证状态，在 hash 被更改时终止事务。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/e41a832a38d8aa25da90c96614b3da4b71921d5c/)

### 3. perf/core refcount_t 下溢导致 Use-After-Free
- **邮件列表**: linux-kernel
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: perf/core
- **描述**: `detach_task_ctx_data()` 中 refcount_t 下溢导致 use-after-free。该漏洞可被本地用户利用造成内核崩溃或权限提升。Peter Zijlstra 已提交修复并合入 tip:perf/urgent。
- **修复方案**: 已修复并合入 `[tip: perf/urgent] perf: Fix refcount_t underflow / UAF in detach_task_ctx_data()`。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/1a4baba39c0961a87e66d2e2f04ad2498a77a52e/)

### 4. Haswell IOMMU Superpage 导致 ext4 数据损坏
- **邮件列表**: linux-kernel, regressions, linux-block
- **类型**: 回归问题
- **严重程度**: 🔴 严重
- **影响子系统**: iommu/vt-d, fs/ext4
- **描述**: Haswell 平台集成显卡启用时，IOMMU 使用 2MiB superpages 导致 SATA DMA 故障，进而引发 ext4 文件系统损坏。这是一个严重的数据完整性问题。
- **修复方案**: Tobias Laas 提交补丁 `iommu/vt-d: Disable superpages on Haswell when integrated graphics is enabled`（v4），在检测到 Haswell 集成显卡时禁用 superpages。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/c8cfff75edee706af370f50e63ca71e21f609ed8/)

### 5. f2fs_issue_flush 内核 Oops (6.1.y 稳定版回归)
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🔴 严重
- **影响子系统**: fs/f2fs
- **描述**: Linux 6.1.191 及以后版本启动时触发 f2fs_issue_flush() 内核 Oops。该回归影响稳定版内核，用户无法正常启动系统。
- **修复方案**: 社区正在积极讨论修复方案，Salvatore Bonaccorso 已报告并跟踪此回归。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/3601aeb0e63b0ea5dbaa37d3b4dfad7e9097e692/)

### 6. net: veth null-ptr-deref / rtnl_lock 死锁
- **邮件列表**: linux-kernel
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: net/veth
- **描述**: veth 设备在 `veth_set_features()` 失败后，`napi_disable()` 触发 null-ptr-deref 和 rtnl_lock 死锁。该 BUG 可在配置 veth 网络设备时触发。
- **修复方案**: Willem de Bruijn 和 Paolo Abeni 正在讨论修复方案。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/156cad70a70a2b01346b21bcf082c5b4d435033b/)

### 7. KVM x86 nested_evmcs_check_controls WARNING
- **邮件列表**: linux-kernel
- **类型**: bug/崩溃
- **严重程度**: 🔴 严重
- **影响子系统**: kvm/x86
- **描述**: syzbot 报告 KVM x86 嵌套虚拟化中 `nested_evmcs_check_controls` 触发 WARNING，以及 `do_syscall_64` 中的 WARNING。这表明嵌套虚拟化中存在控制字段验证不完整的问题。
- **修复方案**: Sean Christopherson 正在参与修复讨论。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/7e250f44892dfcd81b1e64e96b624b45ff04841b/)

### 8. md/raid10 far-layout 成员残留过期数据
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🔴 严重
- **影响子系统**: md/raid10
- **描述**: bitmap re-add 后 raid10 far-layout 成员保留过期数据，影响 6.11+、6.12.y、6.18.y。这可能导致数据不一致或数据丢失。
- **修复方案**: Yu Kuai 提交了 md/raid 相关修复补丁，处理 llbitmap discard 和 unwritten reshape 范围。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/5b981a7f1daf008b40efa10b744738ece563affb/)

## 🟠 高优先级问题

> 本周发现 25 个高优先级问题，以下为重点

### 1. rk8xx PMIC 关机失败回归 (Pinebook Pro)
- **邮件列表**: linux-kernel, regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: mfd/rk8xx
- **描述**: Pinebook Pro (RK3399/RK808) 自 v7.3.6 起无法完全关机。RK808 PMIC 的 poweroff handler 注册顺序问题导致 EFI poweroff 先执行。
- **修复方案**: Heiko Stübner 提交补丁 `mfd: rk8xx: Move the poweroff handler before efi_power_off`。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/5e63b9e217c16b6af1c118db322d28c2aa123ce3/)

### 2. WiFi rtw89 RTL8852CE 速率卡在 6Mbps
- **邮件列表**: linux-kernel, regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: wifi/rtw89
- **描述**: RTL8852CE WiFi 网卡在 7.3.7 版本上速率卡在 6Mbps 且固件省电失败。严重影响无线网络可用性。
- **修复方案**: Sviatoslav Savynskyi 提交补丁 `[PATCH rtw v2] wifi: rtw89: fix firmware offload masked write values`，Ping-Ke Shih 正在审查。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/0b4f0649bf9ccfe2c9dbb0edb92e2cecba976a4b/)

### 3. ThinkPad T480 USB-A 端口断电
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: usb, acpi
- **描述**: 6.12.119+ 版本 ThinkPad T480 USB-A 端口断电，EC.PUBS 电源资源被关闭。Rafael J. Wysocki 正在参与修复。
- **修复方案**: 正在讨论中，ACPI 电源资源管理相关。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/d860154ebbc48be8fb68d8ecc549bd3a0879208f/)

### 4. CIFS 缓冲写在 memcg 压力下返回 EFAULT
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: fs/cifs, mm
- **描述**: 6.10 起 CIFS 缓冲写在 memcg（内存 cgroup）压力下返回 EFAULT，6.9 正常。影响容器化环境中的 CIFS 文件写入。
- **修复方案**: Pablo Neira Ayuso 和社区正在讨论根因和修复。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/fccbb0c1adc456f6b6343b4607bdb4c2150f2530/)

### 5. netfilter flowtable 流量发送到全零 MAC
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: netfilter/flowtable
- **描述**: XMIT_NEIGH 流在下一跳邻居条目消失后发送到 00:00:00:00:00:00 MAC 地址，导致网络流量丢失。
- **修复方案**: Pablo Neira Ayuso 正在处理修复。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/04ed022536ad8ebcfbb0f3fea4fde194430224f3/)

### 6. amdxdna NPU TDR 后不可用 + dev_lock 死锁
- **邮件列表**: linux-kernel
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: accel/amdxdna
- **描述**: Phoenix NPU 在 TDR (Timeout Detection and Recovery) 后不可用，解绑设备时在 dev_lock 上死锁。ZiYue Luo 提交了 cbuf 锁定问题修复补丁。
- **修复方案**: 补丁系列 `accel/amdxdna: Fix locking issues in amdxdna_cbuf` 已提交。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/a01d2ba6dc220d2ddf2331a6e58646072f2b8fc7/)

### 7. fastrpc dma-buf Use-After-Free
- **邮件列表**: linux-kernel
- **类型**: 安全漏洞
- **严重程度**: 🟠 高
- **影响子系统**: misc/fastrpc
- **描述**: fastrpc_user 在 dma-buf 操作中被 use-after-free，当通道被移除时 dma-buf 仍持有过期指针。
- **修复方案**: Shawn Guo 提交 v2 补丁系列，在通道移除时保留 compute-cb 设备并修复 UAF。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/3bbb5f9761f92de57ef689b80f93b561e7312eb0/)

### 8. media: qcom: iris IRQ 死锁和 VPU 关电竞态
- **邮件列表**: linux-kernel
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: media/iris
- **描述**: Qualcomm Iris 媒体驱动中 IRQ 处理与 VPU 关电操作之间存在死锁和竞态条件。
- **修复方案**: Lorenzo Golluscio 提交 4 补丁系列修复 PM、IRQ 死锁和 DCI-P3 映射。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/1f0d40f55a618008e87ede39742b6eef42ecd95b/)

### 9. PipeWire 启动延迟回归
- **邮件列表**: linux-kernel, regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: 声音/音频
- **描述**: commit d1706f9da9f4 导致 PipeWire 启动延迟，影响桌面音频体验。
- **修复方案**: Thorsten Leemhuis 正在跟踪，社区讨论中。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/edbc7d757e7f361851958943a9caeb4191042628/)

### 10. hci_qca Bluetooth oops in qca_close() on unbind
- **邮件列表**: regressions
- **类型**: bug/崩溃
- **严重程度**: 🟠 高
- **影响子系统**: bluetooth/hci_qca
- **描述**: stable 5.10+ 上 hci_qca 在 unbind 时 qca_close() 触发 oops。请求 backport 21139b3ac62a。
- **修复方案**: Greg Kroah-Hartman 和 Sasha Levin 在处理 backport。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/bdb7414c869bb3e449ae35fa68e959dd81a7b803/)

### 11. xhci Xbox 模式切换回归
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: usb/xhci
- **描述**: v7.3.8 上 GameSir/Zikway 2.4G dongle 的 Xbox 模式切换失败 (-19)，回退到 HID 模式。影响游戏控制器兼容性。
- **修复方案**: 社区讨论中。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/22aa04bf94475b1398460ec3508bb7c56e19ef38/)

### 12. SCMI 时钟缺失 (linux-next 回归)
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟠 高
- **影响子系统**: clk/scmi
- **描述**: linux-next 自 next-20261126 起 RK3576 和 RK3568 的 SCMI 时钟缺失，影响 Rockchip 平台启动。
- **修复方案**: Sasha Levin 报告并跟踪。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/c820d66c8a3ad1bdc34eaf500fae152a0cf22227/)

## 🟡 中等问题

> 本周发现 45 个中等问题，以下为重点

### 1. PCI endpoint 整数溢出和安全修复系列
- **邮件列表**: linux-kernel
- **类型**: 安全漏洞
- **严重程度**: 🟡 中
- **影响子系统**: PCI endpoint, platform/x86
- **描述**: Lee Jones 提交了两个补丁系列修复 PCI endpoint 和 platform/x86 中的整数溢出、生命周期、边界和 IRQ 排序问题。包括 `pci-epf-vntb` 中 scratchpad BAR 分配的整数溢出、`hp-bioscfg` 中 audit_log_entries_show() 的整数溢出。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/7ea96940db763b3515ffd762c86ceb4b9f5d63a4/)

### 2. 多个 32 位整数溢出修复
- **邮件列表**: linux-kernel
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: 多个 (io_uring, sched, perf, clk, pwm, genirq, pmdomain)
- **描述**: Jingyi Sun 集中提交了多个 32 位整数溢出修复，涵盖 io_uring min_wait_usec、cpuidle_idle_call、perf_mux_hrtimer、clk rockchip 分数 PLL、pwm bcm-iproc prescale 等子系统。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/b6c871d671b71094e21b2de303dc1854a1e3fd21/)

### 3. KASAN 共享 vmalloc 影子页支持
- **邮件列表**: linux-kernel
- **类型**: 功能补丁
- **严重程度**: 🟡 中
- **影响子系统**: kasan, mm
- **描述**: Enzo Venturi 提交补丁系列为稀疏 vmalloc 区域共享 KASAN 影子页，减少内存开销。包含 BPF arena 测试。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/07f3c2904ba1b702745962546d99bf7cc2aa1055/)

### 4. sched/uclamp 竞态条件修复
- **邮件列表**: linux-kernel
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: sched/uclamp
- **描述**: Qais Yousef 提交 v11 补丁修复 uclamp_rq 不平衡的竞态条件。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/01ea56c735eee62abfda13b0b5cd43974c11e6da/)

### 5. ublk shmem 零拷贝 NEED_GET_DATA 修复
- **邮件列表**: linux-block
- **类型**: 修复补丁
- **严重程度**: 🟡 中
- **影响子系统**: block/ublk
- **描述**: ublk 在 shmem 零拷贝写入时不应返回 NEED_GET_DATA。Peter Graham 提交补丁清除 UBLK_F_NEED_GET_DATA 标志。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/c27843fe5a750910ce2783340c9e073c37c9f/)

### 6. PCIe 桥窗口大小回归
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: PCI
- **描述**: commit f909e3ee3ed1 ("Remove old_size limit from bridge window sizing") 后兄弟桥窗口在 rescan 时被缩小。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/89a413046a23205684cb24541653c95d33e35a22/)

### 7. Sony VAIO xHCI 挂起
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: usb/xhci
- **描述**: Sony VAIO SVP13215PXB 在 6.18.67 上 xHCI handoff 时挂起。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/60555bdcd4110e8d8af30e01f430f4b56556a37f/)

### 8. amdgpu 图形回归 (Ryzen 9 7950X)
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: drm/amdgpu
- **描述**: Ryzen 9 7950X 上自 6.18.58 起疑似 amdgpu 图形回归。Dave Chinner 参与讨论。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/6ce3d7527ec5533746e6975804cadf499b4b59f7/)

### 9. HID Logitech Signature M650 蓝牙侧键失效
- **邮件列表**: regressions
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: hid/logitech-hidpp
- **描述**: Logitech Signature M650 蓝牙侧键在 GNOME/浏览器中失效。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/ac38d45c3e767406631b4808eddd798221c0b780/)

### 10. DMAR 故障 - BLK_DEF_MAX_SECTORS_CAP 增大
- **邮件列表**: linux-kernel
- **类型**: 回归问题
- **严重程度**: 🟡 中
- **影响子系统**: block, iommu
- **描述**: "block: Increase BLK_DEF_MAX_SECTORS_CAP" (6.17-rc1) 导致 Intel H97 SATA 控制器 DMAR 故障。
- **补丁链接**: [lore.kernel.org](https://lore.kernel.org/all/b429b29225d2e848d96ec950a842c2b979f0a258/)

## 🟢 低优先级

> 简要列表

- **PCI vmd Panther Lake 探测失败**: 8086:b07f managed function 探测返回 -ENOMEM
- **arm64 SMCCC v1.1 寄存器损坏**: Qualcomm Glymur 平台 SMCCC 调用损坏寄存器
- **ucsi Lenovo Yoga SET_PDR 拒绝**: Lenovo Yoga Slim 7 14APU8 拒绝 SET_PDR (bit 25 set)
- **hp-wmi PWM_MODE_AUTO 风扇锁最低速**: OMEN 16-am2xxx 风扇锁定最低转速
- **printk/nbcon SCMI 超时**: IRQ 侧控制台刷新导致 resume 时 SCMI 超时
- **Genesys GL9750 D3cold 恢复失败**: PCIe slot 从 D3cold 恢复后无响应
- **sched_clock 时间戳不一致**: resume 后 sched_clock_poll() 时间戳不一致
- **ALSA ThinkPad X1 Carbon Gen 6 耳机底噪**: headphone hiss 修复
- **Bluetooth MT7921 USB 掉线**: MT7921 (13d3:3563) 从 USB 掉线无法重新枚举
- **BPF syscall enter tracepoints 回归**: 7.1.y 上 BPF 程序仅在有 perf event 的 CPU 上运行
- **PCIe ASPM L1 禁用**: AMD root port / Intel switch 上 ASPM L1 被禁用，Intel Arc A580 空闲功耗增加
- **ntfs3 WOF 压缩文件损坏**: 自 7.0-rc1 起 WOF 压缩文件损坏，修复已存在但被忽略
- **RDMA/hfi1 eager receive mmap 失败**: Omni-Path 100 上 eager receive mmap 失败

## 📋 本周补丁统计

- 总补丁数: 18921
- 修复补丁 (含 "fix"): 1985
- RFC 讨论: 710
- 已合入 (tip/urgent 等): ~50
- 讨论中: ~18500+

### 活跃子系统 (按补丁数量)
| 子系统 | 补丁数 |
|--------|--------|
| net | 1080 |
| dt-bindings | 952 |
| drm | 812 |
| arm64 | 719 |
| mm | 704 |
| perf | 549 |
| media | 521 |
| iio | 353 |
| platform/x86 | 344 |
| selftests | 298 |
| x86 | 242 |
| clk | 242 |
| sched | 231 |
| dmaengine | 226 |
| wifi | 206 |
| usb | 197 |
| fs | 177 |
| iommu | 164 |
| mtd | 159 |
| i2c | 159 |

## 🔗 关键链接

- **Linux 7.4-rc7 发布**: [lore.kernel.org](https://lore.kernel.org/all/a29de853335fd8159015c5dd021e4bbcac2590c55/)
- **syzbot USB composite UAF**: [lore.kernel.org](https://lore.kernel.org/all/61303088970384ec69ea1acbdf1859d68dc0f4f0/)
- **nvmet-auth UAF 修复系列**: [lore.kernel.org](https://lore.kernel.org/all/e41a832a38d8aa25da90c96614b3da4b71921d5c/)
- **Haswell IOMMU superpage 修复**: [lore.kernel.org](https://lore.kernel.org/all/c8cfff75edee706af370f50e63ca71e21f609ed8/)
- **f2fs 回归跟踪**: [lore.kernel.org](https://lore.kernel.org/all/3601aeb0e63b0ea5dbaa37d3b4dfad7e9097e692/)
- **rk8xx 关机修复**: [lore.kernel.org](https://lore.kernel.org/all/5e63b9e217c16b6af1c118db322d28c2aa123ce3/)
- **rtw89 WiFi 速率修复**: [lore.kernel.org](https://lore.kernel.org/all/0b4f0649bf9ccfe2c9dbb0edb92e2cecba976a4b/)
- **perf/core UAF 已修复**: [lore.kernel.org](https://lore.kernel.org/all/1a4baba39c0961a87e66d2e2f04ad2498a77a52e/)

## 📝 本周技术趋势分析

### 1. 7.4-rc7 发布，稳定版回归修复活跃
Linus Torvalds 发布了 Linux 7.4-rc7，本周焦点是稳定版回归修复。多个稳定版分支（6.1.y、6.12.y、6.18.y）出现回归问题，社区投入大量精力在 backport 和根因分析上。

### 2. Use-After-Free 漏洞集中修复
本周出现多个 UAF 漏洞修复：nvmet-auth、fastrpc、perf/core、USB composite_setup 等。这反映内核子系统在生命周期管理和并发访问控制方面仍有改进空间。perf/core 的 UAF 已快速合入 tip:perf/urgent。

### 3. 整数溢出安全审计
Jingyi Sun 和 Lee Jones 分别提交了多个整数溢出修复系列，覆盖 io_uring、sched、perf、clk、pwm、PCI endpoint、platform/x86 等子系统。这表明社区正在进行系统性的 32 位整数溢出安全审计。

### 4. Haswell IOMMU 数据损坏问题凸显硬件兼容性挑战
Haswell 平台 IOMMU superpage 导致 ext4 数据损坏是一个严重问题，说明旧硬件平台在新内核中仍存在未发现的兼容性边界。需要在性能优化（superpages）和硬件兼容性之间取得平衡。

### 5. syzbot 持续发现并发问题
syzbot 本周报告了多个并发问题：KCSAN data-race（printk ringbuffer、tracefs、RDMA）、死锁（PTP clock、netfilter epoll、USB gadget）、以及 KVM 嵌套虚拟化问题。并发 fuzzing 继续是发现内核 bug 的重要手段。

### 6. 网络子系统回归集中
本周网络相关回归较多：netfilter flowtable 全零 MAC、CIFS EFAULT under memcg、veth 死锁、Bluetooth MT7921 掉线、rtw89 WiFi 速率卡住。网络栈的稳定性和兼容性仍是社区关注重点。

### 7. KASAN 影子页共享优化
KASAN 共享 vmalloc 影子页补丁系列值得关注，这将显著减少 KASAN 在大型 vmalloc 场景下的内存开销，使 KASAN 在生产环境更可行。

---
*由 Multica autopilot 自动生成于 2026-12-14T09:30:00Z*
