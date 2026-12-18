# Central-Slave 休眠与唤醒协议规范

本文定义 Central（主机）与各从机之间基于 SOA 服务接口 `prepare`、`suspend`、`resume` 的休眠唤醒机制。与 `read/write/ioctrl/notify` 一样，这三个操作是 SOA 服务接口，不是节点状态；请求的目标节点由 SOA 目标地址指定，回复返回给请求方。

设计原则：

- 主机是唯一的协调者与决策者，从机是执行者与事件上报者，从机之间不直接调用休眠服务；
- 整条链路只存在“请求、回复、超时”三种事件，不做多阶段确认、多节点就绪汇总或多层兜底；
- 从机协议状态只有一份来源（4.1 状态机），控制协议应答、探测过滤等均以该状态为准；
- 所有请求幂等，重复包和重传不改变协议逻辑。

## 1. 范围与角色

| 节点 | 角色与职责 |
| --- | --- |
| Central | 主机。接收并仲裁休眠/唤醒请求，按目标调用各从机的 `prepare/suspend/resume`，执行自身本地准备、入睡与恢复。 |
| BCM | 从机。检测电源键休眠/唤醒源；`prepare` 后关闭灯光输出；`resume` 后恢复业务。 |
| Display | 从机。`prepare` 后等待显示传输完成、关闭背光并让面板休眠；`resume` 后恢复显示。 |
| MCU | 从机。参与休眠和唤醒，提供车速等休眠仲裁依据。 |
| BMS | 从机。`prepare` 后暂停采集；`resume` 后恢复采集。 |
| HUI | 从机。参与休眠和唤醒状态交互。 |

## 2. 服务接口与目标

| 服务 | service_id | 方向 | 说明 |
| --- | ---: | --- | --- |
| prepare | 324 | 从机 → 主机（休眠请求）；主机 → 从机（执行准备） | 主机收到休眠请求并仲裁通过后，向各从机下发准备请求。 |
| suspend | 325 | 主机 → 从机 | 所有参与节点准备完成后，主机向各从机下发挂起请求。 |
| resume | 326 | 从机 → 主机（唤醒请求）；主机 → 从机（执行恢复或回滚） | 主机接受唤醒请求或放弃休眠时，向目标从机下发恢复请求。 |

约定：

- 所有请求均为单播，SOA 请求携带源节点和目标节点，回复只返回给请求方，请求 payload 中不重复携带目标节点；
- 节点只处理目标地址为自身的请求；目标不是自身时不回复、不改变状态；
- 同一节点同一时刻只允许一轮休眠或唤醒事务，主机负责串行化；
- SOA 请求和回复不携带事务序号，因此每个 payload 都包含请求方生成的 `seq`（U16），回复必须原样回显；
- 从机发起请求时由从机生成 `seq`；主机下发请求时由主机生成 `seq`，**一轮事务内所有下发请求复用同一个 `seq`**，重传也保持同一 `seq`；
- 接收方按 `(source_node, service_id, seq)` 去重：已完成请求重复到达时返回缓存的相同结果，不重复执行本地动作；同一 `seq` 处理中再次到达时返回 `BUSY`。

## 3. 报文格式

所有多字节整数均为小端。字节偏移从 B0 开始。

### 3.1 prepare

| 报文 | B0–B1 | B2 | B3 | 总长 |
| --- | --- | --- | --- | ---: |
| prepare.req | seq | reason (SLEEP_REASON) | — | 3 |
| prepare.rsp | seq | result | reason (RESULT_REASON) | 4 |

从机发给主机的 `prepare.req` 表示休眠请求；主机发给从机的 `prepare.req` 表示执行本地下电准备。

### 3.2 suspend

| 报文 | B0–B1 | B2 | B3 | 总长 |
| --- | --- | --- | --- | ---: |
| suspend.req | seq | reason (SLEEP_REASON) | — | 3 |
| suspend.rsp | seq | result | reason (RESULT_REASON) | 4 |

