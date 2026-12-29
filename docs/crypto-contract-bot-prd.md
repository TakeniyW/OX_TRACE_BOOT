# 加密合约交易机器人（ETH 永续 EMA 交叉策略）需求文档

| 项目 | 内容 |
| --- | --- |
| 文档名称 | 可调参合约交易机器人（移动端常驻 + 云端可迁移）需求文档 |
| 版本 | **v1.1**（口径变更版，替代 v1.0） |
| 状态 | 待评审 |
| 适用范围 | 移动端 App（Android 为主）+ 可迁移云端运行服务 |
| 交易所 | OKX（欧易）V5 API：实盘 + 模拟盘（Demo Trading） |
| 策略基线 | ETH/USDT 永续 · 15m · EMA25/99 交叉 · 反向交叉反手 |

### 变更记录

| 版本 | 变更 | 依据 |
| --- | --- | --- |
| v1.0 | 首版，假设"仓位"= 名义价值 | 初稿 |
| v1.1 | **"仓位"口径确认为保证金占用（margin）**；引入基础杠杆参数；重算仓位/达标/杠杆公式；Q2、Q3 由设计方决策并固定 | 用户确认 Q1 = 保证金；Q2/Q3 交由设计方定 |

---

## 一、项目概述

### 1.1 背景

用户需要一套**自带策略引擎的合约交易机器人**：策略在手机端本地常驻运行，无需电脑开机即可 7×24 自动盯盘与下单；同时要求同一套策略逻辑将来可以**原样迁移到云服务器**，做到"手机先跑、云端接力"，避免两套实现产生行为差异。

### 1.2 目标（Goal）

1. **真自动化**：K 线收盘 → 计算信号 → 下一根开盘成交，全链路无人干预。
2. **参数化**：策略中所有可调指标抽成参数，并提供"默认方案"预设；用户可通过下拉框/表单修改，保存为多个方案（Profile）。
3. **双环境**：同一套 UI 与引擎支持 **OKX 实盘** 与 **OKX 模拟盘**，模拟盘用于实测策略而不动真金。
4. **可迁移**：策略核心为纯逻辑模块，与"运行宿主"（手机 / 云容器）解耦，云端部署仅替换运行时与存储适配层。
5. **可信任**：所有信号、订单、成交、权益变化可审计、可回放，崩溃/断网/被杀进程后能自愈且不重复下单。

### 1.3 非目标（Non-Goal）

- 不做多用户 SaaS 运营、不做代客理财、不做资金归集（密钥仅保存在用户自己的设备/自己的云实例）。
- 不做策略挖掘平台、不做多品种组合优化（v1 仅单交易对单实例）。
- 不做刷单/高频套利；撮合以下单时市价（taker）为准。
- 不实现自动提币、自动划转、API Key 管理以外的资金操作。

### 1.4 目标用户与核心场景

| 角色 | 场景 |
| --- | --- |
| 个人交易者（主） | 手机装 App，填入 OKX API Key（仅交易权限），选"默认方案"，点启动，锁屏挂后台自动跑 |
| 策略验证者 | 切到模拟盘，用同一套参数跑 N 天，看达标率/回撤是否符合预期 |
| 运维者（进阶） | 把核心容器部署到自己 VPS，用 Web 看板远程监控，手机端退化为"遥控器 + 告警端" |

---

## 二、术语与口径定义（v1.1 已定稿）

| 术语 | 定义 |
| --- | --- |
| 信号 K 线 | 已 `confirm` 的 15m K 线（OKX WS `candle15m` 的确认推送 / REST 返回的倒数第二根） |
| 成交时点 | 信号 K 线收盘后立即以市价单成交，视作"下一根开盘成交" |
| **仓位（margin）** | **保证金占用（USDT）**，默认基础仓位 10,000 USDT。**已确认为保证金口径，非名义价值** |
| 名义价值（notional） | `N = 保证金 × 杠杆`，实际下单张数按 N 换算 |
| 权益（equity） | OKX 子账户 USDT 总权益（含未实现盈亏），每根 K 线收盘采样一次 |
| 峰值权益（peak equity） | 自策略首次启动以来权益的历史最大值，**只增不减、永不重置** |
| 一笔交易（trade） | 一段连续持仓：从开仓到完全平仓（含反手时的旧仓结算） |
| 达标（target hit） | 该笔 `净收益 ≥ 目标收益率 × 开仓保证金占用`，默认 7% × margin |
| 净收益 | 已实现盈亏 − 双边手续费 − 期间资金费（正负均计入） |
| 连续未达标笔数 `failStreak` | 连续 N 笔未达标；任一笔记达标立即归零 |
| 基础杠杆 `leverage0` | 基础仓位对应的杠杆，默认 3x（新增参数，见 §6.2 #8） |
| 杠杆 L | `L = leverage0 × mult`，上限 30x；L 同时决定名义价值与强平距离 |
| 交叉事件 | EMA25 与 EMA99 发生一次方向穿越（金叉/死叉各计 1 次） |

---

## 三、方案选型（推荐结论）

### 3.1 关键约束推导

1. "策略在手机后端运行" ⇒ 必须是**进程级常驻**，不能依赖 App 在前台。
2. iOS 系统**不允许**第三方 App 7×24 后台常驻（无长时任务白名单），因此：
   - **Android = 一级运行平台**（前台服务 + 唤醒锁 + 自启看护）；
   - **iOS = 二级监控端**（可看盘、可改参、可告警；正式无人值守需部署云端）。
   这是能力边界，不是取舍偏好，需在需求阶段明确写入产品说明。
3. "后续可部署云端" ⇒ 策略核心必须是**无 UI、无平台 API 依赖的纯逻辑包**，具备确定性（同输入同输出），可被单测与回放验证。

### 3.2 候选技术栈对比

| 维度 | A. Flutter + Dart 核心（**推荐**） | B. React Native + TS 核心 | C. 原生 Kotlin + KMP |
| --- | --- | --- | --- |
| Android 后台常驻 | 前台服务插件成熟（`flutter_foreground_task`），独立 isolate 跑引擎，与 UI 隔离 | Headless JS 可用，但进程被系统回收概率更高，长任务稳定性弱 | 最强，完全可控 |
| 云端复用同一份策略代码 | **强**：Dart VM/AOT 直接跑在容器里（shelf + Dart 服务端），真正"一套代码两端跑" | 强：Node 直接跑 TS 核心 | 中：需 JVM/服务端额外适配 |
| iOS 支持 | 有（降级为监控端） | 有（同为监控端） | 无（需另做 Swift 端） |
| Web 看板复用 | **强**：同一套 Flutter 代码可编译 Web 端做云端看板 | 需另写 | 需另写 |
| 图表/看板表现 | 强（fl_chart 等） | 强 | 强 |
| 学习/维护成本 | 中 | 低（前端团队友好） | 高（双端双栈） |
| 风险 | Dart 生态量化库少（本案仅需 EMA，无压力） | 后台稳定性风险 | 成本高 |

