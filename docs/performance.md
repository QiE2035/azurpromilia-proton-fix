# 《蓝色星原：旅谣》Linux 掉帧诊断报告

| 项目 | 内容 |
|---|---|
| 对象 | AzurPromilia CN 客户端（Unity 2022.3.62f3 + D3D11→DXVK），dwproton-11.0-17 |
| 平台 | CachyOS / KDE Wayland / 内核 7.3.6-1-cachyos-bore-lto |
| 硬件 | Ryzen 5 5600H（6C/12T）、RTX 3050 Laptop 4 GB、23 GiB RAM |
| 症状起点 | 全程 25–30 fps，帧时间 40 ms 且极稳定（不是"卡顿"，是固定开销） |
| 对照 | 同一份游戏文件在 Windows 下同画质约 60 fps |
| 修复后 | 大世界 30 → **≈50 fps**（瓶颈从 CPU 换成 GPU） |
| 报告日期 | 2026-11-29 |

> **关键词 / Keywords**：Azur Promilia 掉帧 · 蓝色星原 帧率低 · Linux 帧率只有 Windows 一半 ·
> Proton/Wine 单线程瓶颈 · 内核态占比高 · SIGSYS · Syscall User Dispatch ·
> clocksource HPET · `tsc=reliable` · CachyOS 游戏性能 · `mitigations=off` ·
> hpet clocksource gaming · Wine syscall overhead · CPU mitigation overhead ·
> 透明大页掉帧 · `transparent_hugepage=always` · `do_huge_pmd_wp_page` · THP 写时复制 ·
> `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS` · 缺页风暴 · page fault storm · hugepage CoW ·
> IPC 低 · dTLB miss · Unity 2022 · DXVK
>
> **适用**：任何"同一份游戏 Windows 60 fps、Linux 只有一半，且 GPU 明显没吃满"的场景。
> 两个根因都与本游戏无关，是本机内核配置与 Wine 生态的通用问题。

---

## 0. 一句话结论

掉帧不是显卡、驱动、温度或 DXVK 翻译造成的，而是**三处"内核在替代码兜底"的固定开销叠加**：

1. **计时源退化为 HPET** —— 内核没有启用 TSC，游戏每帧调用 `QueryPerformanceCounter` 全都变成系统调用去读 HPET。
2. **CPU 侧信道缓解 + Wine 的 Syscall User Dispatch** —— 每次内核返回用户态都要额外处理，而 Wine 让这条路径每帧走几百次。
3. **透明大页被编译成 `always`** —— 每次缺页都塞 2 MB 巨页，堆碎片化再加上 JIT 的 W^X，让内核每帧做上百次巨页写时复制。

三处修完后：新手村静止 60 fps、跑动 45–55 fps；大世界从 30 fps 回到 **≈50 fps**，此时主线程不再占满，瓶颈变成 GPU。
其中第 1 项是**这台机器的配置缺陷**（`tsc=reliable` 后恢复），第 2 项是**CachyOS/Wine 当前生态的普遍开销**（`mitigations=off` 绕开），第 3 项是**发行版内核的编译默认值和这个场景不匹配**（改 `transparent_hugepage=madvise` 即可，无需重编内核）。

---

## 1. 症状与量化基线

### 1.1 MangoHud 实测（2026-11-26 22:57，110 秒 / 2735 帧）

| 指标 | 数值 |
|---|---|
| 平均 FPS | **24.9** |
| 平均帧时间 | **40.1 ms** |
| 0.1% / 1% Min FPS | 16.0 / 19.8 |
| 97% 分位 FPS | 28.2 |
| 帧时间分布 | **93.1% 的帧落在 34–45 ms**，6.5% 在 45–70 ms |
| 最短帧 | **30.9 ms（110 秒内没有一帧快于 30.9 ms）** |
| GPU 负载 / 温度 | **39.7%** / 62 °C |
| CPU 负载 / 温度 | 48.1% / 62 °C |
| VRAM | 3.3 GB / 4 GB |

关键读法：**帧时间几乎不波动**。这不是"掉帧"，是一台卡在 25 fps 的机器——GPU 每帧只忙 16 ms（39.7% × 40 ms），剩下的 24 ms 全在主线程上等。