### 3.3 resume

| 报文 | B0–B1 | B2 | B3 | 总长 |
| --- | --- | --- | --- | ---: |
| resume.req | seq | wake_source (WAKE_SOURCE) | reason (SLEEP_REASON) | 4 |
| resume.rsp | seq | result | reason (RESULT_REASON) | 4 |

回滚本轮的 `resume.req` 中 `wake_source` 填 `00`，`reason` 填 `03`（主机请求）。

### 3.4 result 结果码

| 结果码 | 符号名 | 含义 |
| --- | --- | --- |
| 00 | OK | 成功 / 接受 |
| 01 | UNSUPPORTED | 不支持该操作 |
| 02 | INVALID | 请求格式或参数无效 |
| 03 | STATE | 当前状态不允许执行 |
| 04 | UNAVAILABLE | 资源或数据当前不可用 |
| 05 | FAILED | 执行失败 |
| 06 | TIMEOUT | 超时 |
| 07 | BUSY | 忙，当前有操作正在进行 |
| 08 | REJECTED | 拒绝 |

`resume.rsp` 的语义按请求方向区分：

- 主机回复从机发来的唤醒请求时，`result=00` 表示接受并开始唤醒协调，非 `00` 表示拒绝（整网保持休眠），原因见 B3；
- 从机回复主机下发的 `resume.req` 时，`result=00` 表示本地恢复成功并进入 `READY`，非 `00` 表示恢复失败或拒绝并保持 `SUSPENDED`，原因见 B3。

### 3.5 SLEEP_REASON

| 值 | 含义 |
| --- | --- |
| 00 | 无 |
| 01 | 用户请求（如 BCM 电源键） |
| 02 | 本地休眠源 |
| 03 | 主机请求 |
| 04 | 其他 |

### 3.6 WAKE_SOURCE

| 值 | 含义 |
| --- | --- |
| 00 | 无 |
| 01 | 本地输入唤醒（按键/GPIO） |
| 02 | RTC 定时器唤醒 |
| 03 | 远端节点唤醒 |
| 04 | 总线活动唤醒 |
| 05 | 其他 |

### 3.7 RESULT_REASON

| 值 | 符号名 | 含义 |
| --- | --- | --- |
| 00 | NONE | 无 |
| 01 | PREPARE_TIMEOUT | prepare 超时 |
| 02 | PREPARE_FAILED | prepare 硬件失败 |
| 03 | PREPARE_BUSY | prepare 忙 |
| 04 | SUSPEND_TIMEOUT | suspend 超时 |
| 05 | SUSPEND_FAILED | suspend 执行失败 |
| 06 | LOW_BATTERY | resume 被拒绝：电量低 |
| 07 | FAULT | resume 被拒绝：故障 |
| 08 | NOT_READY | resume 被拒绝：未就绪 |
| 09 | BUSY | 忙 |
| 0A | NOT_ALLOWED | 不允许唤醒 |
| 0B | VEHICLE_MOVING | 主机拒绝休眠：车辆未停稳 |
| 0C | NOT_AUTHORIZED | 主机拒绝唤醒：未授权 |
| 0D | INVALID_STATE | 状态不允许 |
| 0E | OTHER | 其他 |

## 4. 从机设计

### 4.1 状态与转换

从机只维护一套主状态；`WORKING`（`02`）为主机保留，不作为从机状态。

| 编码 | 状态 | 控制协议应答 | 休眠服务 |
| --- | --- | --- | --- |
| 00 | UNCONNECTED | 仅应答 `read 00/01`、`ioctrl 00`，其余返回 `03` | 不处理 |
| 01 | READY | 应答 `read 00/01`、`ioctrl 00`、`write 00` | 处理 |
| 03 | PREPARING | 应答 `read 00/01`、`ioctrl 00`、`write 00`，其余返回 `03` | 处理 |
| 04 | PREPARED | 不回复 | 仅休眠服务 |
| 05 | SUSPENDING | 不回复 | 仅休眠服务 |
| 06 | SUSPENDED | 不回复 | 仅休眠服务 |
| 07 | RESUMING | 不回复 | 仅休眠服务 |