**结论：采用方案 A。**

- 移动端：Flutter 3.x（Android 13+ 前台服务、`dataSync` 类型；iOS 最低支持，明确标注"仅监控/试跑"）。
- 策略核心：纯 Dart package（`packages/strategy_core`），零 Flutter 依赖，可 `dart test` 单测、可 AOT 编译进服务端。
- 云端：同一 `strategy_core` + `okx_adapter` 打包为 Docker 镜像，Dart AOT 常驻进程 + PostgreSQL + Redis（选主锁）+ Prometheus。
- 备选（若团队为纯前端栈）：方案 B，但需接受 Android 后台稳定性下降，且必须额外做保活策略与崩溃自愈测试。

### 3.3 关键三方依赖

| 用途 | 选型 |
| --- | --- |
| 状态管理 | Riverpod |
| 本地存储 | Drift（SQLite）+ SQLCipher 加密 |
| 密钥存储 | `flutter_secure_storage`（Keystore/Keychain）+ 生物识别二次解锁 |
| 网络 | `dio`（REST，含签名拦截器）+ `web_socket_channel`（行情/私有推送） |
| 后台 | `flutter_foreground_task`、`workmanager`（看护）、`android_alarm_manager_plus`（K 线收盘兜底闹钟） |
| 图表 | `fl_chart` |
| 推送/告警 | 本地通知 + 可选 Webhook（钉钉/飞书/Telegram） |

---

## 四、总体架构

### 4.1 分层架构

```mermaid
flowchart TB
  subgraph Host["运行宿主（手机 / 云端容器）"]
    RT["运行时守护层<br/>前台服务·心跳·看护·时钟对齐"]
    SCH["调度器<br/>K线收盘事件驱动 + 闹钟兜底"]
    ENG["策略核心 strategy_core<br/>纯逻辑·确定性·可回放"]
    OMS["执行层 OMS<br/>意图→下单→成交→对账"]
    RSK["风控闸门 RiskGuard<br/>杠杆钳制·幂等·熔断"]
    ADP["交易所适配 okx_adapter<br/>REST签名·WS·重连·限频"]
    STORE["状态存储<br/>SQLite(事件溯源) + 快照"]
  end
  UI["展示层 Flutter UI<br/>参数·看板·日志·告警"]
  OKX["OKX V5 API<br/>实盘 / 模拟盘(header 切换)"]
  CLOUD["云端（可选）<br/>Postgres·Redis锁·Prometheus·Web看板"]

  UI --> SCH
  RT --> SCH
  SCH --> ENG
  ENG --> RSK
  RSK --> OMS
  OMS --> ADP
  ADP <--> OKX
  ENG --> STORE
  OMS --> STORE
  STORE --> UI
  STORE -.同步.-> CLOUD
```

### 4.2 模块职责

| 模块 | 职责 | 关键约束 |
| --- | --- | --- |
| 行情层 | 订阅 `candle15m`，维护收盘 K 线序列，校验连续性 | 只允许 `confirm=true`；缺口用 REST 补齐 |
| 策略核心 | EMA 计算、交叉判定、状态机推进、仓位决策 | **纯函数**：`(state, closedBar, equity) → (newState, intent)`；不读时钟、不发网络 |
| 风控闸门 | 杠杆钳制、保证金使用率钳制、下单前自检、熔断 | 任何 intent 必须过闸；拒绝即记录 |
| 执行层 | 生成 `clOrdId`、设置杠杆、下单、查单、成交回填、持仓对账 | 幂等；同一信号 K 线最多一次下单 |
| 状态存储 | 事件日志（append-only）+ 每根 K 线快照 | 崩溃后 = 快照 + 重放 |
| 运行时守护 | 前台通知、唤醒锁、开机自启、崩溃重启、时钟漂移检测 | 掉线/被杀需可观测 |
| 展示层 | 参数配置、运行看板、交易明细、日志导出 | 只读呈现，不直接下单 |

### 4.3 双端运行形态

| 形态 | 宿主 | 存储 | 控制面 |
| --- | --- | --- | --- |
| 手机常驻（v1 主形态） | Android 前台服务进程内 isolate | 设备本地 SQLite | 手机 App |
| 云端常驻（v1.1） | Docker 容器（Dart AOT） | PostgreSQL + Redis | Web 看板 + 手机端遥控/告警 |

**同一 Profile 全局唯一运行实例**：手机端与云端同时启动时，通过 `runSession` 心跳 + 云端 Redis 分布式锁互斥，先占者胜，后者进入只读监控并提示"已在云端运行"。

---

## 五、策略规则规格（核心）

### 5.1 指标定义

- 交易对：`ETH-USDT-SWAP`（OKX 永续，USDT 本位）
- 周期：15m；**只用已收盘 K 线**，不使用未收盘 K 线的实时值
- EMA(N)：`k = 2/(N+1)`，`EMA_t = Close_t × k + EMA_{t-1} × (1-k)`
- 初始化：`EMA_N = SMA(Close[1..N])`，随后递推
- 预热：启动时通过 REST 拉取最近 **300 根** 已收盘 K 线（≥ 99×2），EMA99 有效后（第 100 根起）才允许产生信号
- 一致性校验：预热完成后，本地 EMA 与参考实现（TradingView `ta.ema`）相对误差 < 1e-6，否则拒绝启动

**交叉判定（严格口径）**

```text
金叉(long):  ema_fast[t-1] <= ema_slow[t-1] AND ema_fast[t] >  ema_slow[t]
死叉(short): ema_fast[t-1] >= ema_slow[t-1] AND ema_fast[t] <  ema_slow[t]
相等处理:   贴线/相等不算交叉（t 或 t-1 出现相等即视为无信号）
```

### 5.2 状态机

```mermaid
stateDiagram-v2
  [*] --> WARMUP: 启动/恢复
  WARMUP --> FLAT: 预热完成且无持仓
  FLAT --> LONG: 金叉 且 skipRemaining==0
  FLAT --> FLAT: 交叉事件 且 skipRemaining>0（skipRemaining--）
  LONG --> SHORT: 死叉 且 未达标
  LONG --> COOLDOWN: 死叉 且 达标（不反手，空仓，skipRemaining=20）
  SHORT --> LONG: 金叉 且 未达标
  SHORT --> COOLDOWN: 金叉 且 达标（空仓，skipRemaining=20）
  COOLDOWN --> FLAT: skipRemaining 递减至 0
  FLAT --> HALTED: 熔断/手动急停/风控拒绝
  LONG --> HALTED: 熔断/手动急停
  SHORT --> HALTED: 熔断/手动急停
  HALTED --> FLAT: 用户恢复（不自动恢复）
```