### 1.2 Windows 对照（同一份文件，WinBtrfs 直读 `D:\@home\<user>\games\AzurPromilia`）

从游戏自身日志的 `frame=` 计数器反推的逐秒帧率：

| 会话 | 时长 | 中位 FPS | p10 | 备注 |
|---|---|---|---|---|
| 22:18–22:33 | 843 s | **59.3** | 52.0 | 76% 的秒在 58–62 |
| 20:59–22:18 | 4639 s | 54.4 | 42.0 | 前 21 分钟 38–46，之后爬升 |
| 19:27–20:18 | 2970 s | 49.0 | 38.1 | |
| 18:35–19:25 | 2905 s | 53.1 | 42.2 | |
| 20:18–20:35 | 952 s | 41.9 | 37.0 | 用户说明：这几段是他**主动调高画质把 GPU 打满** |

即：Windows 在 GPU 打满时是"真的 60 fps"；Linux 在 GPU 只忙 40% 时反而只有 25 fps。**差距不在 GPU。**

### 1.3 帧预算拆解（修复前）

| 项 | 每帧 |
|---|---|
| GPU 实际工作 | ≈ 16 ms（39.7% × 40.1 ms） |
| 主线程 CPU 总耗时 | **23.9 ms**（10.6 M 指令 / 62.1 M 周期，IPC 0.555） |
| 　其中用户态（游戏逻辑 + Unity JIT） | **16.67 ms** |
| 　其中内核态（系统调用 + 等待） | **7.35 ms** |
| 60 fps 的单帧预算 | 16.67 ms |

用户态那 16.67 ms **本身还能塞进 60 fps 的预算**，真正把帧时间顶到 40 ms 的是那 7.35 ms 内核时间——它无法与用户态并行，只能串在后面。

---

## 2. 环境

| 项 | 值 |
|---|---|
| OS / 内核 | CachyOS，`Linux 7.3.6-1-cachyos-bore-lto` |
| 桌面 | KDE Wayland（kwin_wayland），XWayland `:0`，1920×1080@60，KDE 缩放 1.25 |
| CPU | AMD Ryzen 5 5600H，6C/12T，峰值 4.14 GHz，`amd_pstate` + `performance` |
| GPU | NVIDIA RTX 3050 Laptop 4 GB（GA107BM），驱动 620.73.04 |
| 内存 | 23 GiB，zram 23.3 GB |
| Proton | `/usr/share/steam/compatibilitytools.d/dwproton`，`dwproton-11.0-17`（Proton-CachyOS 分支） |
| 引擎配置 | Unity 2022.3.62f3，`Direct3D 11.0 [level 11.1]`，DXVK，URP `PcAzurRenderPipelineAsset`，**SRP Batcher: False**（Windows 侧同为 False） |
| 关键环境变量 | `WINEFSYNC=1`、`PROTON_USE_XALIA=1`、`MANGOHUD=1`、`DXVK_ENABLE_NVAPI=1` |

---

## 3. 排查过程（含被排除的假设）