状态转换：

```text
UNCONNECTED --ioctrl 00--> READY
READY --prepare.req--> PREPARING --完成--> PREPARED
PREPARING --失败/超时--> READY（回滚本地准备）
PREPARING | PREPARED --resume.req--> READY（回滚，回复 OK）
PREPARED --suspend.req--> SUSPENDING --完成--> SUSPENDED
SUSPENDING --失败/超时--> READY（回滚挂起动作）
SUSPENDED --resume.req--> RESUMING --成功--> READY
                                    --失败--> SUSPENDED
```

休眠服务各状态下的处理规则：

| 当前状态 | prepare.req | suspend.req | resume.req |
| --- | --- | --- | --- |
| READY | 进入 PREPARING | 回复 `STATE(03)`，原因 `INVALID_STATE` | 幂等回复 `OK` |
| PREPARING | 回复 `BUSY(07)`，不重启流程 | 回复 `STATE(03)` | 回滚本地准备，成功回复 `OK` 回 READY，失败回复 `REJECTED` 保持原状态 |
| PREPARED | 幂等回复 `OK` | 进入 SUSPENDING | 回滚本地准备，成功回复 `OK` 回 READY |
| SUSPENDING | 回复 `BUSY(07)` | 回复 `BUSY(07)` | 回滚挂起动作，成功回复 `OK` 回 READY，失败回复 `REJECTED` 回 READY 或保持原状态（以回滚结果为准） |
| SUSPENDED | 回复 `STATE(03)`，原因 `INVALID_STATE` | 幂等回复 `OK` | 进入 RESUMING，成功回复 `OK` 回 READY，失败回复 `REJECTED`+原因并保持 SUSPENDED |
| RESUMING | 回复 `BUSY(07)` | 回复 `BUSY(07)` | 同 `seq` 返回缓存结果，不同 `seq` 回复 `BUSY(07)` |
| UNCONNECTED | 不处理（不回复） | 不处理 | 不处理 |

PREPARED 及之后的休眠状态不回复任何控制协议请求（`read`、`write`、`ioctrl`、`notify`），仅处理端口 `324`、`325`、`326` 的休眠服务请求。

### 4.2 本地动作与回滚

从机将本地硬件行为封装为四个动作，与协议状态机解耦：

| 动作 | 触发时机 | 说明 |
| --- | --- | --- |
| prepare | 进入 PREPARING | 停止采集/输出、等待传输完成、关闭灯光或背光等，准备断电。 |
| suspend | 进入 SUSPENDING | 完成最终挂起（关闭外设电源、进入硬件停振/低功耗），保留总线唤醒与接收能力。 |
| resume | 进入 RESUMING | 恢复外设，清除开机、业务与 ioctl 状态并停止心跳（等同 `write 00=00`），保留连接状态（`READY`），等待主机重新 `write 00=01` 开机。 |
| rollback | PREPARING/PREPARED/SUSPENDING 收到 `resume.req` | 撤销 prepare 或 suspend 已做的本地动作，恢复可工作状态。 |

动作要求：

- 每个动作均须在对应期限内完成或失败：prepare 5 s，suspend 2 s，resume 2 s；
- 超出期限视为失败：从机必须回复 `TIMEOUT(06)` 并附对应原因（`PREPARE_TIMEOUT`/`SUSPEND_TIMEOUT`），随后回滚并回到 `READY`；
- 硬件失败时立即回复 `FAILED(05)` 并附原因（`PREPARE_FAILED`/`SUSPEND_FAILED`），随后回滚并回到 `READY`；
- 无本地动作的节点视为动作立即成功；
- 动作需幂等，重复执行不破坏已生效状态。