> **Q2 已定稿（设计方决策）**：达标后**不反手，直接空仓**，并跳过接下来 20 次交叉事件。
> 理由：①与"达标后仓位回基础值"这一"归零重启"语义一致；②跳过机制避免了高杠杆刚获利就立刻满杠杆反手、把利润一次性吐回；③"空仓"只有在达标分支才可能出现，否则状态机永远是满仓双向，与用户表述的"空仓跳过"自相矛盾。

### 5.3 仓位计算（每笔开仓前执行）

**口径：仓位 = 保证金占用。凡"仓位 +50%"落地为"名义敞口 +50%"。**

```text
输入：equity(权益)、peakEquity(峰值权益)、failStreak、参数

// 1) 仓位乘数（加仓阶梯）
mult = 1 + addStepRatio * floor(failStreak / addTriggerCount)   // 1.0 → 1.5 → 2.0 → 2.5 …
mult = min(mult, maxMult)                                       // 默认 10（= leverageCap / leverage0）

// 2) 基础保证金（峰值权益阶梯，单位 USDT 保证金）
tier       = floor(max(0, peakEquity - initialCapital) / equityStep)
baseMargin = baseMargin0 + baseMarginStep * tier                // 10,000 → 14,000 → 18,000 …

// 3) 目标保证金 与 实际可占用保证金
M_target = baseMargin * mult
M_eff    = min(M_target, equity * marginUsageCap)               // marginUsageCap 默认 100%
if M_eff < M_target: emit(MARGIN_CLAMPED, M_target, M_eff)

// 4) 杠杆（加仓的真实放大器）
L = min(leverage0 * mult, leverageCap)                          // 默认 3*mult，上限 30
if leverage0 * mult > leverageCap: emit(LEVERAGE_CLAMPED, L)

// 5) 名义价值与张数
N         = M_eff * L
contracts = floor(N / (markPx * ctVal) / lotSz) * lotSz
contracts = clamp(contracts, minSz, maxMktSz)
if contracts == 0: emit(SIGNAL_SKIPPED_BELOW_MIN_SIZE) → 跳过该信号

// 6) 设置杠杆并下单（逐仓）
setLeverage(instId, L, marginMode = isolated)   // 精度以 /account/leverage-info 为准
placeMarketOrder(side, contracts, tdMode = isolated)
```

**为什么加仓必须落在杠杆上（自洽性推导）**

初始权益 10,000 = 基础保证金 10,000，保证金占用已达权益的 100%，**不存在可用于"追加保证金"的剩余权益**；若无外部入金，"10,000 → 15,000 → 20,000 保证金"在数学上无法成立。因此"仓位 +50%"只能通过**放大名义敞口**实现，即杠杆 3x → 4.5x → 6x。附带效果是：

- 目标收益 7% 是**对保证金**计的固定金额（如 700 USDT），杠杆越高，需要的价格波动越小 ⇒ 加仓确实"让达标更容易"，与用户"连败后加仓冲目标"的意图一致；
- 代价是强平距离同步压缩（见下表），这正是 `leverageCap=30` 与强平距离监控必须存在的原因。

**阶梯与风险对照表（设权益恒为 10,000、逐仓、忽略维持保证金）**

| 连续未达标笔数 | mult | 杠杆 L | 目标保证金 | 实际占用* | 名义敞口 | 强平距离 | 达标所需有利波动 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0–3 | 1.0 | 3.0x | 10,000 | 10,000 | 30,000 | ~33% | ≈2.43% |
| 4–7 | 1.5 | 4.5x | 15,000 | 10,000 | 45,000 | ~22% | ≈1.66% |
| 8–11 | 2.0 | 6.0x | 20,000 | 10,000 | 60,000 | ~16.7% | ≈1.27% |
| 12–15 | 2.5 | 7.5x | 25,000 | 10,000 | 75,000 | ~13.3% | ≈1.03% |
| 16–19 | 3.0 | 9.0x | 30,000 | 10,000 | 90,000 | ~11.1% | ≈0.88% |
| ≥72 | 10.0 | 30.0x | 100,000 | 10,000 | 300,000 | ~3.3% | ≈0.33% |

\* 权益未增长时 `M_eff` 被 `marginUsageCap` 截断为 10,000；权益增长后（峰值阶梯）实际占用随之上升。

达标所需波动的计算式：`Δ_min ≈ targetRatio / L + 2×takerFee`（例：3x 时 2.33% + 0.1% ≈ 2.43%）。

> **Q3 已定稿（设计方决策）**：阶梯本身不设人为上限（符合"1万→1.5万→2万…"的省略号语义），但**必须被 30x 杠杆上限硬钳制**，故 `maxMult` 默认 10（= 30 / 3）。同时保留 `maxMult` 参数（建议值 3.0），让风险偏好保守的用户能在 9x 处封顶。

### 5.4 交易生命周期与达标结算

| 步骤 | 动作 | 落库 |
| --- | --- | --- |
| 1 | 信号 K 线收盘，产生 `SignalEvent(barTs, dir, emaFast, emaSlow)` | `signal_event` |
| 2 | 读取权益/峰值权益，计算目标保证金与杠杆（§5.3） | `order_intent` |
| 3 | 风控闸门校验（杠杆/保证金使用率/最小量/熔断/冷却/强平距离） | `risk_check` |
| 4 | `setLeverage` → 下单（逐仓、市价；反手为单笔差额单） | `exchange_order`（`clOrdId` 幂等） |
| 5 | 查单 + 成交回报回填，确认 `filled` | `fill` |
| 6 | 若为反手：结算旧仓为一笔 trade，判定达标 | `trade` |
| 7 | 达标 → `failStreak=0`、`mult` 回 1.0、`skipRemaining=20`、空仓 | `trade` + `bot_event` |
| 8 | 未达标 → `failStreak+=1`，按新 mult 反手 | `bot_event` |

**净收益公式（保证金口径）**

```text
side       = +1 多 / -1 空
qty        = contracts * ctVal                       // 标的数量（ETH）
grossPnl   = (exitPx - entryPx) * qty * side
fee        = (entryPx * qty + exitPx * qty) * takerFee          // 0.05% / 边
funding    = Σ 各资金费时点 qty * markPx * rate * sideSign
netPnl     = grossPnl - fee - funding
margin     = M_eff                                   // 开仓时实际占用保证金
hit        = netPnl >= targetRatio * margin          // 默认 7%

// 等价的价格阈值（便于回测与人工核对）
requiredMove ≈ targetRatio / L + 2 * takerFee + fundingCost / (margin * L)
```