| 假设 | 测量方法 | 结果 | 结论 |
|---|---|---|---|
| GPU 不够 / 过热 / 降频 | MangoHud 逐帧 CSV、nvidia-smi | GPU 39.7%、1957 MHz 锁频、49.7 W（上限 95 W）、62 °C、无 throttle | **排除** |
| 显存不足 | MangoHud | 3.3 / 4 GB（81%），无换页抖动 | 排除（偏紧但非主因） |
| 后台争用（启动器 Electron、xalia、Edge、QQ） | 全杀一遍再测 | 杀启动器 6 进程 + xalia 后主线程 81%→79%，**帧时间不变** | 排除（浪费但不是病因） |
| IO / 换页 | iowait、`si`、主线程 wchan | iowait 0.09%，swap 已用 0.1 GiB | 排除 |
| MangoHud 自身开销 | 不带 `MANGOHUD=1` 重启对照 | IPC 0.524 vs 0.496，无差异 | 排除 |
| DXVK 翻译开销 | 线程级 perf 归因 | DXVK 的 draw 翻译在渲染线程（6.4 ms），主线程上只占 5% | **不是主因** |
| D3D12（VKD3D）更快 | `-force-d3d12` 实测 | 主线程更忙（82%，Submission 13.8%），更慢 | 排除 |
| DXVK 变体（sarek / low-latency） | 未测（后来不再必要） | — | 搁置 |
| 着色器持续编译 | DXVK state cache mtime | 停在 22:49:45，`dxvk-shader-*` 线程已消失 | 排除 |
| SMT 兄弟线程争用 | `taskset -c 0,2,4,6,8,10`（6 个物理核） | **帧率无变化** | 排除 |
| THP / swap / KSM | `ipc-ab.sh` 逐条件对照 | IPC 全在 0.50–0.56，无一项拉开 | 排除 |
| "游戏代码在 Linux 上慢一倍" | 用户态/内核态拆分 | 用户态 15–16 ms/帧，本身够 60 fps | **推翻**，问题在内核侧 |
| 日志刷屏 | 统计 MJLog 行数 | 20 行/秒、684 KB/510 s | 排除（量级太小） |

---

## 4. 根因一：计时源退化为 HPET

### 4.1 证据链

1. perf 采样的**内核叶子函数**里，`read_hpet` 以 **9.58%** 排第一，紧跟其后是 `do_syscall_64`、`entry_SYSRETQ_unsafe_stack`、`native_write_msr`、`__schedule`。
2. `/sys/devices/system/clocksource/clocksource0/current_clocksource` = **`hpet`**，而 `available_clocksource` 只有 `hpet acpi_pm`——**TSC 根本不在候选列表**。
3. 实测 `clock_gettime(CLOCK_MONOTONIC)`：**1851 ns/次**（正常 TSC 路径应为 20–30 ns），等于每次计时都进内核读 HPET 的 MMIO。
4. 机理：新内核已把 HPET 从 vDSO 快路径移除 → 用户态计时调用必然陷入内核。Unity 每帧大量调用 `QueryPerformanceCounter`，单次 1.8 µs 累积起来就是可观的固定开销。

### 4.2 修复

在 limine 启动项追加 `tsc=reliable`（`fix-tsc.sh`，写入 `/etc/default/limine` 后 `limine-update`）。

### 4.3 效果

| 指标 | 修复前 | 修复后 |
|---|---|---|
| `current_clocksource` | hpet | **tsc** |
| `clock_gettime` | 1851 ns | **107 ns**（−94%） |
| 内核叶子 `read_hpet` | 9.58% | 消失 |
| dTLB 缺失/帧 | 87.5 K | **19.8–26.9 K**（−70%） |
| IPC | 0.555 | 0.591 → 0.617 |
| 帧率 | 25–30 fps | 30–40 fps |

即：**HPET 是真 bug，修它是必要的，但只值 10% 左右**——不是 2 倍差距的主因。

---

## 5. 根因二：CPU 缓解 + Wine 的 Syscall User Dispatch

### 5.1 证据链

1. **内核态占比高且不受业务影响**：修复 HPET 后，主线程每 10 秒用户态稳定在 10–11 秒（游戏逻辑成本不变），内核态却从 30% 爬到 **51%**。
2. **系统调用密度**：`perf trace -s` 实测进程每 10 秒 80 152 次系统调用，按 30 fps 折算 **267 次/帧**（`rt_sigprocmask` 68.8、`read` 22.8、`write` 11.8、`futex` 10.7、`writev` 10.6、`ioctl` 5.2）。
3. **上下文切换**：17 102 次/秒，约 **570 次/帧**；进程 CPU 232%（2.3 个核）。
4. **IPC 长期低位**：0.34（首夜）→ 0.55–0.62（修 HPET 后），远低于这类代码在 Windows 上的水平——同样的指令数要花 2–3 倍周期，典型特征就是"频繁打断执行流去内核转一圈"。
5. **SIGSYS 处于捕获状态**：`/proc/<pid>/status` 的 `SigCgt` 中 SIGSYS(31) 位已置——Wine 正在用它实现 **Syscall User Dispatch**（Windows 二进制里写死的 `syscall` 指令必须被内核抓成异常再转交 Wine）。
6. **本机 CPU 缓解全开**：`tsa: Mitigation: Clear CPU buffers`、`spec_rstack_overflow: Mitigation: Safe RET`、`spectre_v2: Mitigation: Retpolines; IBPB: conditional; IBRS_FW; STIBP: always-on`。这些缓解的作用点恰好是 **"每次从内核返回用户态"**——正是 SUD 陷阱最密集的路径。