### 4.3 从机发起请求与重传

- 检测到休眠源的从机向主机发送 `prepare.req(seq, reason)`，按约 300 ms 周期重传同一报文（同一 `seq`），直到收到 `prepare.rsp` 或 1 s 超时；超时则放弃本次请求，不改变自身状态；
- 检测到唤醒源的从机向主机发送 `resume.req(seq, wake_source, reason)`，按约 300 ms 周期重传同一报文（同一 `seq`），直到收到 `resume.rsp` 或 3 s 超时；主机可能处于平台低功耗唤醒途中，因此在收到回复前不得停止重传；
- 收到 `resume.rsp(OK)` 表示主机已接受唤醒，从机保持 `SUSPENDED` 并等待主机下发的 `resume.req`；收到非 `00` 回复表示被拒绝，保持 `SUSPENDED`；
- 从机在 `READY` 等待主机 `prepare.req` 期间，若主机已回复 `prepare.rsp(OK)`，则继续等待；若本轮被放弃，从机始终未进入 `PREPARING`，无需额外处理。

### 4.4 非目标唤醒与 2 s 重试

`suspend` 状态必须保留总线接收或唤醒中断能力。从机处于 `SUSPENDED` 时被总线活动等非目标唤醒源硬件唤醒的处理：

1. 不得因此进入 `READY` 或发送任何正常业务报文，协议状态保持 `SUSPENDED`；
2. 在内部进入约 300 ms 的监听窗口（该窗口不是协议状态），只接收不主动发送，检查是否存在目标为自身的 `resume.req`；
3. 有目标 `resume.req`：立即取消监听窗口，按 4.1 进入 `RESUMING` 处理；
4. 没有目标 `resume.req`：清除或确认本次唤醒事件后重新进入硬件休眠；
5. 若持续被非目标总线活动唤醒，按 2 s 周期重试重新进入休眠，重试周期加入 0–200 ms 的随机抖动，避免多节点同时唤醒造成总线拥塞；
6. 2 s 重试等待期间收到目标为自身的 `resume.req`，立即取消重试并处理 resume。

## 5. 主机设计

### 5.1 事务状态

主机只维护一个休眠/唤醒事务状态机，各阶段仅为主机内部实现，不作为协议状态：

| 内部阶段 | 含义 |
| --- | --- |
| IDLE | 正常运行，无休眠事务 |
| PREPARE | 休眠准备收集阶段 |
| SUSPEND | 挂起收集阶段 |
| SLEEPING | 平台低功耗中 |
| RESUME | 唤醒/回滚收集阶段 |

主机用一张节点表统一管理参与从机的阶段、截止时间与结果（目标节点、是否必需、当前阶段、deadline、result、reason），每个周期检查事务总超时和节点终态，不做逐节点回调状态机。

### 5.2 参与节点

- 休眠事务的参与节点为**在线且处于 READY 的从机**（含触发者），离线或未连接节点不参与，休眠不改变其状态；参与节点唤醒后按新一轮状态机处理，主机重新探测、连接并下发 `write 00=01` 开机；
- 每个节点可配置为必需或可选：必需节点在休眠和唤醒中失败会影响整轮决策，可选节点拒绝仅记录降级原因；
- `prepare`、`suspend` 阶段主机向全部参与节点并发下发；`resume` 阶段主机按唤醒策略选择目标，但发起本次唤醒的从机必须包含在目标中。

### 5.3 仲裁

主机只在两处做仲裁，由应用/板级策略实现：

- 休眠仲裁：MCU 车速是否满足停稳判据、是否存在更高优先级的唤醒/运行请求、主机是否已处于其他事务；不通过时回复 `prepare.rsp(REJECTED, VEHICLE_MOVING/其他原因)`，主机自身发起的休眠则不执行；
- 唤醒仲裁：整网唤醒条件（如蓝牙钥匙授权结果、电量状态）；不通过时回复 `resume.rsp(REJECTED, NOT_AUTHORIZED/LOW_BATTERY/其他原因)`，整网保持休眠。