### 5.5 成本与资金费建模

| 项 | 默认 | 说明 |
| --- | --- | --- |
| 手续费 | taker 0.05% / 边 | 按**名义价值**计；实盘以 OKX 返回 `fee`/`feeCcy` 为准，不用估算值 |
| 资金费 | 0.01% / 8h | 按**名义价值**计；OKX 每日 00:00 / 08:00 / 16:00 (UTC) 结算；实盘以 `bills` 为准，模拟盘用参数 |
| 滑点 | 模拟盘 0.02% | 实盘不建模，以真实成交价为准 |
| 复利 | **不启用** | 利润留存账户，不提取、不重置，仓位仅按 §5.3 阶梯变化 |

### 5.6 关键边界规则

| 场景 | 处理 |
| --- | --- |
| 启动时已有持仓（非本 bot 建立） | 默认 `adopt`：接管并按其方向视为当前状态，记 `POSITION_ADOPTED`；可配 `flatten`（先平仓再等信号） |
| 启动时本地状态与交易所持仓不一致 | **以交易所为准**，重算状态并告警 |
| 预热未完成却收到信号 | 忽略，记 `SIGNAL_DROPPED_WARMUP` |
| 同一根 K 线重复推送（重连补发） | 以 `barTs` 去重，已处理过的 K 线直接丢弃 |
| 下单成功但查单超时 | 重试查单（指数退避 ×N），期间禁止同向二次下单；仍未知则进入 `HALTED` 并告警 |
| 网络中断期间的交叉 | 重连后回补 K 线，**仅对最后一根已收盘 K 线判定**，历史错过的交叉不追单（防止补单风暴） |
| 权益不足以覆盖最小下单量 | 记 `INSUFFICIENT_EQUITY`，暂停并告警 |
| 估算强平距离 < `liqGuard.minDistancePct` | 按 `liqGuard.action` 处理（默认仅告警） |
| 强平事件 | 检测到 `liquidation` 类型成交 → 进入 `HALTED`，需人工确认后恢复 |
| 系统时间漂移 > 1s | 拒绝下单并告警（OKX 签名对时间敏感） |

---

## 六、参数配置模型

### 6.1 设计原则

- 页面分三组：**策略** / **仓位与风险** / **执行与成本**。
- 每项参数：默认值（取用户给定基线）、控件类型（下拉 / 数字 / 开关）、可选项、合法区间、简要说明。
- **下拉框用于"枚举型"参数**；连续型参数用数字步进器并给出推荐档位快选。
- 支持"方案（Profile）"多套保存 / 复制 / 导入导出（JSON），并提供只读的 `默认方案` 作为出厂基线，不可删除、可复制后修改。
- 运行中修改参数：**下一次信号生效**，不允许中途改当前持仓（当前仓位的目标仅由已有规则驱动）。

### 6.2 默认方案（出厂基线 = 用户给定设定）

| # | 参数 | Key | 默认值 | 控件 | 下拉可选 / 建议档位 | 约束 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 交易对 | `instrumentId` | ETH-USDT-SWAP | 下拉 | ETH-USDT-SWAP / BTC-USDT-SWAP / SOL-USDT-SWAP / 自定义 | 必须为 USDT 本位永续、`ctType=linear` |
| 2 | K 线周期 | `bar` | 15m | 下拉 | 5m / 15m / 1h / 4h | 与 OKX candle channel 对齐 |
| 3 | 快线周期 | `emaFast` | 25 | 数字 | 5 / 9 / 12 / 20 / 25 / 50 | 3–200，且 < `emaSlow` |
| 4 | 慢线周期 | `emaSlow` | 99 | 数字 | 21 / 50 / 99 / 200 | 10–400，且 > `emaFast` |
| 5 | 信号成交时机 | `fillTiming` | 下一根开盘 | 下拉 | 下一根开盘（市价） / 信号 K 线收盘价（限价） | 默认市价，符合 taker 成本假设 |
| 6 | 初始资金 | `initialCapital` | 10,000 USDT | 数字 | — | > 0；仅作为阶梯与统计基准，不实际划转 |
| 7 | **基础仓位（保证金）** | `baseMargin` | 10,000 USDT | 数字 | 5,000 / 10,000 / 20,000 | ≥ 交易所最小下单额对应保证金 |
| 8 | **基础杠杆** | `leverage0` | 3.0x | 下拉 | 1x / 2x / 3x / 5x / 10x | 1–30（且 ≤ `leverageCap`） |
| 9 | 单笔目标净收益 | `targetRatio` | 7%（对保证金计） | 下拉+自定义 | 3% / 5% / 7% / 10% / 15% | 1%–50% |
| 10 | 加仓触发笔数 | `addTriggerCount` | 4 笔 | 下拉 | 2 / 3 / 4 / 6 / 8 | 1–20 |
| 11 | 单次加仓幅度 | `addStepRatio` | 基础仓位的 50% | 下拉 | 25% / 50% / 100% | 10%–200% |
| 12 | 仓位乘数上限 | `maxMult` | 10.0（= 30/3 的自然上限） | 数字 | 1.5 / 2.0 / 3.0 / 10.0 | 1.0–10.0；`L = leverage0×mult ≤ 30` |
| 13 | 达标后处理 | `onTarget` | 空仓 + 跳过 20 次交叉 | 下拉 | 空仓+跳过 N 次（默认） / 立即反手 / 仅回基础仓位 | 已定稿见 §5.2 |
| 14 | 跳过交叉次数 | `skipCrossCount` | 20 | 数字 | 0 / 5 / 10 / 20 / 50 | 0–200 |
| 15 | 出场方式 | `exitMode` | 反向交叉平仓并反手 | 下拉（只读，v1 固定） | 反向交叉反手 / 反向交叉平仓不反手 | 无独立止损 |
| 16 | 独立止损 | `stopLoss` | 关闭 | 开关 | 关闭 / 百分比 / ATR 倍数 | 默认关闭（按用户基线） |
| 17 | 杠杆上限 | `leverageCap` | 30x | 下拉 | 3x / 5x / 10x / 20x / 30x | 1–30，超出钳制 |
| 18 | 保证金使用率上限 | `marginUsageCap` | 100% | 下拉 | 60% / 80% / 100% | 10%–100%；满仓=无缓冲 |
| 19 | 保证金模式 | `marginMode` | 逐仓 isolated | 下拉 | 逐仓 / 全仓 | 逐仓使"保证金占用"可核对（推荐） |
| 20 | 仓位增长步长 | `growthStep` | 每 +10,000 峰值权益 → 基础保证金 +4,000 | 双数字 | 10,000/+4,000、10,000/+2,000、20,000/+5,000 | 峰值口径见 §2 |
| 21 | 资金费（模拟） | `fundingRate8h` | 0.01% / 8h | 数字 | 0 / 0.005% / 0.01% / 0.03% | 仅模拟盘与回测生效 |
| 22 | 手续费 | `takerFee` | 0.05% / 边 | 数字 | 0.02% / 0.05% / 0.08% | 仅估算；实盘以回报为准 |
| 23 | 模拟盘滑点 | `simSlippage` | 0.02% | 数字 | 0 / 0.02% / 0.05% / 0.1% | 仅模拟盘 |
| 24 | 利润处理 | `profitPolicy` | 留存账户 / 不复利提取 / 不重置 | 下拉（只读） | — | 固定 |
| 25 | 运行环境 | `env` | 模拟盘 | 下拉 | 模拟盘 Demo / 实盘 Live | 切实盘需二次确认 + 生物识别 |
| 26 | 强平距离保护 | `liqGuard` | 告警（默认不拦截） | 下拉 | 关闭 / 告警 / 降仓 / 拦截 | 阈值默认 3% |
| 27 | 权益回撤熔断 | `maxDrawdownStop` | 关闭 | 数字+开关 | 关闭 / 20% / 30% / 50% | 触发 → HALTED |