### 5.2 外部对照

[CachyOS/proton-cachyos#322](https://github.com/CachyOS/proton-cachyos/issues/322) 在 Ryzen 9 7950X3D 上对 THE FINALS 做了同构分析：主线程约 **37% 内核时间在处理约 12 万次/秒 SIGSYS**，约 770 次陷阱/帧，其中 80% 是计时查询；用 `tsa=off spec_rstack_overflow=off` 关掉缓解后同场景 **218–221 → 276 fps（+25%）**，1% low 157–185 → 212，GPU 负载 72% → 91%。

该 issue 的后续评论还独立复现了我们遇到的 HPET 现象："1.2–1.6 M 次陷阱/秒来自 vDSO 回落到真实系统调用，发生在内核拒绝 TSC 退回 HPET 的启动上"——两条线索互相印证。

根治需要两个尚未合并的补丁（内核 SUD direct-upcall + Wine 使用它），短期只能靠关缓解绕开。

### 5.3 修复

`mitigations=off` 写入 limine 启动项（`fix-mitigations.sh`，自动备份 + `limine-update`，`--revert` 一键回滚）。

### 5.4 效果

| 指标 | mitigations 开（11:43） | mitigations 关（12:18） |
|---|---|---|
| 主线程占用 | 84% | **64%** |
| 每秒内核态 CPU | 430 ms | **293 ms（−32%）** |
| 每秒用户态 CPU | 409 ms | 343 ms |
| IPC | 0.591 | **0.651** |
| dTLB 缺失（折算 10 s） | 9.50 M | 8.20 M |

用户实测（最终）：**静止 60 fps 稳定，跑动 45–55 fps**。

---

## 6. 根因三：透明大页被编译成 `always`

前两个根因都表现为"每帧花在内核"，但内核具体在干什么，要等能采到内核符号才看得清。

### 6.1 证据链

```bash
perf record -F 999 -e cycles --call-graph fp -p <游戏 pid> -o /tmp/az.data -- sleep 10
```

需要 `kernel.perf_event_paranoid=0`（否则内核事件被拒）与 `kernel.kptr_restrict=0`（否则符号地址被抹零）。
23815 个样本里，**16.5% 全部落在缺页路径**：

```
16.49%  asm_exc_page_fault
  └─ 12.15%  do_huge_pmd_wp_page          ← 2 MB 大页的写时复制
       └─ vma_alloc_anon_folio_pmd
            └─ vma_alloc_folio_noprof
                 └─ alloc_pages_mpol
                      └─ prep_new_page   ← 15.28%
```

配合计数（`/proc/vmstat` 与 `smaps_rollup`）：

| 读数 | 值 |
|---|---|
| `thp_fault_alloc` | **3254 次/秒** ≈ 每帧 **108 次** 2 MB 页分配 |
| 进程匿名内存 | 4513 MB，其中 `AnonHugePages` **2818 MB（62%）** |
| 含大页的映射段 | 85 个 |
| `transparent_hugepage/enabled` | `[always] madvise never` |

### 6.2 为什么 `always` 在这个场景里最糟

`do_huge_pmd_wp_page` 是"写时保护的 2 MB 巨页被写入"时内核要做的事：分配一块新的 2 MB 物理页、清零、把旧内容拷过去、再重新映射。单次成本是 4 KB 页的 512 倍。

游戏的堆（Unity 分配器 + Wine）本身碎片化，还要配合 JIT 的 W^X（写完代码 `mprotect` 成只读，之后再要写入就触发巨页 CoW）。于是每帧出现上百次"申请 2 MB + 清零 + 复制"。

这也解释了那个很反直觉的现象：**新手村 7 ms/帧内核时间，出去大世界直接翻倍到 15 ms/帧**——场景没变重，是流式加载把堆撑大、缺页变多，同一套机制被放大。

### 6.3 这个 `always` 从哪来

不是上游 Linux 的默认值：

| 设置 | 值 | 来源 |
|---|---|---|
| `transparent_hugepage/enabled` | `always` | 内核编译默认 `CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS=y` |
| `transparent_hugepage/defrag` | `defer+madvise` | `/usr/lib/tmpfiles.d/thp.conf`（`cachyos-settings` 包） |
| `khugepaged/max_ptes_none` | `409` | `/usr/lib/tmpfiles.d/thp-shrinker.conf`（同一个包） |

上游内核默认是 `CONFIG_TRANSPARENT_HUGEPAGE_MADVISE=y`，即只有程序主动 `madvise(MADV_HUGEPAGE)` 才给大页。
CachyOS 为了"开箱性能"编译成 `ALWAYS`，再用 `max_ptes_none=409` 压制过度分配——那个文件的注释自己就写着"THP=always 会在稀疏访问的内存区过度分配巨页，导致内存压力和过早 OOM"。
对带 W^X JIT、堆几个 GB 的游戏，这个默认值恰好是最坏情况。

### 6.4 修复

```bash
# 立即生效（不用重启、不用重启游戏）
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled

# 永久生效：写进内核命令行，和 tsc=reliable / mitigations=off 放一起
sudo sed -i 's/ mitigations=off"/ mitigations=off transparent_hugepage=madvise"/' /etc/default/limine
sudo limine-update
```

用 `madvise` 而不是 `never`：对游戏效果一致（游戏不主动申请巨页），但保留了其它程序（tcmalloc、数据库）主动要巨页的能力，副作用更小。

### 6.5 效果

| 指标 | `always` | `madvise` |
|---|---|---|
| 大世界跑动 FPS | 30 | **≈50（实测平均）** |
| 每帧主线程 CPU | 29.4 ms（用户态 14.3 + 内核 15.1） | CPU 不再占满，限制方转为 GPU |
| GPU 负载 | 58.6%，大量时间在等 CPU | 升到接近满载 |

---


## 7. 前后对比总表

| 指标 | 修复前（11-26 22:57） | 修完 HPET + 缓解 | 修完 THP |
|---|---|---|---|
| 大世界跑动 FPS | 20–30 | 30 | **≈50** |
| 新手村静止 FPS | 24.9 | **60** | — |
| 帧时间 | 40.1 ms，93% 集中在 34–45 ms | ≈16.7 ms（静止） | ≈20 ms |
| 每帧主线程 CPU | 23.9 ms（16.67 用户 + 7.35 内核） | — | 29.4 ms（14.3 用户 + 15.1 内核，改 THP 前） |
| 计时源 | hpet（1851 ns/次） | **tsc（107 ns/次）** | tsc |
| CPU 缓解 | TSA / SRSO / Spectre-v2 全开 | **全关（`mitigations=off`）** | 全关 |
| 透明大页 | `always` | `always` | **`madvise`** |
| IPC | 0.555 | **0.651** | 0.581 |
| 主线程占用 | 78–84% | 64% | 90%（改 THP 前） |
| 内核态占比 | 30–51% | 46% | 51%（改 THP 前） |
| dTLB 缺失/帧 | 87.5 K | 20–27 K | ≈41 K |
| GPU 负载 | 39.7% | 明显上升 | 58.6%（改 THP 前）→ 接近满 |
| 限制方 | 主线程内核态 | 主线程内核态 | **GPU** |

|---|---|---|
| 静止 FPS | 24.9 | **60**（稳定） |
| 跑动 FPS | 20–30 | **45–55** |
| 帧时间 | 40.1 ms，93% 集中在 34–45 ms | ≈16.7 ms（静止） |
| 计时源 | hpet（1851 ns/次） | **tsc（107 ns/次）** |
| CPU 缓解 | TSA / SRSO / Spectre-v2 全开 | **全关（`mitigations=off`）** |
| 主线程占用 | 78–84% | **64%** |
| 内核态占比 | 30–51% | **46%（绝对值 −32%）** |
| IPC | 0.555 | **0.651** |
| dTLB 缺失/帧 | 87.5 K | 20–27 K（TSC 修复贡献） |
| GPU 负载 | 39.7% | 明显上升（GPU 不再是闲置方） |

---

## 8. 现状与剩余空间

- 大世界跑动 **≈50 fps**（从 30 起）。CPU 侧三个大头都解决了，**现在的限制方是 GPU**：30 fps 时 GPU 每帧工作 19.5 ms（58.6% × 33.3 ms），而 50 fps 一帧只有 20 ms，刚好占满。
- 继续抠 CPU 已经没有意义，往 60 fps 只能减 GPU 工作量：
  1. 渲染分辨率降一档（1920×1080 → 1600×900 约 −17%，正好对应缺口）；
  2. 阴影 / 抗锯齿 / 后期各降一档；
  3. 本作带 XeSS 插件，可在设置里开启。
- 已实测无效、不必再试：swapoff、KSM、亲和力 / SMT、MangoHud、杀后台、D3D12（VKD3D 更慢）。
- 未测、收益存疑：`PROTON_NO_FSYNC=1` 关掉 ntsync、换 GE-Proton、DXVK 变体（sarek / low-latency）。
- 上游动态：CachyOS/linux PR #15 与 CachyOS/wine-cachyos PR #37（SUD direct-upcall）合并后 Wine 侧还能再拿一成多；`CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS=y` 这个默认值也值得给 CachyOS 提个 issue。

---

## 9. 复现与工具

```bash
# 1) 计时源（已修）
sudo ./fix-tsc.sh              # 追加 tsc=reliable
cat /sys/devices/system/clocksource/clocksource0/current_clocksource   # 期望 tsc

# 2) CPU 缓解（已修）
sudo ./fix-mitigations.sh      # 追加 mitigations=off
cat /sys/devices/system/cpu/vulnerabilities/tsa                          # 修复后应为 Vulnerable
sudo ./fix-mitigations.sh --revert                                  # 回滚
# 3) 透明大页（已修）
echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled   # 立即生效
sudo sed -i 's/ mitigations=off"/ mitigations=off transparent_hugepage=madvise"/' /etc/default/limine
sudo limine-update                                                    # 永久生效
cat /sys/kernel/mm/transparent_hugepage/enabled                       # 期望 [madvise]


# 4) 测量（游戏运行中）
./ipc-ab.sh probe inworld 20 55    # 参数：标签 秒数 MangoHud读数
./ipc-ab.sh report                 # 对比表
./ipc-ab.sh frame                  # 调试：看日志里的帧计数
```

> `mitigations=off` 的安全代价：TSA / Spectre-v2 / Retbleed / MDS 等缓解会一并关闭，本机对侧信道攻击暴露。单人自用可接受，介意就用 `--revert` 撤回；折中方案是只写 `tsa=off spec_rstack_overflow=off`。

---

## 10. 附录：测量方法

测量没有用第三方工具，只用标准接口，方便任何人复现：

| 指标 | 取得方式 |
| --- | --- |
| 每帧 CPU 周期 / 指令数 | `perf stat -t <主线程 tid> -e cycles:u,instructions:u,task-clock:u,dTLB-load-misses:u -- sleep N` |
| 用户态 / 内核态拆分 | `/proc/<pid>/task/<tid>/stat` 的 `utime`、`stime` 差值（单位 10 ms） |
| 用户态真实频率 | `cycles:u ÷ 用户态秒数`（`cycles:u` 不含内核时间，除错分母会得到假的"2 GHz"） |
| 帧率 | MangoHud 内置 CSV（逐帧 frametime），或游戏自身日志里的 `frame=` 计数 |
| 系统调用密度 | `perf trace -p <pid> -s` 的汇总表 |
| 内核态热点 | `perf record -e cycles -g` + 用 `System.map` 手工反推 KASLR 偏移 |

### 测量数据明细

| 标签 | 时间 | 时长 | fps | cycles | instructions | IPC | task-clock | user | sys | sys 占比 |
|---|---|---|---|---|---|---|---|---|---|---|
| inworld | 10:51:31 | 20 s | 30（手工） | 37.28 G | 20.69 G | 0.555 | 14.35 s | 10.00 s | 4.41 s | 30.6% |
| inworld | 11:26:01 | 20 s | 40（手工） | 38.86 G | 23.24 G | 0.598 | 16.19 s | 9.71 s | 5.79 s | 37.4% |
| inworld | 11:26:36 | 20 s | 30（手工） | 42.87 G | 26.44 G | 0.617 | 16.29 s | 10.88 s | 4.79 s | 30.6% |
| fresh | 11:43:13 | 10 s | na | 16.46 G | 9.73 G | 0.591 | 8.71 s | 4.09 s | 4.30 s | **51.3%** |
| post-mitig | 12:18:01 | 20 s | na | 27.75 G | 18.06 G | **0.651** | 13.09 s | 6.87 s | 5.86 s | 46.0% |
| openworld | 13:18:36 | 20 s | 30（手工） | 35.89 G | 20.85 G | 0.581 | 18.15 s | 8.58 s | 9.04 s | **51.3%** |

> 前 3 行在 `tsc=reliable` 生效前后混合，第 4 行是 TSC 已修 + 缓解全开，第 5 行是两者都修完，最后一行是**大世界、THP 仍为 `always`** 时（这正是 108 次/帧巨页分配的现场）。

---

## 11. 经验教训

1. **"帧时间极其稳定但偏低"永远是 CPU 侧固定开销，不是 GPU 抖动**——先拆帧预算，别急着换驱动。
2. **`cpu_load` 这种 12 线程平均值会骗人**：主线程 78% 单核摊到 12 线程只有 6.5%，看起来"CPU 不高"。
3. **先确认时钟源**：`current_clocksource` 不含 `tsc` 时，任何"每次都问时间"的引擎都会被打穿，而且症状会伪装成"CPU 忙"。
4. **内核态占比是最强的定位信号**：用户态 15 ms 够 60 fps，却只跑 30 fps，剩下 8 ms 一定在"进出内核"这条路上。
5. **别信"Wine 就是慢一倍"的笼统结论**：这里真正的变量是 SUD 陷阱密度 × 缓解开销，两者都是可测量、可绕开的。
6. **大页不是越多越好**：`THP=always` 让每次缺页都塞 2 MB，W^X 的 JIT 加碎片化堆会把它放大成每帧上百次 2 MB 复制。内核的编译默认值一样可能是坑，`CONFIG_TRANSPARENT_HUGEPAGE_ALWAYS=y` 是发行版的主动选择而不是"Linux 默认"。
7. **能采内核符号就直接看内核在干什么**：这次热点一眼就是 `prep_new_page` / `do_huge_pmd_wp_page`，比在 Wine 源码里猜快一个数量级。前提是 `kernel.perf_event_paranoid=0` 与 `kernel.kptr_restrict=0`。

---

## 12. 相关链接

- [CachyOS/proton-cachyos#322](https://github.com/CachyOS/proton-cachyos/issues/322) —— 同构分析：SIGSYS 陷阱占比与 `tsa=off spec_rstack_overflow=off` 的实测收益
- [Wine 11.5 引入 Syscall User Dispatch 支持](https://www.gamingonlinux.com/2026/03/wine-11-5-released-with-support-for-syscall-user-dispatch-on-linux)
- [dawn-winery/dwproton#100](https://dawn.wine/dawn-winery/dwproton/issues/100) —— 本游戏在 dwproton 上的登录黑屏跟踪（与本报告的性能问题无关，但同属该游戏的 Linux 适配）
- [QiE2035/apfix](https://github.com/QiE2035/azurpromilia-proton-fix) —— 同一款游戏的 **黑屏** 修复（本报告讲的是 **掉帧**，两者互补）
- [内核文档：Transparent Hugepage](https://docs.kernel.org/admin-guide/mm/transhuge.html) —— `always` / `madvise` 的语义，以及 `khugepaged` 各参数的代价

> 如果你在自己的机器上验证了其中任何一步，欢迎在 issue 里补充你的硬件与数字——
> 尤其是"Windows 侧每帧周期数"，那是唯一还没补齐的对照项。