### 5.4 休眠流程

1. 主机收到从机 `prepare.req` 后进行休眠仲裁：不通过立即回复 `REJECTED`；通过则先回复发起方 `prepare.rsp(OK)`，进入 `PREPARE`。主机自身策略/定时器也可主动发起休眠，直接进入 `PREPARE`。
2. `PREPARE` 阶段：主机执行本地准备（保存数据、停止非通信外设），但不得关闭协调所需的通信能力；同时向所有参与节点发送 `prepare.req(seq, reason)`。
3. 主机等待全部 `prepare.rsp`，上限 5.5 s；对超时未回复的节点使用同一 `seq` 补发一次 `prepare.req`，仍失败则进入回滚；
4. 全部 `prepare.rsp(OK)` 后，主机进入 `SUSPEND`，向所有已 `PREPARED` 的节点发送 `suspend.req(seq, reason)`；
5. 主机等待全部 `suspend.rsp`，上限 2.5 s；任一节点失败或超时，主机不得直接重发 `suspend.req`，进入回滚；
6. 全部 `suspend.rsp(OK)` 后，主机执行本地挂起（停止蓝牙、CAN 待机）并进入平台低功耗，阶段置为 `SLEEPING`；
7. 主机平台无法入睡时，恢复本地资源并进入回滚。

回滚：主机进入 `RESUME`（目的为回滚），停止本轮后续阶段，向所有已 `PREPARING` 及之后的节点发送 `resume.req(seq, wake_source=00, reason=主机请求)`，等待回复上限 2.5 s；收集完成后回到 `IDLE`。回滚完成后各参与节点回到 `READY`。

### 5.5 唤醒流程

1. 主机收到从机 `resume.req`（或主机本地唤醒源触发）后，先恢复本地必要资源（通信、时钟、显示等），再进行唤醒仲裁；
2. 仲裁不通过：立即回复发起方 `resume.rsp(seq, REJECTED, 原因)`，整网保持休眠，主机按本地策略继续等待或再次进入低功耗；
3. 仲裁通过：立即回复发起方 `resume.rsp(seq, OK)` 表示接受，进入 `RESUME`，向目标从机（处于 `SUSPENDED` 的发起方必须包含在内）分别发送 `resume.req(seq, wake_source, reason)`；
4. 目标从机进入 `RESUMING` 执行本地恢复；成功回复 `resume.rsp(OK)` 并进入 `READY`，失败或拒绝回复 `resume.rsp(REJECTED, 原因)` 并保持 `SUSPENDED`；
5. 主机等待目标节点回复，上限 2.5 s；必需节点失败时用同一 `seq` 重试一次，仍失败则记录故障并按本地策略处理（对已恢复节点走正常休眠流程或降级运行）；可选节点拒绝记录原因后其余节点继续工作；
6. 必需节点全部成功、唤醒协调完成后，主机回到 `IDLE`；
7. 主机回到 `IDLE` 后按新一轮流程重新探测、连接各节点并下发 `write 00=01` 开机，节点进入 `WORKING` 后重新下发 ioctl 配置。

`resume` 成功后从机从 `RESUMING` 回到 `READY`，保留连接状态但清除开机、业务与 ioctl 状态并停止心跳（等同 `write 00=00`，心跳计数清零）；主机唤醒协调完成后重新下发 `write 00=01` 开机，从机启动心跳（首帧计数为 1），节点进入 `WORKING` 后主机重新下发 ioctl 配置。

### 5.6 并发、优先级与异常

```text
resume（唤醒/回滚） > prepare（休眠协商） > suspend（挂起执行） > 本地 2 s 休眠重试
```