### 6.3 参数面板交互要求

- 修改参数后，页面底部显示"**生效时机：下一根 K 线**"，避免误解为立即改变当前仓位。
- `emaFast >= emaSlow`、`leverage0 > leverageCap`、`targetRatio` 越界等非法组合：就地报错，禁止保存。
- 提供"**风险实时预览**"：根据当前参数即时显示"当前杠杆 / 名义敞口 / 强平距离 / 达标所需价格波动"（直接用 §5.3 对照表的公式），让用户改参前就看见后果。
- 参数变更全部写入 `param_change_log`（含时间、旧值、新值、来源设备）。

---

## 七、功能需求

### 7.1 需求清单

| ID | 功能 | 优先级 |
| --- | --- | --- |
| FR-01 | 方案与参数管理（默认方案 + 自定义方案 + JSON 导入导出 + 风险预览） | P0 |
| FR-02 | OKX 连接与密钥管理（实盘/模拟盘隔离） | P0 |
| FR-03 | 行情订阅、K 线完整性校验与预热 | P0 |
| FR-04 | 信号计算与状态机推进 | P0 |
| FR-05 | 下单执行（含 setLeverage）与幂等成交确认 | P0 |
| FR-06 | 持仓/权益对账（含保证金占用核对） | P0 |
| FR-07 | 仓位管理器（加仓阶梯 / 峰值阶梯 / 杠杆钳制 / 跳过计数） | P0 |
| FR-08 | 交易记录与达标判定 | P0 |
| FR-09 | 后台常驻、开机自启、崩溃自愈 | P0 |
| FR-10 | 运行看板 | P0 |
| FR-11 | 告警中心 | P1 |
| FR-12 | 审计日志与导出 | P1 |
| FR-13 | 模拟撮合器 + 历史回放（回测） | P1 |
| FR-14 | 暂停 / 平仓 / 紧急停止 | P0 |
| FR-15 | 云端部署与远程控制（Web 看板、互斥锁） | P1 |
| FR-16 | 多方案并行运行（不同交易对互不干扰） | P2 |

### 7.2 关键需求明细

**FR-02 连接与密钥**

- 用户输入 `API Key / Secret / Passphrase`；模拟盘与实盘使用**不同 Key 集合**，分别存储，禁止串用。
- 校验流程：`GET /api/v5/account/balance` 200 → `GET /api/v5/account/config` 检查权限位（必须"读取 + 交易"，**必须无"提现"**）→ 检查是否为子账户（推荐）→ 通过后写入安全存储。
- 模拟盘请求统一附加 header：`x-simulated-trading: 1`；UI 需在顶部常驻醒目"模拟盘"水印条，防止误判。
- 密钥不得出现在日志、崩溃报告、导出文件中（脱敏为 `ak=ab****cd`）。

**FR-03 行情**

- WS 订阅 `candle15m`，按 `ts` 去重；检测相邻 K 线 `ts` 差值 ≠ 15m 时触发缺口回补（REST `/market/candles?bar=15m&limit=100`）。
- 时间基准：以交易所返回的 `ts` 为准，本机时间仅用于日志；启动时比对 `GET /api/v5/public/time`，偏差 > 1s 则告警。
- 预热：300 根；预热完成前 UI 显示"预热中 x/300"。

**FR-05 执行与幂等**

- 每次开仓/反手前先 `setLeverage`（L 每次可能不同），再下单；`setLeverage` 失败则放弃本次信号并告警（不做"按旧杠杆下单"的静默降级）。
- `clOrdId` 规则：`{profileShortId}-{barTsSec}-{seq}`，长度 ≤ 32 且仅字母数字，保证重试不变（同一次意图复用同一 ID）。
- 下单后立即 `GET /trade/order` 确认；未成交则轮询至终态（`filled` / `canceled` / `live→超时处理`）。
- 同一 `signal_event` 对应的 `order_intent` 唯一索引，从数据库层面阻断重复下单。
- 反手实现：`net`（单向持仓）模式下下一笔差额单；若为 `long_short` 双向模式，则先 `reduceOnly` 平旧仓再开新仓（v1 默认单向持仓）。

**FR-06 对账**

除持仓方向/数量外，必须核对 **保证金占用**（`/account/positions` 的 `margin`/`imr`）与本地 `M_eff` 的偏差；偏差 > 5% 记 `MARGIN_MISMATCH` 告警（通常意味着被手动调整杠杆或部分成交）。

**FR-09 后台常驻（Android）**

- 启动即创建前台服务（`dataSync` 类型）+ 常驻通知（显示：当前方向、杠杆、名义敞口、权益、最后信号时间、连接状态、暂停按钮）。
- 获取 `WAKE_LOCK` 仅在"信号待执行窗口"（收盘前后 60s）短时持有，避免持续耗电。
- 请求忽略电池优化（`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`），并在设置页提供引导。
- 看护：`WorkManager` 周期任务（15min）检查引擎心跳；心跳超 5min → 拉起服务并告警。
- 开机自启：`BOOT_COMPLETED` 广播 → 若上次状态为"运行中"，自动恢复（需用户首次授权）。
- 前台服务被系统杀死 → 记录 `SERVICE_KILLED`，恢复后按 §5.6 对账。

**FR-10 看板**

必须一屏可见：运行状态灯、环境标识（模拟/实盘）、交易对与周期、当前方向、**杠杆 L**、**保证金占用/使用率**、名义敞口、开仓价与浮动盈亏、权益与峰值权益、当前基础保证金与乘数 mult、`failStreak`、`skipRemaining`、**估算强平距离**、下一次信号判定时间（倒计时）、最近 5 笔交易、权益曲线（日/全周期）、连接延迟。

**FR-14 控制类操作**

| 操作 | 行为 | 二次确认 |
| --- | --- | --- |
| 暂停策略 | 停止接受新信号，持仓保留 | 否 |
| 平仓并停止 | 市价平掉当前仓，进入 FLAT 后停止 | 是（实盘需生物识别） |
| 紧急停止 | 立即撤单 + 平仓 + HALTED，需人工恢复 | 是 |

---

## 八、非功能需求

| 类别 | 指标 |
| --- | --- |
| 时延 | 信号 K 线收盘 → 订单发出 P95 ≤ 2s；订单 → 成交确认 P95 ≤ 3s |
| 可用性 | 单次运行连续 ≥ 7 天无人工干预（Android 主流机型，含锁屏、切网） |
| 自愈 | 强杀进程/重启设备后 ≤ 30s 恢复至正确状态，且无重复下单（验收跑 20 次） |
| 断网 | 断网 ≤ 30min 恢复后可回补缺口，仅对最新收盘 K 线判定，无补单风暴 |
| 耗电 | 前台服务常态功耗目标 ≤ 5%/24h（中端机，WS 长连接 + 事件驱动，禁止高频轮询） |
| 网络 | 弱网自动重连（指数退避 1s→30s 封顶），重连后强制对账一次 |
| 数据 | 明细保留 ≥ 90 天，聚合指标永久保留；导出 CSV/JSON |
| 安全 | 密钥 Keystore 加密 + 生物识别解锁；本地库 SQLCipher；日志脱敏；API Key 无提现权限 + 云端口 IP 白名单 |
| 可观测 | 结构化日志（含 `traceId=barTs`）+ 关键指标（信号数、下单数、失败数、权益、回撤、杠杆、延迟） |
| 合规 | 首启强制风险揭示（合约 + 高杠杆 + 无止损策略特性）；不做收益承诺；用户自担风险 |

---

## 九、数据模型

| 表 | 关键字段 | 说明 |
| --- | --- | --- |
| `profile` | id, name, params_json, is_default, env, created_at | 方案（参数集） |
| `run_session` | id, profile_id, host(phone/cloud), started_at, ended_at, stop_reason | 运行会话 |
| `candle` | inst_id, bar_ts, o,h,l,c,vol, confirm | 主键 (inst_id, bar_ts) |
| `signal_event` | id, session_id, bar_ts, dir, ema_fast, ema_slow, action(trade/skip/cooldown) | 唯一 (session_id, bar_ts) |
| `order_intent` | id, session_id, signal_id, mult, target_margin, eff_margin, lever, notional, contracts, cl_ord_id | 唯一 signal_id |
| `exchange_order` | ord_id, cl_ord_id, state, side, pos_side, sz, px_avg, fee, ts | 交易所镜像 |
| `fill` | trade_id, ord_id, px, sz, fee, fee_ccy, ts, exec_type | 成交明细 |
| `trade` | id, session_id, dir, entry_ts, exit_ts, entry_px, exit_px, qty, notional, margin, lever, gross, fee, funding, net, target_hit | 笔级结算 |
| `position_state` | session_id, dir, contracts, entry_px, notional, margin, lever, liq_px, opened_at | 当前仓快照 |
| `equity_snapshot` | session_id, bar_ts, equity, peak_equity, unrealized, margin_used | 每根 K 线 |
| `bot_event` | id, session_id, type, payload_json, ts | append-only 事件日志 |
| `param_change_log` | id, profile_id, key, old, new, source, ts | 参数变更审计 |
| `alarm` | id, level, code, message, acked | 告警 |

**状态恢复**：`bot_event` 顺序号自增 + 每根 K 线收盘写入 `position_state`/`equity_snapshot` 快照；重启时加载最新快照 + 重放其后事件，再与交易所对账修正。

---

## 十、OKX 对接要点

| 用途 | 接口 |
| --- | --- |
| 时钟 | `GET /api/v5/public/time` |
| 合约规格 | `GET /api/v5/public/instruments?instType=SWAP&instId=ETH-USDT-SWAP`（`ctVal/lotSz/minSz/tickSz`） |
| 杠杆档位 | `GET /api/v5/account/leverage-info`（确认 L 的精度与可用档位） |
| K 线 | `GET /api/v5/market/candles`；WS `business` 频道 `candle15m` |
| 余额 | `GET /api/v5/account/balance?ccy=USDT` |
| 持仓 | `GET /api/v5/account/positions?instId=...`（含 `margin`、`liqPx`） |
| 设杠杆 | `POST /api/v5/account/set-leverage`（`mgnMode=isolated`，每次开仓前调用） |
| 下单 | `POST /api/v5/trade/order`（`tdMode=isolated`，`type=market`） |
| 查单 | `GET /api/v5/trade/order?instId=&clOrdId=` |
| 成交 | `GET /api/v5/trade/fills`；WS `private` 频道 `orders`/`positions` |
| 资金费/账单 | `GET /api/v5/account/bills`（筛 `funding_fee`）、`GET /api/v5/public/funding-rate` |

实现约束：

1. **签名**：`OK-ACCESS-SIGN = base64(HMAC_SHA256(secret, timestamp + method + requestPath + body))`；`timestamp` 为 ISO8601 毫秒 UTC。
2. **限频**：按接口分桶计数（下单类限频最严），超限前主动排队；被 `50011` 拒绝则退避重试。
3. **模拟盘**：全部请求加 `x-simulated-trading: 1`，且需使用 Demo 环境创建的 Key（两套 Key 不可互通）。
4. **不硬编码**合约精度参数，启动时读 `instruments` 并缓存（每日刷新）；杠杆精度读 `leverage-info`。
5. **单向持仓（net）** 为默认；若账户为双向模式，UI 直接提示并要求切换，不做隐式兼容。

---

## 十一、云端部署方案（v1.1）

| 项 | 方案 |
| --- | --- |
| 打包 | `strategy_core` + `okx_adapter` + `runner` → Dart AOT → 多阶段构建 Docker 镜像（< 100MB） |
| 编排 | 单容器 + `docker compose`（runner + postgres + redis + prometheus + web）；支持云主机一键脚本 |
| 选主 | Redis `SET bot:{profileId} NX EX 30` 心跳续约；失主即停机（避免双开） |
| 配置 | 参数走 `profile` 表 + 环境变量（密钥经 KMS/Vault 注入，不落镜像） |
| 部署地 | 与 OKX 接入点就近（东京/新加坡），容器内 NTP 同步 |
| 健康 | `/healthz`（引擎心跳 < 60s）、`/metrics`（Prometheus）、`/version` |
| 控制面 | Flutter Web 复用移动端 UI；手机端退化为远程监控 + 告警接收 |
| 迁移路径 | 手机 → 云端：导出 `profile` JSON + 在云端"接管"，云端对账后手机端自动转只读 |