- 主机同一时刻只允许一轮休眠/唤醒事务；
- 事务进行中（`PREPARE`/`SUSPEND`）收到有效 `resume.req` 时，唤醒优先：主机接受并转入 `RESUME`，本轮休眠作废并对已触达节点执行回滚；
- 事务进行中收到新的 `prepare.req`：回复 `BUSY(07)`，原因 `BUSY(09)`；
- `RESUME` 进行中收到 `prepare.req` 或新的 `resume.req`：回复 `BUSY(07)`；
- 主机在休眠协调及休眠期间不发起节点探测，唤醒恢复并回到 `IDLE` 后恢复探测。

### 5.7 休眠与唤醒时序示意

```mermaid
sequenceDiagram
    participant S as 触发/参与从机
    participant H as Central
    S->>H: prepare.req(seq, reason)
    H-->>S: prepare.rsp(OK)（仲裁通过）
    H->>S: prepare.req(seq, reason)
    S-->>H: prepare.rsp(OK/TIMEOUT/FAIL)
    alt 全部 prepare OK
        H->>S: suspend.req(seq, reason)
        S-->>H: suspend.rsp(OK/FAIL)
        H->>H: 本地挂起并睡眠
    else 失败或超时
        H->>S: resume.req(seq, 00, 主机请求) 回滚
        S-->>H: resume.rsp(OK)
        H->>H: 回到 IDLE
    end
```

```mermaid
sequenceDiagram
    participant W as 唤醒从机（发起方）
    participant H as Central
    participant T as 其他目标从机
    W->>H: resume.req(seq, wake_source, reason)（约 300 ms 重传）
    alt 仲裁拒绝
        H-->>W: resume.rsp(REJECTED, NOT_AUTHORIZED/...)
    else 仲裁通过
        H-->>W: resume.rsp(OK) 立即接受
        H->>T: resume.req(seq, wake_source, reason)
        H->>W: resume.req(seq, wake_source, reason)
        T-->>H: resume.rsp(OK/REJECTED)
        W-->>H: resume.rsp(OK/REJECTED)
        H->>H: 必需节点全部 OK 后回到 IDLE
    end
```

## 6. 时序参数

| 参数 | 值 | 说明 |
| --- | ---: | --- |
| 从机 prepare 动作上限 | 5 s | 超时必须回复 `TIMEOUT` 和 `PREPARE_TIMEOUT` |
| 主机等待 prepare 回复上限 | 5.5 s | 为从机 5 s 期限留通信余量 |
| 从机 suspend 动作/回复上限 | 2 s | 超时回复 `TIMEOUT` 和 `SUSPEND_TIMEOUT` |
| 主机等待 suspend 回复上限 | 2.5 s | 正常流程应明显小于 2 s |
| 从机 resume 动作/回复上限 | 2 s | 超时回复 `TIMEOUT` |
| 主机等待 resume 回复上限 | 2.5 s | |
| 主机回复唤醒发起方上限 | 3 s（可配置） | 不含主机蓝牙授权等仲裁等待 |
| 从机请求重传周期 | 约 300 ms | 使用同一 `seq` |
| 从机 prepare 请求超时 | 1 s | 超时放弃本次请求 |
| 从机 resume 请求超时 | 3 s | 主机唤醒延迟可能较长 |
| 非目标唤醒监听窗口 | 约 300 ms | 仅内部行为，不是协议状态 |
| 非目标唤醒后休眠重试周期 | 2 s + 0–200 ms 抖动 | |

## 7. 待确认项

1. 必需节点与可选节点名单，以及必需节点 `resume` 重试仍失败后的默认策略（整网回滚或降级运行）；
2. 从机 `suspend` 状态下的总线唤醒过滤能力，确保总线持续活动时不会频繁自旋；
3. HUI 节点作为可选节点参与休眠与唤醒，本地 prepare/suspend/resume 动作由 HUI 侧实现；业务操作协议另行定义。