---

## 十二、安全与风控

1. **密钥最小权限**：仅"读取 + 交易"；云端额外绑定固定出口 IP；建议使用**独立子账户**并只放入策略资金（损失上限 = 该子账户权益）。
2. **双重钳制**：`L ≤ leverageCap(30)` 且 `M_eff ≤ equity × marginUsageCap`；任一被触发都必须落库并告警，禁止静默。
3. **强平距离监控**：`estLiqDist ≈ 1/L − mmr`；低于阈值（默认 3%）按 `liqGuard.action` 处理。高 mult 档位（L≥9x）时该距离已与单根 15m 的极端波动同量级，必须重点告警。
4. **熔断**：权益回撤超阈值 / 连续下单失败 ≥ 5 次 / 强平事件 / 时间漂移 > 1s → `HALTED`，需人工恢复。
5. **双开防护**：`runSession` 全局唯一 + 云端选主锁 + 下单前校验会话有效性。
6. **误操作防护**：实盘切换、平仓、改 `leverageCap`/`marginUsageCap` 需生物识别；关键操作全量审计。
7. **风险揭示**：本策略**无独立止损 + 反向交叉反手 + 加仓即提杠杆（最高 30x）**，连败阶梯会把强平距离压到 ~3%，极端行情存在全额亏损风险；需求文档与产品内均须明示。

---

## 十三、异常与降级矩阵

| 异常 | 检测 | 处理 | 用户可见 |
| --- | --- | --- | --- |
| WS 断连 | ping 超时 20s | 指数退避重连，重连后补缺口 + 对账 | 看板连接状态变黄 |
| `setLeverage` 失败 | 返回码 | 放弃本次信号并告警（不降级下单） | 告警详情含 OKX 原始错误 |
| 下单被拒（余额/杠杆/精度） | 返回码 | 记录原始码；精度类自动纠正后重试 1 次，其余直接告警 | 告警详情含 OKX 原始错误 |
| 查单超时 | 3 次重试失败 | 进入 HALTED，禁止新单，等待人工核对 | 红色横幅 |
| 保证金占用与本地偏差 > 5% | 对账 | 以交易所为准，重算 `M_eff` | 告警 |
| 设备重启/强杀 | 启动检测 | 快照恢复 + 对账 + 仅对最新 K 线判定 | 恢复通知 |
| 网络长时间中断 | > 5min | 保持状态，不补历史交叉 | 告警 |
| 权益不足最小下单 | 下单前校验 | 跳过信号并告警 | 告警 |
| 手动在 App 外改仓/改杠杆 | 对账发现不一致 | 以交易所为准，重算状态，记 `MANUAL_INTERVENTION` | 告警 |
| 被强平 | 成交类型检测 | HALTED + 强提醒 | 强提醒 |
| 系统时间漂移 | 启动/每小时 | 拒绝下单 + 告警 | 红色横幅 |

---

## 十四、可观测性与告警

**核心指标**：信号数/成交数/失败数、达标笔数占比、`failStreak`、当前 mult、当前杠杆 L、保证金使用率、权益与峰值权益、最大回撤、单笔净收益分布、信号→成交延迟、日均运行时长、强平距离百分比。

**告警分级**

| 级别 | 触发示例 | 通道 |
| --- | --- | --- |
| P0 | 强平、连续下单失败、服务被杀、双开冲突、`L` 触及 30x | 本地通知 + Webhook + 强提醒 |
| P1 | 断线 > 5min、`LEVERAGE_CLAMPED`/`MARGIN_CLAMPED`、跳过信号、权益回撤超阈值、强平距离 < 3% | 本地通知 + Webhook |
| P2 | 预热完成、参数变更、达标结算 | 站内消息 |

---

## 十五、测试与验收

### 15.1 单元测试（策略核心，必须 100% 分支覆盖）

| 用例 | 输入 | 期望 |
| --- | --- | --- |
| 金叉开多 | 上根 fast≤slow，本根 fast>slow | 方向 long；`N = M_eff × L`，`L = 3` |
| 相等不算交叉 | 本根 fast==slow | 无信号 |
| 加仓阶梯（杠杆） | failStreak = 0/3/4/7/8/16 | mult = 1.0/1.0/1.5/1.5/2.0/3.0；L = 3/3/4.5/4.5/6/9 |
| 杠杆钳制 | mult = 12（leverage0=3） | L = 30，记 `LEVERAGE_CLAMPED` |
| 保证金截断 | M_target = 15,000，equity = 10,000，cap=100% | M_eff = 10,000，记 `MARGIN_CLAMPED` |
| 达标重置 | 达标成交 | failStreak=0、mult 回 1.0、skipRemaining=20 |
| 跳过计数 | skipRemaining=20，连续 20 次交叉 | 前 20 次均跳过，第 21 次才下单 |
| 基础保证金增长 | peakEquity = 10,000/19,999/20,000/30,000 | baseMargin = 10,000/10,000/14,000/18,000 |
| 精度取整 | N 小于一个 `lotSz` 对应金额 | 跳过信号 + 告警 |
| 净收益达标判定 | 含双边手续费与资金费 | 与手算一致（误差 < 1e-8）；`Δ_min` 与 §5.3 公式一致（3x→2.43%） |

### 15.2 集成 / 现场验收

1. **EMA 一致性**：同一段历史 K 线，本地 EMA 与 TradingView 导出值逐根比对，相对误差 < 1e-6，100% 通过。
2. **模拟盘长跑**：OKX Demo 连续运行 ≥ 72h，信号数 = 下单意图数（无漏单、无重单），日志可完整回放。
3. **杠杆链路**：每次开仓前 `setLeverage` 生效，实测 `positions.margin` 与 `M_eff` 偏差 < 5%。
4. **鲁棒性**：强杀进程 ×20、飞行模式 ×10、重启设备 ×5，恢复后持仓与交易所一致，重复下单 = 0。
5. **后台存活**：锁屏 + 后台 24h，前台服务不被系统杀死；耗电实测记录。
6. **回测报告**：用 2023-01-01 至今天（15m）数据回放，输出：总收益、达标率、最大回撤、平均持仓时长、强平次数、各 mult 档位停留时长、`LEVERAGE_CLAMPED`/`MARGIN_CLAMPED` 次数。

### 15.3 交付物

移动端 APK + 源码仓库 + 参数默认 JSON + 回测报告 + 部署脚本 + 本需求文档。

---

## 十六、里程碑（按交付物划分，不含工期承诺）

| 里程碑 | 交付内容 | 通过标准 |
| --- | --- | --- |
| M1 策略核心 | `strategy_core` 纯逻辑包 + 单元测试 + 本地回测器 | §15.1 全绿，EMA 一致性通过，回测达标率产出 |
| M2 交易所对接 | `okx_adapter`（REST/WS/签名/限频/setLeverage）+ 模拟盘下单闭环 | Demo 环境可自动开平仓，保证金占用核对通过 |
| M3 移动端 MVP | 参数页 + 风险预览 + 看板 + 前台服务 + 告警 + 交易明细 | 模拟盘 72h 长跑通过 |
| M4 实盘灰度 | 实盘切换闸门、生物识别、风控熔断、审计导出 | 小资金实盘跑通，对账无误 |
| M5 云端迁移 | Docker 镜像 + Postgres + Redis 选主 + Web 看板 | 手机↔云端可无缝接管 |

---

## 十七、决策记录与遗留问题

### 17.1 已决策（本期定稿）

| 编号 | 问题 | 结论 | 影响 |
| --- | --- | --- | --- |
| D1 | "基础仓位 10,000 USDT"是名义价值还是保证金 | **保证金**（用户确认） | 目标 7% 为"保证金的 7%"，达标所需价格波动从 7.1% 降至 3x 下约 2.43% |
| D2 | "达标后仓位回基础值，空仓跳过 20 次交叉" | **达标即平仓空仓 + 跳过 20 次交叉事件**，不反手 | 状态机 COOLDOWN 分支；避免高杠杆刚获利立刻反手吐回 |
| D3 | 加仓阶梯是否有上限 | 阶梯不设人为上限，但**被 `L ≤ 30x` 硬钳制**；`maxMult` 默认 10（=30/3），保守可设 3 | 最高档 L=30，强平距离约 3.3% |

### 17.2 遗留问题（不影响开发启动，可在回测后定）

| 编号 | 问题 | 当前处理 | 影响 |
| --- | --- | --- | --- |
| O1 | 7% 净收益目标的实际达标率 | 待 M1 回测产出 | 达标率过低会使 `failStreak` 长期累积，长期运行在高杠杆档位 |
| O2 | `liqGuard` 是否从"告警"升级为"降仓/拦截" | 默认仅告警（尊重"无独立止损"原则） | 升级为"降仓"可显著降低爆仓概率，但会偏离用户原始设定 |
| O3 | 是否需要多交易对并行与独立子账户 | v1 单交易对单实例；**强建议独立子账户** | 权益口径与互斥锁设计 |
| O4 | 资金费在"净收益"中按实际账单还是理论值 | 实盘用 `bills`，模拟用参数 | 影响达标判定精度（8h 计一次，持有越久影响越大） |
| O5 | 基础杠杆 `leverage0` 的取值（默认 3x） | 3x 为设计方建议值：达标需 2.43% 波动，强平距离 33% | `leverage0` 越大，`maxMult` 有效范围越小（30/leverage0） |

---

## 附录 A：默认方案参数（出厂 JSON）

```json
{
  "profileName": "默认方案 · ETH永续EMA25/99",
  "isDefault": true,
  "instrumentId": "ETH-USDT-SWAP",
  "bar": "15m",
  "emaFast": 25,
  "emaSlow": 99,
  "fillTiming": "next_bar_open",
  "env": "demo",
  "initialCapital": 10000,
  "baseMargin": 10000,
  "leverage0": 3.0,
  "targetRatio": 0.07,
  "addTriggerCount": 4,
  "addStepRatio": 0.5,
  "maxMult": 10.0,
  "onTarget": "flat_and_skip",
  "skipCrossCount": 20,
  "exitMode": "reverse_cross_flip",
  "stopLoss": { "enabled": false, "type": "percent", "value": 0 },
  "leverageCap": 30,
  "marginUsageCap": 1.0,
  "marginMode": "isolated",
  "positionMode": "net",
  "growthStep": { "equityStep": 10000, "baseMarginStep": 4000 },
  "cost": { "takerFee": 0.0005, "fundingRate8h": 0.0001, "simSlippage": 0.0002 },
  "profitPolicy": "retain_no_compound_no_reset",
  "liqGuard": { "action": "alert", "minDistancePct": 0.03 },
  "maxDrawdownStop": { "enabled": false, "ratio": 0.3 }
}
```

## 附录 B：单根 K 线的决策伪代码

```python
def on_bar_closed(state, bar, equity, peak_equity):
    state.candles.append(bar)                      # 仅 confirm 的 K 线
    if len(state.candles) < state.warmup_bars:
        return state, None                         # 预热中

    fast, slow = ema(state.candles, 25), ema(state.candles, 99)
    cross = detect_cross(state.last_fast, state.last_slow, fast, slow)   # long / short / none
    state.last_fast, state.last_slow = fast, slow
    intent = None

    # 1) 结算：达标 → 空仓 + 跳过；未达标 → 反手
    if state.pos != FLAT and cross in (LONG, SHORT) and cross != state.pos:
        trade = settle(state.pos)                  # 含手续费/资金费，按 margin 判定达标
        state.trades.append(trade)
        if trade.target_hit:
            state.fail_streak = 0
            state.skip_remaining = 20
            intent = OrderIntent(close_only=True)  # 平仓，不反手
        else:
            state.fail_streak += 1
            intent = OrderIntent(target_dir=cross, reason="flip")

    # 2) 空仓开仓
    if state.pos == FLAT:
        if state.skip_remaining > 0:
            state.skip_remaining -= 1              # 每发生一次交叉消耗一次
        elif cross in (LONG, SHORT):
            intent = OrderIntent(target_dir=cross, reason="open")

    # 3) 统一走仓位计算（§5.3：mult → baseMargin → M_eff → L → N → contracts）
    if intent and not intent.close_only:
        intent.apply(sizing(state, equity, peak_equity))
    return state, intent
```

## 附录 C：建议仓库结构

```text
repo/
├─ apps/mobile/                 # Flutter App（Android 前台服务 / iOS 监控端 / Web 看板复用）
├─ packages/strategy_core/      # 纯 Dart：EMA、状态机、仓位计算、达标判定（零 Flutter 依赖）
├─ packages/okx_adapter/        # REST/WS、签名、限频、setLeverage、模拟盘 header、错误码映射
├─ packages/persistence/        # Drift(SQLite) 与 Postgres 双实现（同一接口）
├─ services/cloud_runner/       # Dart AOT 常驻进程 + /healthz + /metrics
├─ tools/backtest/              # 历史回放 + 报告生成
└─ ops/                         # Dockerfile、compose、Prometheus、部署脚本
```
