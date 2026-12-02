[Uploading Sahara协议公版百科_v2-v3.md…]()
# Sahara# Qualcomm Sahara 协议公版百科（2.x / 3.x / 9008 / 900E）

> 资料范围：仅使用公开互联网资料——Linux 内核邮件列表中的 Sahara 协议规范补丁、开源驱动/工具源码、XDA 与公开技术博客；不使用第三方 OEM 售后知识库。  
> 证据标注：`[规范]` = 内核协议文档补丁；`[实现]` = 开源源码事实；`[社区]` = XDA/GitHub/第三方实测。  
> 本文不包含任何特定设备的私有经验、私有错误码或内部操作规则。

---

## 0. 先分清五个容易被混为一谈的概念

| 概念 | 正确理解 | 常见误解 | 依据 |
|---|---|---|---|
| Sahara 与 Firehose | Sahara 负责早期握手、把 programmer/镜像搬到目标内存；Firehose 是 programmer 运行后的 XML 存储读写协议。Sahara 本身明确不做认证/校验。 | 把“Sahara 镜像上传成功”当成已经能读写分区。 | `[规范][S1][S2]`；Sahara→Firehose 切换见 `[实现][S6][S9]` |
| 9008 与 900E | 9008 是 EDL/QDLoader/Download 的常见 USB 身份；900E 是 crash dump / RAM dump / memory debug 的常见身份，仍可通过 Sahara 提供内存段。二者都是 Sahara 外围的枚举行为，不是 Sahara 协议字段；PID 只是线索，阶段应以 USB 接口签名与 HELLO 的 `mode` 判断。 | 把某个 PID 固定等同于某个协议阶段，或把 9008 直接等同于 Firehose、把 900E 理解成“没有 Sahara”。 | `[规范][S1]`；`[实现][S8][S9][S32][S33]`；`[社区][S7][S35][S36]`；见 10.4 |
| 协议版本字段 vs 功能最低版本 | HELLO 中的 `version` 是设备声明的协议版本；源码里的 `2.0/2.1/2.5/2.8/2.9/3.0` 是各命令首次引入的最低协议版本。 | 看到 `0x12` 就判 v3。`0x12` 实际标为 2.8。 | `[规范][S1]` HELLO 字段；版本宏 `[实现][S3][S8]` |
| 32/64 位镜像 vs 32/64 位命令 | programmer/ELF 位数、SoC 位数、`0x12` 的 64 位字段、v3 命令模式是四件不同的事。 | 看到 `64-Bit mode detected` 或 `0x12` 就判 v3。 | `[实现][S4][S6][S8]`；v3 行为 `[社区][S7][S13]` |
| 公开协议 vs 厂商扩展 | 内核文档的 client command 只列 `0x08/0x09`，且没有定义封闭范围；不同实现各自扩展或裁减。错误码表也分别止于 `0x26`、`0x28` 或 `0x30` 且名称不一致。 | 把未列出的 client command 或状态值当成标准全集。 | `[规范][S1]` client 表；libopenpst `[S4]`；bkerler `[S5]`；qdl `[S8]`；qdlrs `[S23]`；见 4 / 10.9 |

---

## 1. 协议定位与边界

Sahara 协议规范补丁开头明确写道：

> Sahara 协议主要用于通过简化的数据传输机制在 host 与 target 之间传送软件镜像；但协议本身**不支持 authentication/validation**，这超出协议范围。 `[规范][S1][S2]`

因此分层关系是：

```text
Boot ROM / PBL
  ├─ 暴露早期 USB 通道
  ├─ 运行 Sahara：HELLO → READ_DATA/RAW_DATA → END_IMAGE_TX/DONE
  ├─ 在启动链层面校验 programmer 签名/公钥哈希（不是 Sahara 报文字段）
  └─ 校验通过后跳入 programmer → 后续 Firehose XML 阶段
```

关键推论：Sahara 层只负责“把字节按要求送过去”；loader 是否被接受，取决于启动链/签名体系，而不是 Sahara 自己 `[社区][S12]`。因此，9008/900E 是 USB 枚举层的外围身份，不是 Sahara 报文或 mode 字段；具体证据链见 10.4。

### 1.1 两类包

```text
Command packet
+-------------+---------------+-------------------------------+
| Command ID  | Packet length | Optional fields（可无）        |
|   4 bytes   |   4 bytes     |                               |
+-------------+---------------+-------------------------------+

Data packet
+---------------------------------------------------------------+
| RAW Data（无 Sahara 包头，长度由前一条请求指定）                 |
+---------------------------------------------------------------+
```

所有整数均为 little-endian `[规范][S1]`、`[实现][S3][S4][S8]`。

### 1.2 四种 mode

| Mode | 值 | 含义 | host 动作 |
|---|---:|---|---|
| `IMAGE_TX_PENDING` | `0x0` | 还有镜像要传 | 回 HELLO_RESP，等待 READ_DATA；DONE_RESP=pending 时准备下一次 HELLO |
| `IMAGE_TX_COMPLETE` | `0x1` | 镜像传完 | 回 HELLO_RESP，最终 DONE_RESP=complete 后退出 |
| `MEMORY_DEBUG` | `0x2` | 内存调试/dump | 读取 memory table，再逐 region 读内存 |
| `COMMAND` | `0x3` | 命令模式 | 等 CMD_READY，再发 CMD_EXEC 系列命令 |

`0x0` 和 `0x1` 的差别是“传完后是否还要下一张镜像”，不是“能不能传镜像” `[规范][S1]`。

---

## 2. 报文结构：规范文本与实现事实

### 2.1 命令全景表 0x00–0x14

最低版本来自 `qaic`/`qdl` 的宏注释 `[实现][S3][S8]`；字段与方向来自规范补丁 `[规范][S1]` 与 libopenpst `[S4]`。

| ID | 名称 | 方向 | 整包长度 | 最低版本 | 场景 |
|---:|---|---|---:|---:|---|
| `0x00` | Invalid | — | — | — | 非法/保留 |
| `0x01` | HELLO | Target→Host | 48B / `0x30` | 1.0 | 会话开始、版本协商、声明 mode 与 max packet len |
| `0x02` | HELLO_RESP | Host→Target | 48B | 1.0 | 主机确认/status/选择 mode |
| `0x03` | READ_DATA | Target→Host | 20B | 1.0 | 32 位镜像段请求 |
| `0x04` | END_IMAGE_TX | Target→Host | 16B | 1.0 | 一张镜像结束，或携带失败状态 |
| `0x05` | DONE | Host→Target | 8B | 1.0 | 主机确认单张镜像结束 |
| `0x06` | DONE_RESP | Target→Host | 12B | 1.0 | pending / complete |
| `0x07` | RESET | Host→Target | 8B | 1.0 | 请求整机复位 |
| `0x08` | RESET_RESP | Target→Host | 8B | 1.0 | 复位前确认 |
| `0x09` | MEMORY_DEBUG | Target→Host | 16B | 2.0 | 给出 32 位内存表地址/长度 |
| `0x0A` | MEMORY_READ | Host→Target | 16B | 2.0 | 按 32 位地址读内存 |
| `0x0B` | CMD_READY | Target→Host | 8B 空包 | 2.1 | 命令模式就绪；libopenpst 的 12B 是历史例外，见 10.6 |
| `0x0C` | CMD_SWITCH_MODE | Host→Target | 12B | 2.1 | 切 mode |
| `0x0D` | CMD_EXEC | Host→Target | 12B | 2.1 | 执行 client command |
| `0x0E` | CMD_EXEC_RESP | Target→Host | 16B | 2.1 | 返回 client_cmd 与响应长度 |
| `0x0F` | CMD_EXEC_DATA | Host→Target | 12B | 2.1 | 主机请求取回 RAW 响应 |
| `0x10` | MEMORY_DEBUG_64 | Target→Host | 24B | 2.5 | 64 位内存表地址/长度 |
| `0x11` | MEMORY_READ_64 | Host→Target | 24B | 2.5 | 64 位地址内存读 |
| `0x12` | READ_DATA_64 | Target→Host | 32B | **2.8** | 64 位 image_id/offset/length 请求 |
| `0x13` | RESET_STATE_MACHINE | Host→Target | 8B | 2.9 | 只重置 Sahara 状态机，不重启目标 |
| `0x14` | WRITE_DATA | Target→Host | 24B | **3.0** | 目标向主机写数据 |

> 注：本列版本号全部出自实现侧宏/枚举注释 `[实现][S3][S8]`，规范 v1–v8 正文未标任何命令的最低协议版本；其中 `0x14` 的"3.0"另见 9.1 的实现覆盖对照。

### 2.1.1 命令 → 偏移表 / 证据链索引

第 2 章保留命令总览；完整偏移表见第 3 章对应小节，各小节首行标注协议版本，最低版本列出处见 2.1 注。与第 10 章及 9.1 工程实现补充相关的命令在下表中标出。

| ID | 名称 | 最低版本 | 完整偏移表 | 工程补充/证据链 |
|---:|---|---:|---|---|
| `0x00` | Invalid | — | 无；不是有效协议包 | — |
| `0x01` | HELLO | 1.0 | 3.1 | 10.1 |
| `0x02` | HELLO_RESP | 1.0 | 3.2 | 10.2 / 10.3 |
| `0x03` | READ_DATA | 1.0 | 3.3 | — |
| `0x04` | END_IMAGE_TX | 1.0 | 3.4 | — |
| `0x05` | DONE | 1.0 | 3.5 | — |
| `0x06` | DONE_RESP | 1.0 | 3.5 | — |
| `0x07` | RESET | 1.0 | 3.6 | — |
| `0x08` | RESET_RESP | 1.0 | 3.6 | — |
| `0x09` | MEMORY_DEBUG | 2.0 | 3.7 | — |
| `0x0A` | MEMORY_READ | 2.0 | 3.7 | — |
| `0x0B` | CMD_READY | 2.1 | 3.8 | 10.6 |
| `0x0C` | CMD_SWITCH_MODE | 2.1 | 3.8 | — |
| `0x0D` | CMD_EXEC | 2.1 | 3.8；client command 见 4 | 10.9 |
| `0x0E` | CMD_EXEC_RESP | 2.1 | 3.8 | — |
| `0x0F` | CMD_EXEC_DATA | 2.1 | 3.8 | — |
| `0x10` | MEMORY_DEBUG_64 | 2.5 | 3.7 | 10.8 |
| `0x11` | MEMORY_READ_64 | 2.5 | 3.7 | 10.8 |
| `0x12` | READ_DATA_64 | 2.8 | 3.3 | — |
| `0x13` | RESET_STATE_MACHINE | 2.9 | 3.9 | — |
| `0x14` | WRITE_DATA | 3.0 | 3.10 | 9.1 |

### 2.2 HELLO：固定 48 字节

内核规范与主流实现一致：HELLO 固定 48 字节（`0x30`，12 个 little-endian `uint32`，末尾 6 个 `Reserved for future use`）`[规范][S1]`。偏移表见 3.1，实现清单与证据链见 10.1；所谓 52B 属于 32 位内存表条目，不是 HELLO 长度。

### 2.3 HELLO_RESP：48 字节，`0x10` 为 status，reserved 值按兼容情景处理

HELLO_RESP 固定 48 字节，offset `0x10` 的协议语义是 `status`，成功时写 0 `[S1][S3][S4][S8][S19][S20]`。偏移表见 3.2；`max_cmd_len` 历史残留与 reserved 三条兼容路线的证据链见 10.2 / 10.3。

### 2.4 镜像请求：0x03 与 0x12

READ_DATA 为 20B，READ_DATA_64 为 32B（`0x12` 三个字段均为 u64）；`0x12` 是 2.8 引入，不是 v3 专属 `[实现][S3][S8]`，在 v3 设备上按 32 位解析会得到荒唐长度 `[社区][S12]`。偏移表见 3.3。

### 2.5 内存调试：0x09/0x0A 与 0x10/0x11

32 位 MEMORY_DEBUG/MEMORY_READ 包为 16B，64 位版本把地址与长度扩为 u64、包长 24B `[规范][S1]`、`[实现][S3][S8]`。偏移表见 3.7；内存表条目 32 位常见 52B、64 位常见 64B，libopenpst 的 64 位请求字段宽度是实现缺陷——证据链见 10.8 `[S4][S8][S23][S5]`。

---

## 3. 逐命令说明与应用场景

本章是完整偏移表正文；第 2 章保留命令总览，第 10 章保留工程实现补充证据链。

### 3.1 `0x01` HELLO

协议版本：v1.0。

**偏移表**：

| 偏移 | 字段 | 说明 |
|---:|---|---|
| `0x00` | command | `0x01` |
| `0x04` | length | `0x30` |
| `0x08` | version | 协议版本 |
| `0x0C` | version_compatible | 最低兼容版本 |
| `0x10` | max_command_packet_length | 目标命令包缓冲上限 |
| `0x14` | mode | 期望模式 |
| `0x18`–`0x2F` | reserved[6] | 保留 |

**场景**：目标主动发起会话；`0x13` 重置状态机后也会重发 `[规范][S1]`。

**处理要点**：

- host 必须先校验 `version` 与 `version_compatible`；不兼容时规范建议发 RESET `[S1]`。
- `max_command_packet_length` 限制 host 命令包大小。
- `mode` 决定后续流程。

---

### 3.2 `0x02` HELLO_RESP

协议版本：v1.0。

**偏移表**：

| 偏移 | 字段 | 说明 |
|---:|---|---|
| `0x00` | command | `0x02` |
| `0x04` | length | `0x30` |
| `0x08` | version | 主机协议版本 |
| `0x0C` | compatible / min_version | 最低兼容版本 |
| `0x10` | status | `0` 表示成功 |
| `0x14` | mode | 目标要执行的模式 |
| `0x18`–`0x2F` | reserved[6] | 保留字段；具体值按兼容情景处理 |

**场景**：host 应答并选择 mode。

**要点**：

- `offset 0x10` 是 `status`，成功时写 0，即 `SAHARA_STATUS_SUCCESS` `[S1][S3][S4][S8][S19][S20]`。
- `qdl` 构造：`version=SAHARA_VERSION(2)`、`compatible=1`、`status=0`、`mode=请求的 mode` `[S8]`。
- 即使设备 HELLO 报 v3，许多 host 实现仍回 `version=2` 并能工作；v3 行为由设备侧决定 `[S8][S13]`。

---

### 3.3 `0x03` / `0x12` READ_DATA

协议版本：`0x03 READ_DATA` 为 v1.0；`0x12 READ_DATA_64` 为 v2.8。

**场景**：上传 programmer 的主循环。目标先请求 ELF header，再请求 program headers，再按段请求内容；host 只需按 offset/length 返回裸数据 `[社区][S12]`。

**READ_DATA 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x03 READ_DATA` |
| `0x04` | 4B | length | `0x14` |
| `0x08` | 4B | image_id | 目标请求的镜像 ID |
| `0x0C` | 4B | offset | host 应从该镜像偏移开始返回数据 |
| `0x10` | 4B | length | host 应返回的数据长度 |

**READ_DATA_64 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x12 READ_DATA_64` |
| `0x04` | 4B | length | `0x20` |
| `0x08` | 8B | image_id | 64 位镜像 ID |
| `0x10` | 8B | offset | host 应从该镜像偏移开始返回数据 |
| `0x18` | 8B | length | host 应返回的数据长度 |

`qdl` 的行为 `[S8]`：

- 校验 `pkt->length == 0x14`（或 READ_DATA64 的 `0x20`）
- 校验 image index 存在
- 校验 `offset <= image->len` 且 `len <= image->len - offset`
- 用 `qdl_write()` 发送 RAW 数据

bkerler/edl 的 image_id 推断规则 `[S6]`：

```text
0x07 → nandprg
0x0B → enandprg
>=0x0C → firehose
```

---

### 3.4 `0x04` END_IMAGE_TX

协议版本：v1.0。

**结构**：image_id@0x08，status@0x0C，共 16B `[S1][S4]`。

**偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x04 END_IMAGE_TX` |
| `0x04` | 4B | length | `0x10` |
| `0x08` | 4B | image_id | 被传输镜像的 ID |
| `0x0C` | 4B | status | 成功或错误码 |

**场景**：

- status=0：单张镜像正常结束
- status!=0：签名/哈希/ELF/状态错误，搬运失败

第三方抓包显示：镜像段全部被成功请求并消费后，ROM 才在 END_TRANSFER 返回 `0x21 HASH_TABLE_AUTH_FAILURE`，说明错误发生在签名校验层而非分包层 `[社区][S12]`。

---

### 3.5 `0x05` DONE / `0x06` DONE_RESP

协议版本：`0x05 DONE` 与 `0x06 DONE_RESP` 均为 v1.0。

**DONE**：8B，仅 header，host 收到成功的 END_IMAGE_TX 后发送 `[S1]`。

**DONE 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x05 DONE` |
| `0x04` | 4B | length | `0x08` |

**DONE_RESP**：12B，status@0x08：

| 值 | 含义 |
|---:|---|
| `0` | PENDING，还要下一张镜像/下一轮 HELLO |
| `1` | COMPLETE，协议结束 |

**DONE_RESP 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x06 DONE_RESP` |
| `0x04` | 4B | length | `0x0C` |
| `0x08` | 4B | image_tx_status | `0=PENDING`，`1=COMPLETE` |

`qdl` 注释：`0 == PENDING, 1 == COMPLETE` `[S8]`。

`qdl` 另有一个实现 quirk：源码注释 `/* E.g MSM8916 EDL reports done = 0 here */`，并在 `sahara_has_done_pending_quirk()` 中写 `return count == 1 && images[SAHARA_ID_EHOSTDL_IMG].ptr;`，即单 image 为该 ID 时即使 DONE_RESP=0 也强制视为 complete `[S8]`。

**注意**：DONE 后应继续消费 DONE_RESP 等后续包；`qedl-sahara` 注释明确说不消费可能不进 Firehose `[S11]`。规范没有规定固定延时；公版工具链发完 DONE 后立即读取，bkerler 的 `0.3s` 是读取响应后的工具细节，XDA 单设备实测也不要求固定延时，见 10.5。

---

### 3.6 `0x07` / `0x08` RESET / RESET_RESP

协议版本：v1.0。

**场景**：dump 结束、协议错误、版本不兼容时请求复位 `[S1]`。

**RESET 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x07 RESET` |
| `0x04` | 4B | length | `0x08` |

**RESET_RESP 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x08 RESET_RESP` |
| `0x04` | 4B | length | `0x08` |

`qdl` 的 RESET 逻辑值得注意 `[S8]`：

- `SAHARA_RESET_RETRIES 5`
- 发 RESET 后等 RESET_RESP
- 收到响应后还要等总线真正断开，验证超时 `SAHARA_RESET_VERIFY_TIMEOUT_MS 3000`
- 源码注释原文：`A PBL can tear down its Sahara session on the reset request without resetting the SoC`，只有传输层掉线才算真复位

这说明“收到 RESET_RESP”不等于“整机已复位”；这是工具实现语义，不是协议规范保证 `[S8]`。

---

### 3.7 `0x09` / `0x0A` / `0x10` / `0x11` 内存系列

协议版本：`0x09 MEMORY_DEBUG` 与 `0x0A MEMORY_READ` 为 v2.0；`0x10 MEMORY_DEBUG_64` 与 `0x11 MEMORY_READ_64` 为 v2.5。

**流程** `[规范][S1]`、`[实现][S8]`：

**MEMORY_DEBUG 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x09 MEMORY_DEBUG` |
| `0x04` | 4B | length | `0x10` |
| `0x08` | 4B | memory_table_address | 32 位内存表地址 |
| `0x0C` | 4B | memory_table_length | 32 位内存表长度 |

**MEMORY_READ 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x0A MEMORY_READ` |
| `0x04` | 4B | length | `0x10` |
| `0x08` | 4B | address | 32 位读取地址 |
| `0x0C` | 4B | size | 32 位读取长度 |

**MEMORY_DEBUG_64 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x10 MEMORY_DEBUG_64` |
| `0x04` | 4B | length | `0x18` |
| `0x08` | 8B | memory_table_address | 64 位内存表地址 |
| `0x10` | 8B | memory_table_length | 64 位内存表长度 |

**MEMORY_READ_64 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x11 MEMORY_READ_64` |
| `0x04` | 4B | length | `0x18` |
| `0x08` | 8B | address | 64 位读取地址 |
| `0x10` | 8B | size | 64 位读取长度 |

```text
HELLO(mode=2) → HELLO_RESP(mode=2)
→ MEMORY_DEBUG(table_addr, table_len)
→ MEMORY_READ(table_addr, table_len) → RAW_DATA(memory table)
→ 解析 region
→ MEMORY_READ(region.addr, region.len) → RAW_DATA × N
→ RESET / RESET_RESP 或 CMD_SWITCH_MODE
```

`qdl` 支持 64 位 region table、按文件名过滤，并把 dump 组装成 `meta_v1 + table + images` 结构，magic 为 `0x1234567890abcdef` `[S3][S8]`。

---

### 3.8 `0x0B`–`0x0F` 命令模式包组

协议版本：v2.1。

**CMD_READY 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x0B CMD_READY` |
| `0x04` | 4B | length | `0x08` |

**CMD_SWITCH_MODE 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x0C CMD_SWITCH_MODE` |
| `0x04` | 4B | length | `0x0C` |
| `0x08` | 4B | mode | 目标要执行的模式 |

**CMD_EXEC 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x0D CMD_EXEC` |
| `0x04` | 4B | length | `0x0C` |
| `0x08` | 4B | client_cmd | 要执行的 client command |

**CMD_EXEC_RESP 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x0E CMD_EXEC_RESP` |
| `0x04` | 4B | length | `0x10` |
| `0x08` | 4B | client_cmd | 已执行的 client command |
| `0x0C` | 4B | response_length | RAW_DATA 响应长度 |

**CMD_EXEC_DATA 偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x0F CMD_EXEC_DATA` |
| `0x04` | 4B | length | `0x0C` |
| `0x08` | 4B | client_cmd | 主机请求取回数据的 client command |

```text
Target --CMD_READY(0x0B)--> Host
Host   --CMD_EXEC(0x0D, client_cmd)--> Target
Target --CMD_EXEC_RESP(0x0E, client_cmd, resp_len)--> Host
Host   --CMD_EXEC_DATA(0x0F, client_cmd)--> Target   （resp_len>0 时）
Target --RAW_DATA(resp_len)--> Host
```

CMD_READY(`0x0B`) 是 8B 空包，只有 command 与 length；libopenpst 的 12B 是单库历史例外，证据链见 10.6。其余控制包长度按本节命令表处理，不要一概写成 12B。

---

### 3.9 `0x13` RESET_STATE_MACHINE

协议版本：v2.9。

**行为**：只重置 Sahara 状态机并重新发 HELLO，**不执行整机 reset** `[规范][S1]`。

**偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x13 RESET_STATE_MACHINE` |
| `0x04` | 4B | length | `0x08` |

**场景**：同一 USB 枚举内重新协商版本/mode；也是公开社区研究中讨论过的状态机入口 `[社区][S18]`。

**注意**：`0x13` 不等于 `0x07`。前者重发 HELLO，后者请求整机复位。

---

### 3.10 `0x14` WRITE_DATA

协议版本：v3.0（版本号出自实现注释，规范正文未标最低版本，见 9.1）。

**结构**：offset u64 @0x08，image_id u32 @0x10，data_len u32 @0x14，共 24B `[规范][S1]`。

**偏移表**：

| 偏移 | 长度 | 字段 | 说明 |
|---:|---:|---|---|
| `0x00` | 4B | command | `0x14 WRITE_DATA` |
| `0x04` | 4B | length | `0x18` |
| `0x08` | 8B | data_offset | 目标开始向主机写数据的镜像文件偏移 |
| `0x10` | 4B | image_id | 要回传的镜像 ID |
| `0x14` | 4B | data_len | 目标要向主机回传的数据长度 |

**场景**：目标向主机写数据（dump/回传方向）。它是 3.0 引入的命令 `[实现][S3][S8]`，但主流手机 EDL 工具链更常用 0x09/0x0A/0x10/0x11 完成 dump。

---

## 4. CMD_EXEC 子命令全表

顶层 `0x0D CMD_EXEC` 的 `client_cmd@0x08` 取值如下。

| ID | 名称 | 典型返回 | 来源/状态 |
|---:|---|---|---|
| `0x00` | NOP | 短响应 | libopenpst、bkerler `[S4][S5]` |
| `0x01` | SERIAL_NUM_READ | 序列号 | libopenpst、bkerler、qdl、qedl `[S4][S5][S8][S10]` |
| `0x02` | MSM_HW_ID_READ | 8B HWID | v3 不再响应 `[社区][S7]` |
| `0x03` | OEM_PK_HASH_READ | 32B hash | v3 不再响应或不可靠 `[社区][S7]` |
| `0x04` | SWITCH_TO_DMSS_DLOAD | 无 | 支持设备少 `[S4]` |
| `0x05` | SWITCH_TO_STREAM_DLOAD | 无 | 支持设备少 `[S4]` |
| `0x06` | READ_DEBUG_DATA | 日志块 | `[S4][S5]` |
| `0x07` | GET_SOFTWARE_VERSION_SBL | 4B | `[S4][S5]` |
| `0x08` | GET_COMMAND_ID_LIST | 4B | 规范正文列出 `[S1]`；DDR 流程用 |
| `0x09` | GET_TRAINING_DATA | RAW | 规范正文列出 `[S1]` |
| `0x0A` | CHIP_ID_V3_READ | ≥44/46B 扩展结构 | v3 正解；社区扩展 `[S5][S7][S8]` |

**命名空间陷阱**：顶层命令 `0x0A` 是 MEMORY_READ；CMD_EXEC 内部的 client command `0x0A` 是 CHIP_ID_V3_READ，二者不可混用 `[S5]`。

**范围边界**：`client_cmd` 没有封闭的公版范围。内核规范只列 `0x08 Get Command ID list` 与 `0x09 Get DDR training data`；libopenpst 的早期实现列 `0x00–0x07`；bkerler/edl 合并出 `0x00–0x0A`，其中 `0x0A READ_CHIP_ID_V3` 是社区/v3 实用扩展；qdl 与 qdlrs 只实现芯片信息查询子集。不能把上表理解为“`0x00–0x0A` 全是公版标准命令”，也不能写成“client command 只有 `0x00–0x07`”。动态发现应优先通过 `CMD_EXEC(0x08)`，但需限定为“若设备和工具链支持”。

### 4.1 CHIP_ID_V3_READ 返回结构

bkerler README、sahara.py 与 qdl 源码一致 `[S7][S6][S8]`：

| 偏移 | 长度 | 字段 |
|---:|---:|---|
| `0–3` | 4 | Chip Identifier V3 |
| `36–39` | 4 | MSM_ID |
| `40–41` | 2 | OEM_ID |
| `42–43` | 2 | MODEL_ID |
| `44–45` | 2 | Alternative OEM_ID（offset 40 为 0 时启用） |

代码通常要求响应至少 44 字节，备用字段要求至少 46 字节 `[S6][S8]`。

主机侧构造兼容 HWID：

```text
00 + MSM_ID(6 hex) + OEM_ID(4 hex) + MODEL_ID(4 hex)
```

例如公开输出：

```text
Sahara version  : 3
Chip Identifier V3 : 00020000
MSM HWID : 0x2dc0e1 | model_id:0x0000 | oem_id:0072
HW_ID : 002dc0e100720000
No autodetection of loader possible with sahara version 3, please use --loader option.
```

来源：XDA Redmi 15C 讨论 `[社区][S14]`。

---

## 5. v2.x 与 v3 的差异

### 5.1 按最低版本看演进

来自 `qaic`/`qdl` 版本宏 `[实现][S3][S8]`：

| 版本 | 新增命令 |
|---|---|
| 1.0 | 0x01–0x08 基础握手/镜像传输/复位 |
| 2.0 | 0x09 MEMORY_DEBUG、0x0A MEMORY_READ |
| 2.1 | 0x0B–0x0F 命令模式 |
| 2.5 | 0x10/0x11 64 位内存命令 |
| 2.8 | 0x12 READ_DATA_64 |
| 2.9 | 0x13 RESET_STATE_MACHINE |
| 3.0 | 0x14 WRITE_DATA（版本号出自实现注释，规范正文未标最低版本，见 9.1） |

### 5.2 可验证的 v3 特征

| 观察点 | v2 / 2.x | v3 | 证据 |
|---|---|---|---|
| HELLO `version` | 常见 2 / 2.1 | 常见 3 / 3.1 | `[S8][S13][S14]` |
| HELLO/HELLO_RESP 长度 | 48B | 48B，没有改成 64 位结构 | `[S1][S4][S10]` |
| `0x12` | 2.8 起支持 | 也支持，image_id 为 64 位 | `[S3][S8][S12]`；不能单独判 v3 |
| `CMD_EXEC 0x02` MSM_HW_ID_READ | 可返回 | 不再响应 | `[S7][S8]` |
| `CMD_EXEC 0x03` OEM_PK_HASH_READ | 可返回 | 不再响应/不可靠 | `[S7]` |
| `CMD_EXEC 0x0A` CHIP_ID_V3_READ | 一般不用 | 主用 | `[S5][S7][S8]` |
| loader 自动匹配 | 通常可用 | 常失效，需 `--loader` | `[S7][S14]` |
| 旧工具报 `0x1F` | 少见 | 常见 | `[社区][S13]` |

### 5.3 三条不要误判

```text
1. 看到 0x12 / 64-Bit mode detected → 不等于 v3（2.8 起就有）。
2. 看到 HELLO version=3 但 0x0A 不通 → 可能是厂商定制/状态问题，不是“协议版本判据失效”。
3. 0x1F Unsupported exec command → 可高置信确认三件事各自成立：`0x1F = unsupported client command received` `[S8]`、v3 不再响应 `0x02/0x03` `[S7]`、v3 日志出现 `0x1F` `[S13]`。但公开资料未见 `0x1F` 与具体某条 `0x02/0x03` 调用逐包对应，因果联系按推断处理。
```

---

## 6. 标准流程教程

### 6.1 流程 A：镜像/loader 传输

```text
Target                          Host
  |-- HELLO(mode=0, ver=2/3) ---------->|
  |<-- HELLO_RESP(mode=0, status=0) ----|
  |-- READ_DATA(img, off=0, len=0x40) ->|  ELF header
  |<-- RAW_DATA(0x40) ------------------|
  |-- READ_DATA(img, phdr_off, len) --->|  program headers
  |<-- RAW_DATA ------------------------|
  |-- READ_DATA(img, seg_off, len) x N->|
  |<-- RAW_DATA x N --------------------|
  |-- END_IMAGE_TX(img, status=0) ----->|
  |<-- DONE(0x05) ----------------------|
  |-- DONE_RESP(status=0/1) ----------->|
```

要点 `[规范][S1]`、`[实现][S6][S8]`、`[社区][S12]`：

1. 严格按 READ_DATA 的 offset/length 取数据。
2. RAW_DATA 没有包头。
3. END_IMAGE_TX.status!=0 时不要发 DONE，先解析状态。
4. DONE 后消费 DONE_RESP。
5. 收到 0x12 时按 64 位字段解析。

第三方抓包示例 `[社区][S12]`：

```text
RX HELLO_REQ v3 min1 max_cmd_len 0x400 mode 0
TX HELLO_RSP 48 B, reserved 1..6, mode 0
RX READ_DATA img=0x0d off=0x0     len=0x40
RX READ_DATA img=0x0d off=0x34    len=0x40
RX READ_DATA img=0x0d off=0x84    len=0x600
...
RX END_TRANSFER img=0x0d status=0x21 HASH_TABLE_AUTH_FAILURE
```

---

### 6.2 流程 B：命令模式读芯片信息

#### v2

```text
HELLO → HELLO_RESP(mode=3) → CMD_READY
→ CMD_EXEC(0x01 SERIAL)
→ CMD_EXEC(0x02 MSM_HW_ID)
→ CMD_EXEC(0x03 OEM_PK_HASH)
→ 每个结果按 EXEC_RESP → EXEC_DATA → RAW_DATA 取回
→ CMD_SWITCH_MODE 回 IMAGE_TX_PENDING
```

#### v3

```text
HELLO(version=3) → HELLO_RESP(mode=3)
→ CMD_READY
→ CMD_EXEC(0x01 SERIAL)
→ CMD_EXEC(0x0A CHIP_ID_V3_READ)
→ 解析 offset 36/40/42/44
→ 若无 PK hash：手动指定 loader
→ CMD_SWITCH_MODE(mode=0)
```

XDA 上可见 `version 3.1` + `Error 0x1f, Unsupported exec command received` `[社区][S13]`。

---

### 6.3 流程 C：内存 dump

见 3.7。规范还允许用 CMD_SWITCH_MODE 切走以避免 RESET `[规范][S1]`。

---

### 6.4 流程 D：DDR training data

内核补丁文档描述的 flashless 设备流程 `[规范][S1][S3]`：

```text
1. HELLO(mode=IMAGE_TX_PENDING) → HELLO_RESP
2. READ_DATA(img=34, DDR training data) → RAW_DATA
3. 若 training data 无效：END_IMAGE_TX → DONE → DONE_RESP(PENDING)
4. 目标做 DDR training，随后发 HELLO(mode=COMMAND)
5. HELLO_RESP(COMMAND) → CMD_READY
6. CMD_EXEC(0x08 GET_COMMAND_ID_LIST) → RAW_DATA = 0x00000009
7. CMD_EXEC(0x09 GET_TRAINING_DATA) → RAW_DATA = 有效训练数据
8. host 保存数据，CMD_SWITCH_MODE(IMAGE_TX_PENDING)
9. 设备重发 HELLO，继续镜像传输
10. 最终 END_IMAGE_TX → DONE → DONE_RESP(COMPLETE)
```

后续启动若 training data 有效，则跳过命令模式，直接在 image transfer 阶段使用 image 34 的数据。

---

### 6.5 流程 E：沉默会话与 PblHack（工具行为，非协议规范）

`qedl-sahara` 的手shake 状态机 `[实现][S11][S16]`：

```text
read_hello (1s timeout)
  ├─ 收到 HELLO → 正常握手
  ├─ 首字节 ASCII → 已在 Firehose，跳过 Sahara
  └─ 超时：
       ├─ Firehose NOP 探测（XML NOP，500ms，响应含 ACK）
       ├─ 无 loader → NotInFirehose
       └─ 有 loader → PblHack：
            ├─ 直接发 HELLO_RESP
            ├─ 等 CMD_READY / END_TRANSFER（10ms）
            ├─ 发 CMD_SWITCH_MODE
            └─ 再 read_hello
```

`qedl-sahara` 源码中的超时值 `[S11]`：`read_hello` 为 `Duration::from_secs(1)`，Firehose NOP 探测为 `Duration::from_millis(500)`，PblHack 响应等待为 `Duration::from_millis(10)`，upload/done/exec 为 `Duration::from_secs(2)`。这些是工具行为，不是协议规定。

`qdl` 则使用 RESET 重试、必须等待总线真正断开等机制，并不使用 PblHack 命名 `[S8]`。

**纪律**：超时只表示当前步骤未收到应答，不等同于设备损坏；应记录超时点并区分超时值、状态不匹配、链路问题。

---

## 7. 错误码 / 状态值

内核规范文档只定义 `Status` 字段，不给数值表 `[规范][S1]`。7.1 综合 libopenpst `[S4]`、bkerler `[S5]`、qdl `[S8]` 的公共区间；7.2 按实现命名空间分列 `0x27`–`0x30`。注意实现之间名称不一致。

### 7.1 libopenpst / bkerler 公共区间 0x00–0x26

以 libopenpst 枚举名为准 `[S4]`；bkerler 的行内注释相对符号名整体错位一行，勿按注释取义 `[S5]`。

| 码 | 名称 |
|---:|---|
| `0x00` | SUCCESS |
| `0x01` | INVALID_CMD |
| `0x02` | PROTOCOL_MISMATCH |
| `0x03` | INVALID_TARGET_PROTOCOL |
| `0x04` | INVALID_HOST_PROTOCOL |
| `0x05` | INVALID_PACKET_SIZE |
| `0x06` | UNEXPECTED_IMAGE_ID |
| `0x07` | INVALID_HEADER_SIZE |
| `0x08` | INVALID_DATA_SIZE |
| `0x09` | INVALID_IMAGE_TYPE |
| `0x0A` | INVALID_TX_LENGTH |
| `0x0B` | INVALID_RX_LENGTH |
| `0x0C` | TX_RX_ERROR |
| `0x0D` | READ_DATA_ERROR |
| `0x0E` | UNSUPPORTED_NUM_PHDRS |
| `0x0F` | INVALID_PHDR_SIZE |
| `0x10` | MULTIPLE_SHARED_SEG |
| `0x11` | UNINIT_PHDR_LOC |
| `0x12` | INVALID_DEST_ADDRESS |
| `0x13` | INVALID_IMAGE_HEADER_SIZE |
| `0x14` | INVALID_ELF_HEADER |
| `0x15` | UNKNOWN_HOST_ERROR |
| `0x16` | TIMEOUT_RX |
| `0x17` | TIMEOUT_TX |
| `0x18` | INVALID_MODE |
| `0x19` | INVALID_MEMORY_READ |
| `0x1A` | INVALID_DATA_SIZE_REQUEST |
| `0x1B` | MEMORY_DEBUG_NOT_SUPPORTED |
| `0x1C` | INVALID_MODE_SWITCH |
| `0x1D` | EXEC_FAILURE |
| `0x1E` | EXEC_CMD_INVALID_PARAM |
| `0x1F` | EXEC_CMD_UNSUPPORTED |
| `0x20` | EXEC_DATA_INVALID |
| `0x21` | HASH_TABLE_AUTH_FAILURE |
| `0x22` | HASH_VERIFICATION_FAILURE |
| `0x23` | HASH_TABLE_NOT_FOUND |
| `0x24` | TARGET_INIT_FAILURE |
| `0x25` | IMAGE_AUTH_FAILURE |
| `0x26` | INVALID_IMG_HASH_TABLE_SIZE |

另：bkerler 的常量名与行内注释/`ErrorDesc` 整体错位（`SAHARA_STATUS_SUCCESS = 0x00` 的注释却是 `Invalid command received in current state`），应以 libopenpst 的 `kSaharaStatusSuccess = 0x00` 为准 `[S4][S5]`。`0x25` 等错误码名称的实现命名空间差异，证据链见 10.7。

### 7.2 0x27–0x30：错误码名称的实现命名空间差异

公版规范只定义 `Status` 字段，不给 `0x27`–`0x30` 的符号名 `[S1]`。高通公开的 `qdlrs` Rust 实现也没有这段枚举：源码只写 `const SAHARA_STATUS_SUCCESS: u32 = 0;`，收到非成功 `END_OF_IMAGE` 时只报 `Received unsuccessful End of Image packet`，不把数值翻成名字 `[S23]`。因此这里不存在可裁定“标准名称”的公版枚举表。

`linux-msm/qdl` 的 C 实现有 `sahara_status_str(uint32_t status)`，但它是主机侧日志显示表，不是协议报文字段名，也不是发给设备的字符串。调用点在 `sahara_eoi()` 打印目标端返回的 `pkt->eoi.status`：

```c
"received non-successful end-of-image result: 0x%x (%s)\n",
pkt->eoi.status,
sahara_status_str(pkt->eoi.status)
```

`0x27`–`0x30` 的 qdl 原文是：

```c
case 0x27:
    return "Sahara reset command received from host";
case 0x28:
    return "failed to find XBL_SEC segment in the ELF image";
case 0x29:
    return "invalid ELF image format received";
case 0x2a:
    return "invalid XBL-SEC ELF info received";
case 0x2b:
    return "failure seen in auth initialization";
case 0x2c:
    return "no loadable segments found";
case 0x2d:
    return "invalid XBL info received";
case 0x2e:
    return "FDL timeout reset occurred on target";
case 0x2f:
    return "USB reconnect detected by target";
case 0x30:
    return "target error does not map to any known Sahara error";
default:
    return "invalid status code";
```

社区与开源实现里，libopenpst 的 `SaharaStatusCode` 明确停在 `0x26`，紧接 `kSaharaStatusMax`，没有 `0x27`–`0x30` 名称 `[S4]`。bkerler/edl 只多定义两个符号名：

```python
SAHARA_NAK_ENUMERATION_FAILURE = 0x27
SAHARA_NAK_HW_BULK_TRANSFER_ERROR = 0x28
SAHARA_NAK_MAX_CODE = 0x7FFFFFFF
```

它的 `ErrorDesc` 对应文本是：

```python
0x27: "Enumeration failed",
0x28: "Hardware Bulk transfer error"
```

bkerler 到 `0x28` 结束，`0x29`–`0x30` 没有符号名 `[S5]`。qedl-sahara 更保守，错误类型直接是 `Nak { code: u32 }`，把 NAK 数值原样带出，不给这段码固定名称 `[S38]`。

三列对照如下：

| 码 | libopenpst `[S4]` | bkerler `[S5]` | qdl 显示字符串 `[S8]` |
|---:|---|---|---|
| `0x27` | 未定义 | `SAHARA_NAK_ENUMERATION_FAILURE` / `Enumeration failed` | `Sahara reset command received from host` |
| `0x28` | 未定义 | `SAHARA_NAK_HW_BULK_TRANSFER_ERROR` / `Hardware Bulk transfer error` | `failed to find XBL_SEC segment in the ELF image` |
| `0x29` | 未定义 | 未定义 | `invalid ELF image format received` |
| `0x2A` | 未定义 | 未定义 | `invalid XBL-SEC ELF info received` |
| `0x2B` | 未定义 | 未定义 | `failure seen in auth initialization` |
| `0x2C` | 未定义 | 未定义 | `no loadable segments found` |
| `0x2D` | 未定义 | 未定义 | `invalid XBL info received` |
| `0x2E` | 未定义 | 未定义 | `FDL timeout reset occurred on target` |
| `0x2F` | 未定义 | 未定义 | `USB reconnect detected by target` |
| `0x30` | 未定义 | 未定义 | `target error does not map to any known Sahara error` |

归纳说明：这不是两份标准名字互相冲突，而是不同实现把同一段状态码做成了不同性质的东西。bkerler 是 Python 工具内部符号名，只覆盖 `0x27/0x28`；qdl 是 C 工具主机侧日志字符串，覆盖 `0x27`–`0x30` 并有 `invalid status code` 兜底；libopenpst 停在 `0x26`；qdlrs 与 qedl-sahara 不命名。不能把 `0x27` 写成“ENUMERATION_FAILURE = Sahara reset command received from host”，也不能把 qdl 的 `0x28` 文本反推成 bkerler 符号名的官方解释。

边界提醒：qdl 的 `0x25` 字符串与 libopenpst/bkerler 的 `IMAGE_AUTH_FAILURE` 不同；那是另一处实现差异，不在本节的 `0x27`–`0x30` 范围内处理。

### 7.3 高频场景

| 现象 | 优先怀疑 |
|---|---|
| `0x05` | HELLO_RSP 长度/包长字段错 `[S12]` |
| `0x14` | ELF header 非法（常见于 32/64 位不匹配） `[S4]` |
| `0x1F` | v3 上发了旧 client command `[S13]` |
| `0x21` | 签名根与 fuse 不符 `[S12]` |
| `0x22` | ELF 段哈希失败 `[S4][S8]` |
| `0x25` | 镜像认证失败；qdl 显示字符串不同，见 10.7 `[S4][S8]` |
| `0x26` | ELF hash table 尺寸非法 `[S4][S8]` |

---

## 8. loader 匹配：为什么“同芯片”也不一定能用

第三方真机研究给出了完整证据链 `[社区][S12]`：

```text
目标 fuse 中的 OEM PK hash
        vs
loader 签名证书公钥 DER → SHA-384 → 前若干字节
```

不一致时，ROM 可以在完整接收所有镜像段之后，才在 END_TRANSFER 返回 `0x21 HASH_TABLE_AUTH_FAILURE`。这说明：

- 文件 SHA256 只保证完整性，不保证被接受。
- 错误发生在启动链签名校验层，不是 Sahara 分包层。
- 拒绝会话可能楔住 ROM，需要物理重新插拔；USB port reset 不重启 Sahara `[S12]`。

bkerler/edl 的 loader 库命名 `msmid_pkhash[8 bytes].bin`，即以 HWID 与 pkhash 前缀为键 `[S7][S6]`。

---

## 9. 开源实现对照

| 实现 | 覆盖 | 特点 | 来源 |
|---|---|---|---|
| Linux `qaic` 驱动 | 基础镜像传输 + 64 位内存 dump | 命令最低版本宏来源；`SAHARA_VERSION 2` | `[S3]` |
| 内核 `sahara_protocol.rst` 补丁 | 0x00–0x14、三类流程 | 最系统公开规范草稿；不列错误码数值；给出 HELLO/HELLO_RESP 字段表 | `[S1][S2]` |
| libopenpst | 0x01–0x11 | 结构体与错误码规范；client cmd 只到 0x07 | `[S4]` |
| bkerler/edl | 0x01–0x13 + V3 0x0A | 手机 EDL 事实标准；loader 库、Sahara→Firehose 全流程 | `[S5][S6][S7]` |
| linux-msm/qdl | 0x01–0x13 + 0x14 宏 | 版本分流、RESET 校验、64 位 dump、错误码扩展；0x14 仅定义宏未实现处理 | `[S8][S9][S17]` |
| qedl-sahara | 握手/上传/PblHack | Rust 状态机，超时明确 | `[S10][S11][S16]` |
| Quectel QModemHelper | 0x01–0x06 收发子集 | 厂商模组刷机工具（prog_nand_firehose_9x55）；HELLO 断言长度 0x30，HELLO_RESP version 硬编码 2、compatible 回显设备、reserved 无赋值即整包发送 | `[S28]` |

命令覆盖差异：libopenpst 的 `SaharaCommand` 到 `0x11` `[S4]`，bkerler 的 `cmd_t` 到 `0x13` 并在 `exec_cmd_t` 里加 `0x0A` `[S5][S6]`，规范定义到 `0x14` `[S1]`，qdl 定义 `0x14` 宏但未实现处理 `[S8]`；公开实现无一实际处理 WRITE_DATA，逐实现对照见 9.1。这是实现覆盖差异，不是协议冲突。

### 9.1 `0x14` WRITE_DATA：规范在位与实现覆盖对照

规范 v1–v8 全版本均把 `0x14` 定义为正式命令 `Write data packet`（Target→Host，Command 4B / Length 4B / Data offset 8B / Image ID 4B / Data Length 4B），且各版本均未标注该命令的最低协议版本；实现侧没有任何公开工具实际处理它。

| 层级 | 对 `0x14` 的表述 | 来源 |
|---|---|---|
| 官方规范 v1 | 正式命令定义，未标最低版本 | `[S2]` |
| 官方规范 v3 / v4 | 同 v1 | `[S46][S47]` |
| 官方规范 v6 / v7 / v8 | 同 v1 | `[S48][S49][S1]` |
| linux-msm/qdl | 定义宏 `SAHARA_WRITE_DATA_CMD 0x14 /* Min protocol version 3.0 */`；`sahara_run()` 无 0x14 分支、无专属结构体成员或长度常量；收到走 default 仅十六进制转储、不发响应：`sprintf(tmp, "SAHARA: CMD%x", pkt->cmd); print_hex_dump(tmp, buf, n);` | `[S8]` |
| qdlrs | 枚举定义 `SaharaWriteData = 0x14 /* Proto >= 3.0 */`；match 无分支，收到即 `todo!` 崩溃 | `[S23]` |
| bkerler/edl | `cmd_t` 止于 `0x13`，全文件无 WRITE_DATA | `[S5]` |
| libopenpst | `SaharaCommand` 止于 `0x11` | `[S4]` |
| Quectel QModemHelper | 仅收发 `0x01`–`0x06` 子集 | `[S28]` |

工程补充说明：规范三个包流程（镜像传输 / 内存 dump / DDR training data）均未使用 `0x14`；`Min protocol version 3.0` 只见于 qdl/qdlrs 的实现注释，规范正文无此表述；公开实现无一处理该命令，社区亦无公开实战记录。`0x14` 是"规范在位、实现留白"的典型条目。

---

## 10. 公版规范的工程实现补充

以下各节不是公版规范内部的“自相矛盾”，而是规范正文与工程实现之间的层级差异。Sahara 规范通常只规定协议骨架、报文字段和基本流程；具体工具、历史代码、主机侧日志显示、厂商枚举行为和平台特定场景，会在这个骨架上形成各自的补完方式。把不同层级的资料压成同一张表时，它们看起来像冲突；按层级归位后，它们更适合作为公版规范的工程实现补充说明。

因此，本章保留完整证据链，但不再把这些差异写成“多个标准互相矛盾”，而是写成“规范口径是什么、工程实现为什么会出现不同形态、应如何理解这些差异”。其中有些是规范留白下的合理实现选择，有些是历史技术债，有些只是主机侧显示文本或工具链子集，不能反向升级为协议标准。

| 主题 | 公版规范口径 | 工程实现/社区资料 | 工程补充说明 | 章节 |
|---|---|---|---|---|
| HELLO 长度 | 48B / `0x30` / 12 dwords / `6×Reserved` | 内核字段表与主流实现一致 | 48B 是规范与主流实现共同遵守的线格式 | 10.1 |
| HELLO_RESP `0x10` | `status`，成功写 0 | bkerler/qedl 的 `max_cmd_len` / `max_command_length` 是历史命名残留 | 参数名属于工程侧技术债，不改变 `status=0` 的线格式 | 10.2 |
| HELLO_RESP reserved | 规范未规定值 | legacy 写 `1..6`，开源保守写全 0，qedl 正常握手回显 | 三种写法都是工程兼容情景，不是规范强制值 | 10.3 |
| 9008/900E 含义 | Sahara 规范不定义 USB PID | 9008=EDL/QDLoader 常见身份；900E=crash dump/RAM dump 常见身份，仍可跑 Sahara | 都是 Sahara 外围 USB 枚举补充；PID 仅线索，阶段以接口签名与 HELLO mode 为准 | 10.4 |
| 错误码 `0x27`–`0x30` | 无公版符号名 | libopenpst 停在 `0x26`，bkerler 只到 `0x28`，qdl 是显示字符串 | 不同实现命名空间不能混用，见 7.2 | 7.2 |
| DONE 后延时 | 规范只规定发送/应答顺序，无固定延时 | bkerler 的 `0.3s` 是读取后工具细节；XDA 单机实测支持立即读取 | 工程等待策略不是协议要求 | 10.5 |
| CMD_READY 长度 | 8B 空包 | libopenpst 12B 为单库历史例外 | 规范、高通驱动补丁、qdlrs、QSaharaServer 与 bkerler 均为 8B；12B 不升级为标准 | 10.6 |
| 错误码 `0x25` 名称 | 规范不给数值名 | `IMAGE_AUTH_FAILURE` 为开源符号名；qdl 显示字符串不是标准别名 | 符号名与显示字符串应分层理解 | 10.7 |
| 64 位内存表条目 | 规范未定义 entry 布局 | 常见 64B：三个 8B 字段 + 20B 描述/region + 20B filename | 主流实现的工程约定，不写成公版字段表 | 10.8 |
| client command 范围 | 只列 `0x08/0x09`，未定义封闭范围 | libopenpst 到 `0x07`，bkerler 到 `0x0A`，qdl/qdlrs 为子集 | 规范表、老工具链表、社区/v3 扩展表应分层理解 | 10.9 |
| `0x14` WRITE_DATA 覆盖 | 规范 v1–v8 均定义，未标最低版本 | 公开实现无一处理：qdl/qdlrs 定义未处理，libopenpst/bkerler/QModemHelper 未定义 | 规范在位、实现留白，详见 9.1 | 9.1 |

### 10.1 HELLO 长度：48B 规范与结构边界

HELLO 的标准线格式是 **48 字节**，即 `0x30`、12 个 little-endian `uint32`，其中末尾 6 个为 `Reserved for future use` `[S1]`。内核补丁原始字段表共 12 行，每行 4 字节；主流实现一致使用 48 字节：`qaic` 的 `SAHARA_HELLO_LENGTH 0x30` `[S3]`、`libopenpst` 的 `reserved[6]` `[S4]`、`bkerler/edl` 的 `0xC * 0x4` `[S6]`、`qdl` 的 `0x30` 长度检查 `[S8]`、`qedl-sahara` 的 `[u32; 6]` `[S10]`，以及 QSaharaServer 的 `reserved0..reserved5` `[S19]`。

内核原始字段表与主流实现一致，均为 48 字节。

### 10.2 HELLO_RESP `0x10` 字段：status 线格式与历史命名残留

`HELLO_RESP` 固定 48 字节，offset `0x10` 的协议语义是 `status`，成功写 0，即 `SAHARA_STATUS_SUCCESS` `[S1][S3][S4][S8][S19][S20]`。

bkerler/edl 的 `cmd_hello()` 把该位置的参数命名为 `max_cmd_len`，qedl-sahara 命名为 `max_command_length`；这些是 HELLO 请求侧字段名的历史残留。当前可见路径中，两者实际写入值都为 0，与规范中的 `status=0` 线格式一致 `[S6][S10][S11]`。

bkerler 命名成因专项研究如下：

1. 当前代码：`cmd_hello()` 的签名是 `max_cmd_len=0`，打包顺序把该变量放在 offset `0x10`；逐一检查 `enter_command_mode()`、`debug_mode()`、`upload_loader()` 等调用点，都只传 `mode` 和 `version`，没有传 `max_cmd_len`，所以实际线上 `0x10` 恒为 0 `[S6]`。
2. 历史旧版：旧版 `pkt_hello_req` 把 HELLO 请求的 `0x10` 叫作 `max_cmd_len`，`cmd_hello()` 构造响应时沿用了同一组参数名；当时连接逻辑还用 `self.pktsize = data['max_cmd_len']` 取最大包长 `[S6]`。
3. 2022 提交 e018243 “Updates”：该提交把请求解析侧从 `version_min` / `max_cmd_len` 改成 `version_supported` / `cmd_packet_length`，并把 `self.pktsize = rsp.max_cmd_len` 改成 `rsp.cmd_packet_length`；但没有改 `cmd_hello()` 的参数名 `[S29]`。
4. 2023 提交 a411f60 “Add support for Nothing Phones, add support for qc sahara v3”：该提交给 `cmd_hello()` 增加 `version` 参数，把 reserved 从全 0 改成 `1,2,3,4,5,6`，但 `max_cmd_len` 原样保留 `[S30]`。
5. issue/PR 检索：GitHub 搜索 `cmd_hello` 为 0 条 issue/PR；`HELLO_RESP` 只有 issue #291，讨论的是“先启动 edl 再插设备”的时序，不是该字段；`max_cmd_len` 命中的内容都是用户旧日志里的 `'max_cmd_len': 1024` 字段名，不是命名讨论 `[S31]`。
6. 综合上述源码历史，没有证据表明 bkerler 重新定义了协议字段；最合理的解释是把 HELLO 请求侧旧字段名平移到响应构造函数，并在多次重构中残留下来。因为默认 0 恰好等于 `SAHARA_STATUS_SUCCESS`，功能没有出错，所以这一命名技术债长期保留。

### 10.3 HELLO_RESP reserved 值：规范留白下的三类工程指纹

官方只定义 HELLO_RESP 末尾有 6 个 4 字节 `Reserved for future use` 字段，未规定具体值，也未规定必须全 0 或必须为 `1..6` `[S1]`。公开实现中的不同值来自三条不同工程情景。

#### 情景一：legacy QSaharaServer / 厂商工具指纹线

Windows QFIL/QPST 通过 `QSaharaServer.exe` 上传 programmer；第三方托管的 QSaharaServer 源码副本自称 2012 Qualcomm proprietary，收到 HELLO 后构造 HELLO_RESP，把 `reserved0..5` 逐项写成 `1,2,3,4,5,6`，version/compatible 回显设备，status 写成功，mode 首包可用配置、之后回显设备 mode `[S21]`。

bkerler/edl 面向手机救砖、dump 和模组实验，`cmd_hello()` 同样把 `1..6` 硬编码进去 `[S6]`；这是沿袭 HELLO 请求侧旧命名与 QSaharaServer 兼容习惯的历史结果，2023 年 V3 改造只动芯片信息读取和 64 位路径，没有改握手老值。移远 QLog 是模组 ramdump 工具，`sahara-ramdump.c` 只接受 memory-debug 模式，也把 `reserved0..5` 写成 `1..6` `[S22]`。

Galaxy Z Fold6 第三方最小客户端在 SM-F956B 上实测：写 48 字节 + `1..6` 才能继续传 programmer；写 40 字节得到 `0x05 INVALID_PACKET_SIZE`，全 0 得到 `0x15 UNKNOWN_HOST_ERROR` `[S12]`。该实验最终失败在 loader 签名 root 不匹配 `0x21`，不是 HELLO 阶段。

因此 `1..6` 是官方工具树立、开源与厂商工具继承、部分新机继续验证的工程指纹；不是规范语义，也不能推广为所有高通设备的统一要求。

#### 情景二：开源保守 / 无 HELLO 兜底线

reserved 字段没有被赋予明确语义时，工程上常按“未用字段清零”处理。

linux-msm/qdl 给普通 EDL 刷机和 Cloud AI 100 这类 flashless 设备做 kickstart，构造 HELLO_RESP 用 `struct sahara_pkt resp = {}`，reserved 自然清零；QUD 驱动会吃掉 HELLO，源码注释说要主动补发 unsolicited HELLO_RESP `[S8]`。qdlrs 的 `qdl-rs`/`qramdump` 提供 `--skip-hello-wait`，别的程序先消费 HELLO 时预发响应，HelloResp 里 `unk0..unk5` 全部写 0 `[S23][S27]`。libqmi qfu 给 QMI 模组升级，显式 `memset(msg->reserved, 0, sizeof(msg->reserved))` `[S20]`。libopenpst 是 C++ 串口库和 Qt GUI，`SaharaHelloResponse packet = {}`，reserved 零初始化 `[S24]`。

qedl-sahara 的 PblHack 属于“设备没发 HELLO，假设它发过”的无 HELLO 兜底，没有设备值可抄，reserved 用 `[0;6]` 占位，再补 `SwitchMode` `[S11]`。XDA REDMAGIC 10 Pro 上作者用 pyusb 实测：`1..6` causes mode mismatch，all-zero reserved bytes 才成功 `[S15]`。

因此全 0 是零初始化、显式清缓冲区、无 HELLO 占位和单设备实测共同形成的 de facto baseline；不是规范强制要求。

#### 情景三：qedl-sahara 正常握手回显线

qedl-sahara 在正常握手里既不硬编码 `1..6`，也不固定全 0，而是回显设备 HELLO 的 reserved。qedl-rs 的公开使用场景是：设备进 9008，`qedl devices` 看到 `05C6:9008`，走 Sahara handshake 上传 loader，再进入 Firehose 分区操作 `[S25]`。

qedl-sahara 把设备 48 字节 HELLO 整包读进来，从 offset 24 起解析 6 个 `u32` 存进 `SaharaHello.reserved`；正常路径 `send_hello_response()` 写 `reserved: hello.reserved`，`send_hello_response_raw()` 再按相同小端偏移写回 `[S10][S11]`。有真实数据就保真，不自己发明 `1..6`，也不把设备可能暗含的上下文擦成 0。只有 PblHack 没有 HELLO 可抄，才用 `[0;6]`。

因此 `reserved[6]` 是兼容配置，不是协议公理：legacy 工具链写 `1..6`，开源/兜底链路写全 0，通用库有 HELLO 时回显、无 HELLO 时归零。

### 10.4 9008 / 900E：Sahara 之外的 USB 枚举补充

公版资料先划清边界：9008 和 900E 不是 Sahara 协议字段。Sahara 协议规范补丁只定义命令、状态、模式与流程，不列 USB VID/PID，也不把某个 PID 映射到某个 Sahara mode `[S1]`。qdl README 的原文更直接：

> “This tool communicates with Qualcomm EDL USB devices (Vendor ID 05c6) ... Product ID (commonly 9008 for Firehose and 900e for crash dumps) is not used for matching, as new devices keep appearing with new IDs.” `[实现][S9]`

这里有两层意思。第一，`05c6:9008` 是 EDL/QDL 的常见 USB 身份；高通 DragonWing 文档给出的 `lsusb` 示例是 `ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)`，udev 规则也用 `ATTRS{idProduct}=="9008"` 识别下载模式 `[S33]`。第二，qdl 明确说 PID 不用于匹配，因为新设备会不断出现新 ID；不能把一个 PID 固定成协议阶段的充分判据。

qdl 的 crash dump 文档进一步说明 `900e`：

> “When a Qualcomm target crashes or is forced into crash dump mode, the bootloader re-enumerates the device over USB with Product ID 900e and offers memory segments for collection via the Sahara protocol.” `[实现][S32]`

因此 `900e` 对应 crash dump / RAM dump / memory debug 这一外围枚举行为，但它不会关掉 Sahara；恰恰相反，文档说内存段仍由 Sahara 提供。高通 PCAT 的 crash collection 参数示例也使用 `Qualcomm USB Composite Device:QUSB_BULK_SN:F3B21573` 这类设备描述，说明 `QUSB_BULK_SN` 不是 Firehose 专属，也不是 9008 的充分判据 `[S34]`。

从 qdl 源码看，USB 识别依靠 `QUALCOMM_VID 0x05c6` 和 vendor-specific interface protocol。Sahara 通道可用 `0x10`、`0x11`、`0x13` 等 interface protocol 判断，老目标可能是 `0xff`；`qdl_is_edl_device()` 的 PID 参数未被使用，`0x900e` 主要改变 UX 文案，例如 “Collecting crash dump from” `[S8][S9]`。所以更可靠的阶段判断顺序是：先看 USB VID 和接口签名，再看 Sahara HELLO 的 `mode`，而不是只读 PID。

社区与论坛资料与公版结论大体一致，但也保留工具层面的口径差异。bkerler/edl README 要求：

> “Your device needs to have a usb pid of 0x9008 in order to make the edl tool work.” `[社区][S7]`

并把 `0x900E` 描述为 semi-bricked 状态，要求先回到 `0x9008`。这是该工具链的入口约定与恢复流程，不是 Qualcomm Sahara 规范。XDA 上关于 900E 的讨论也把 `900E` 称为 Qualcomm CrashDump mode，并建议在真正 EDL 失败时用 test point 回到 `9008` `[社区][S35]`。另有社区帖子提到主存储异常时设备会 “go to 9008 (or sometimes 900e)”，这说明个别场景存在 PID 漂移；它只能作为 PID 不能绝对化的补充，不能取代公版定义 `[社区][S36]`。

工程补充说明：`9008` 是 EDL/QDLoader/Download mode 的常见身份，进入后先跑 Sahara，programmer 起来后才进入 Firehose，不能把 `9008` 直接等同于 Firehose 本身。`900e` 是 crash dump / RAM dump / memory debug 的常见身份，仍可能通过 Sahara 暴露内存段，不能把 `900e` 理解成“没有 Sahara”。PID 只是线索，不是 Sahara 协议层公理，也不是稳定充分判据。

### 10.5 DONE 后延时：协议顺序与工具等待策略

内核 Sahara 规范只规定顺序，不要求固定延时。原文：

> “If the host receives an end of image transfer packet with a success status, the host sends a done packet to indicate the target that it can exit the protocol and continue execution of code.” `[规范][S1]`

> “If the target receives a done packet, it responds with a done response packet containing the image transfer status.” `[规范][S1]`

> “If all the images are transferred, the target sends a complete status to enable the host to exit the protocol. If all the images are not transferred, the target sends a pending status and waits for another hello packet to arrive.” `[规范][S1]`

高通公开的 `qdlrs` 在 `END_OF_IMAGE` 成功后直接发送 `SaharaDone`，没有显式 sleep：

```rust
if req.status == 0 {
    sahara_send_done(channel)?;
}
```

发送后控制流回到主循环顶部，立即 `sahara_read_packet()` 读取下一包 `[S23]`。

`linux-msm/qdl` 的 C 实现同样内联发送 DONE，没有延时：

```c
done.cmd = SAHARA_DONE_CMD;
done.length = SAHARA_DONE_LENGTH;
qdl_write(qdl, &done, done.length, SAHARA_CMD_TIMEOUT_MS);
return 0;
```

主循环下一轮 `qdl_read()` 读取 `SAHARA_DONE_RESP_CMD` 并交给 `sahara_done()` 判断 `PENDING` / `COMPLETE` `[S8]`。

`qedl-sahara` 也没有显式 sleep；注释要求 DONE 之后必须消费设备返回的 Sahara 包：

> “DoneRequest 发完后，设备会返回一个或多个 Sahara 协议包（DoneResponse + ExecuteRequest 等），必须读取并消费掉，否则设备不会进入 Firehose 模式。” `[S11]`

社区与工具实现中，bkerler/edl 的 `cmd_done()` 有 `time.sleep(0.3)`，但它在 `get_rsp()` 读取响应之后，源码没有注释解释原因：

```python
res = self.get_rsp()
time.sleep(0.3)
if "cmd" in res:
```

`[S6]` XDA REDMAGIC 10 Pro 帖子写的是：

> “NO post-DONE delays - read immediately” `[社区][S15]`

并描述 `clear_halt() after Sahara DONE (hangs 6-8 seconds, misses programmer window)` 属于该设备的 USB 重枚举窗口问题 `[社区][S15]`。

工程补充说明：规范没有规定 DONE 后固定延时。公版工具链的做法是发送 DONE 后立即读取并消费 `DONE_RESP` 及后续 Sahara 包，以实际应答和超时判断，而不是固定 sleep。bkerler 的 `0.3s` 是读取响应后的工具实现细节，不能推成协议要求；XDA 的“立即读取”是单设备实测，仅支持“无需固定延时”，不能上升为通用规则。

### 10.6 CMD_READY 长度：8B 空包与单库 12B 历史残留

内核 Sahara 规范的 `Command ready packet` 表只有两个字段：

```rst
+-----------+-------------+--------------------------------------+
| Field     | Length      | Description                          |
|           | (bytes)     |                                      |
+-----------+-------------+--------------------------------------+
| Command   | 4           | Command identifier code              |
+-----------+-------------+--------------------------------------+
| Length    | 4           | Length of the packet(in bytes)       |
+-----------+-------------+--------------------------------------+
```

表中没有 `Image Tx Status` 或其他 body 字段 `[S1]`。

Qualcomm 工程师 Kishore Batta 提交给 Linux 内核的驱动补丁 `[PATCH v1 08/12] drivers: soc: qcom: Support Sahara command mode packets(READY and EXECUTE)` 定义：

```c
#define SAHARA_COMMAND_READY_LENGTH	0x8
```

并在 `sahara_command_ready()` 中拒绝非 8 字节包：

```c
if (le32_to_cpu(context->rx->length) != SAHARA_COMMAND_READY_LENGTH) {
	dev_err(&context->mhi_dev->dev, "Malformed command ready packet - length %d\n",
		le32_to_cpu(context->rx->length));
	return;
}
```

v1 原文错误字符串是 `%d`；后续 v3/v4/v9 版本改为 `%u`，但长度值始终为 `0x8`，且仍拒绝非 8 字节 CMD_READY。引用时应按所引版本保持格式符一致 `[S39][S43][S44][S45]`。

高通公开的 `qdlrs` 把 CMD_READY 定义为空结构体：

```rust
#[repr(C)]
pub struct CommandReady {}
```

主循环校验：

```rust
assert_eq!(pkt.len as usize, pktsize);
```

其中 `pktsize = 4 + 4 = 8`，即明确要求 `len == 8` `[S23]`。

`linux-msm/qdl` 的 C 实现没有 `SAHARA_CMD_READY_LENGTH`，也没有 CMD_READY body 字段，只检查 `pkt->cmd == SAHARA_CMD_READY_CMD`。它没有严格校验长度，但结构上同样按无 body 包处理 `[S8]`。

QSaharaServer 的结构体同样只有包头：

```c
typedef struct {
    sahara_packet_header header;
} sahara_packet_cmd_ready;
```

其中 `image_tx_status` 只出现在 DONE_RESP，不在 CMD_READY `[S19][S21]`。bkerler/edl 的 `pkt_cmd_hdr()` 只读 8 字节通用包头；`get_rsp()` 对 CMD_READY 返回 `{"cmd": pkt.cmd, "data": None}`，不解析 body `[S6]`。

社区/开源实现中，libopenpst 是唯一给出 12 字节 CMD_READY 的来源：

```c
typedef struct { // 0x0b
	SaharaHeader header;
	uint32_t imageTxStatus; // 0 pending, 1 complete
} SaharaCommandReadyResponse;
```

这个结构与同文件中的 `SaharaDoneResponse` 除名字外字段和注释完全一样。精确代码检索只命中 libopenpst 自己的 `sahara.h` 与 `sahara_serial.h`，没有独立第三方实现采用同样结构 `[S4][S42]`。

libopenpst 最早提交 `b7659f0c`（2016-09-29）里该 12 字节结构已经存在；后续提交只改 include guard、package 名、`NO_POD_PACKET_STRUCTURES` 和 license，没有任何提交说明或差异解释这个字段的动机 `[S40]`。其 `SaharaState` union 里有 `SaharaCommandReadyResponse clientCommand`；`sendHello()` 收到 CMD_READY 时按 `sizeof(ret.clientCommand)` 拷贝 12 字节，但 `isValidResponse()` 只检查 command，不检查包长。上层 GUI `openpst/sahara` 不读取 `clientCommand.imageTxStatus`，也没有对 CMD_READY 后 4 字节做解析或分支处理 `[S4][S41]`。libopenpst 的 client command 枚举只到 `0x07`，而 2026 公版规范包含 `0x08 Get Command ID list` 和 `0x09 Get DDR training data`，说明其快照早于公开 command mode 细节成熟期 `[S1][S4]`。

工程补充说明：CMD_READY 的公版口径是 **8 字节空包**，只有 command 和 length 两个字段。libopenpst 的 12 字节结构没有可考证的独立协议依据，只能考证为该库自身的历史结构残留：它把 DONE_RESP 的“包头 + `imageTxStatus`”模板复制给 CMD_READY，字段后续未被使用，又因不校验长度而长期保留。12 字节不能证明设备真的发送 12 字节，也不能写成标准定义或协议版本差异；它只作为单库历史例外保留。

### 10.7 错误码 0x25 名称：无公版符号名下的实现命名空间

内核 Sahara 规范文档没有 numeric error/status code 表，也没有 `0x25` 这个数值或名称；文档只把 status 泛称为 success 或 error code `[S1]`。因此公版规范层没有 `0x25` 的标准名称。

开源实现中，libopenpst 明确定义：

```c
kSaharaStatusImageAuthFailure = 0x25
```

bkerler/edl 的符号名与之相同：

```python
SAHARA_NAK_IMAGE_AUTH_FAILURE = 0x25
```

这说明 `IMAGE_AUTH_FAILURE` 是 libopenpst 与 bkerler 共同使用的开源符号名 `[S4][S5]`。

bkerler 的 0x25 行内注释和 `ErrorDesc[0x25]` 写的是 `Invalid ELF hash table size.  Too bit or small.`，但这属于该文件注释与 `ErrorDesc` 的整体错位：同一错位还使 `ErrorDesc[0x00]` 写成 `Invalid command received in current state`、`ErrorDesc[0x26]` 写成 `Invalid IMG Hash Table Size`。因此这里应取符号名，不取错位注释 `[S5]`。

`linux-msm/qdl` 的 `sahara_status_str()` 对 `case 0x25` 返回：

```c
"failed to find valid ELF image entry address"
```

这是主机侧日志显示字符串，不是协议符号名，也不是报文内容。qdlrs/qedl-sahara 没有给 `0x25` 建立稳定符号名，只把 NAK 数值或错误对象透传 `[S8][S23][S38]`。

工程补充说明：`0x25` 没有公版标准名；开源符号名口径以 libopenpst/bkerler 的 `IMAGE_AUTH_FAILURE` 为主流实现名。qdl 的 `failed to find valid ELF image entry address` 是单库显示字符串，不能写成 `0x25` 的标准别名，也不能把 `0x25` 改名为 ELF entry address。bkerler 的 0x25 注释与 `ErrorDesc` 因整体错位，不作为名称依据。

### 10.8 64 位内存表条目：规范留白下的 64B 工程约定

内核 Sahara 规范定义了 memory debug 与 64-bit memory debug packet 的包格式。后者把 memory table address 与 memory table length 都写成 8 字节；规范也说明 host 读取 table 后要 `decode each entry`，但没有给出 memory table entry 的字段表或宽度，因此规范层没有公版表项布局 `[S1]`。

`linux-msm/qdl` 的 64 位表项结构是：

```c
struct sahara_debug_region64 {
	uint64_t type;
	uint64_t addr;
	uint64_t length;
	char region[20];
	char filename[20];
};
```

`sahara_debug64()` 使用：

```c
num_regions = (size_t)n / sizeof(table[0]);
```

该结构按 C ABI 为 64 字节：三个 8 字节字段 + 两个 20 字节数组，末尾按 8 字节对齐 `[S8]`。

高通公开的 `qdlrs` 使用：

```rust
#[repr(C)]
pub struct RamdumpTable64 {
    save_pref: u64,
    base: u64,
    len: u64,
    description: [u8; 20],
    filename: [u8; 20],
}
```

并以 `entry_size = size_of::<RamdumpTable64>()` 计算表项数量，同样为 64 字节；无参数时按 `save_pref != 0` 过滤 `[S23]`。

bkerler/edl 的 `parttbl_64bit()` 要求 `(0x3 * 8) + 20 + 20` 字节；`debug_mode()` 中 `pktsize = 8 + 8 + 8 + 20 + 20`，并断言 `memory_table_length % pktsize == 0`。其字段为 `save_pref`、`mem_base`、`length`、`desc[20]`、`filename[20]`，也是 64 字节；32 位路径则是 `4 + 4 + 4 + 20 + 20 = 52` 字节 `[S5][S6]`。

libopenpst 只定义 32 位 packed `SaharaMemoryTableEntry`（u32 unknown1/address/size + name[20] + filename[20]，共 52 字节）；其 `SaharaMemoryDebug64Request` 仍用 u32 地址/长度，是已知实现缺陷，不能作为 64 位表项宽度依据 `[S4]`。qedl-sahara 当前公开 `protocol.rs` 未给出 64 位表项结构，不作为宽度证据。

三个主流实现把首字段都放在 offset 0 且为 8 字节，但语义不同：qdl 称 `type`，qdlrs 与 bkerler 称 `save_pref`。这是工具语义差异，不是布局差异。

工程补充说明：规范不给公版表项布局；主流开源实现的 64 位内存表项为 **64B**，布局是三个 8 字节字段 + 20 字节描述/region + 20 字节 filename。文档只写“64 位常见 64B”，不把首字段固定写成 `type` 或 `save_pref` 的公版名；32 位常见 52B 保持不变。libopenpst 的 64 位请求字段宽度错误单独标注为实现缺陷。

### 10.9 client command 范围：规范表、老工具链表与社区扩展表

内核 Sahara 规范文档的 `Client commands` 表只列出两项：

```rst
Client commands
===============

+------------+-------------+--------------------------------------+
| Client ID | Length | Description                          |
+------------+-------------+--------------------------------------+
| 0x8 | 4 | Get Command ID list.                 |
+------------+-------------+--------------------------------------+
| 0x9 | 4 | Get DDR training data.               |
+------------+-------------+--------------------------------------+
```

规范的 `Command execute packet` 只说明 host 通过 `Client Command` 字段指定要执行的 client command：

```rst
+-----------+-------------+--------------------------------------+
| Field     | Length      | Description                          |
|           | (bytes)     |                                      |
+-----------+-------------+--------------------------------------+
| Command   | 4           | Command identifier code              |
+-----------+-------------+--------------------------------------+
| Length    | 4           | Length of the packet(in bytes)       |
+-----------+-------------+--------------------------------------+
| Client    | 4           | Client Command to be executed.       |
| Command   |             |                                      |
+-----------+-------------+--------------------------------------+
```

规范没有定义 client command 的最小值、最大值、完整枚举或封闭范围 `[S1]`。

规范给出的 DDR training data 流程展示了动态发现方式：

```text
The host receives CMD_READY and starts to get command IDs to be executed.
The target sends CMD_ID = 9 to push DDR calibration data to host.
The host executes CMD_ID = 9 to get DDR calibration data from the target.
```

对应 packet flow 片段为：

```text
| CMD_EXEC (cmd id = 8, Get command ID to be executed)
| CMD_EXEC_RESP (cmd id: 8, resp len = 4)
| CMD_EXEC_GET_DATA (ID = 0x8)
| RAW_DATA (0x00000009)
```

也就是说，host 先通过 `CMD_EXEC(0x08)` 获取设备支持的 command ID，再通过返回的 `0x09` 执行 DDR training data 读取；规范语境中的 `0x08/0x09` 属于 DDR training data 流程 `[S1]`。

libopenpst 的早期工具链表只定义 `0x00–0x07`：

```c
enum SaharaClientCmd {
	  kSaharaClientCmdNop                    = 0x00,
	  kSaharaClientCmdSerialNumRead          = 0x01,
	  kSaharaClientCmdMsmHWIDRead            = 0x02,
	  kSaharaClientOemPkHashRead             = 0x03,
	  kSaharaClientCmdSwitchDMSS             = 0x04, // haven't found a device/mode this works on
	  kSaharaClientCmdSwitchToStreamingDload = 0x05, // haven't found a device/mode this works on
	  kSaharaClientCmdReadDebugData          = 0x06,
	  kSaharaClientCmdGetSblVersion          = 0x07,
};
```

其中 `0x04/0x05` 注释明确写着没找到可用设备/模式。这说明 libopenpst 的 `0x00–0x07` 是早期工具链已知命令，不是公版封闭范围 `[S4]`。

bkerler/edl 的实用表在 `0x00–0x07` 基础上加入规范的 `0x08/0x09`，并加入社区 v3 扩展 `0x0A`：

```python
class exec_cmd_t:
    SAHARA_EXEC_CMD_NOP = 0x00
    SAHARA_EXEC_CMD_SERIAL_NUM_READ = 0x01
    SAHARA_EXEC_CMD_MSM_HW_ID_READ = 0x02
    SAHARA_EXEC_CMD_OEM_PK_HASH_READ = 0x03
    SAHARA_EXEC_CMD_SWITCH_TO_DMSS_DLOAD = 0x04
    SAHARA_EXEC_CMD_SWITCH_TO_STREAM_DLOAD = 0x05
    SAHARA_EXEC_CMD_READ_DEBUG_DATA = 0x06
    SAHARA_EXEC_CMD_GET_SOFTWARE_VERSION_SBL = 0x07
    SAHARA_EXEC_CMD_GET_COMMAND_ID_LIST = 0x08
    SAHARA_EXEC_CMD_GET_TRAINING_DATA = 0x09
    SAHARA_EXEC_CMD_READ_CHIP_ID_V3 = 0x0A  # V3 Extended Chip Info (MSM_ID, OEM_ID, MODEL_ID)
```

`0x0A READ_CHIP_ID_V3` 的注释明确是 V3 Extended Chip Info；它是社区/v3 实用扩展，不改变公版 client command 范围 `[S5]`。

`linux-msm/qdl` 的 C 实现只定义并使用芯片信息查询子集：

```c
#define SAHARA_EXEC_CMD_SERIAL_NUM_READ    0x01
#define SAHARA_EXEC_CMD_MSM_HW_ID_READ     0x02
#define SAHARA_EXEC_CMD_OEM_PK_HASH_READ   0x03
#define SAHARA_EXEC_CMD_READ_CHIP_ID_V3    0x0a
```

其命令执行函数是：

```c
static int sahara_command_exec(struct qdl_device *qdl, uint32_t client_cmd,
			       void *buf, size_t buf_len, size_t *out_len)
```

并按 HELLO 版本选择读取路径：

```c
if (version < 3) {
    if (sahara_command_exec(qdl, SAHARA_EXEC_CMD_MSM_HW_ID_READ,
			    payload, sizeof(payload), &len) == 0 && len >= 8) {
        ...
    }
} else {
    if (sahara_command_exec(qdl, SAHARA_EXEC_CMD_READ_CHIP_ID_V3,
			    payload, sizeof(payload), &len) == 0 && len >= 44) {
        ...
    }
}
```

qdl 没有 `GET_COMMAND_ID_LIST`、没有 `GET_TRAINING_DATA`，也没有 client command 最小值、最大值或范围数组；返回长度检查不是命令 ID 范围检查 `[S8]`。

高通公开的 `qdlrs` 只定义更小的查询子集：

```rust
#[derive(Copy, Clone, Debug, PartialEq, Deserialize_repr, Serialize_repr)]
#[repr(u32)]
pub enum SaharaCmdModeCmd {
    Nop = 0x0,
    ReadSerialNum = 0x1,
    ReadHwId = 0x2,
    ReadOemKeyHash = 0x3,
}
```

这里没有 `0x08/0x09/0x0A`，说明 qdlrs 同样只是子集实现，而不是完整范围定义 `[S23]`。

“并非所有实现支持”应分三层理解：

- 规范层：规范列出 client command，不等于所有设备固件都实现这些命令。设备支持 command mode，不代表支持所有 client command；设备支持 `0x02/0x03/0x0A` 这类芯片信息命令，也不代表支持 `0x08/0x09`。`0x08/0x09` 的规范语境是 DDR training data 流程。
- 主机工具层：主机工具是否实现 `0x08` 差别很大。bkerler/edl 定义并实现 `GET_COMMAND_ID_LIST`；libopenpst 止于 `0x07`；linux-msm/qdl 只有 `0x01/0x02/0x03/0x0A`；qdlrs 只有 `0x00–0x03`。因此，通过 `CMD_EXEC(0x08)` 动态发现是规范给出的机制，但不是所有工具都会这么做。
- 目标设备层：即便主机能发 `0x08`，目标也可能不提供该命令，可能表现为 END_IMAGE_TX 带错误状态、`0x1F unsupported client command`，或实现层面根本不走该流程。这说明该设备或该状态不支持该 client command，不能反证 `0x08` 不是规范命令。

工程补充说明：client command 没有封闭公版范围。文档应分层写三类来源：

1. 规范表：`0x08 Get Command ID list`、`0x09 Get DDR training data`。
2. 老工具链表：libopenpst 的 `0x00–0x07`。
3. 社区/v3 实用扩展表：bkerler 的 `0x08/0x09/0x0A`，其中 `0x0A READ_CHIP_ID_V3` 用于 v3 芯片信息；qdl/qdlrs 只包含芯片信息查询子集，不代表完整范围。

动态发现应优先通过 `CMD_EXEC(0x08)`，但必须写成“若设备和工具链支持”；不能写成所有实现必然支持，也不能把 `0x00–0x0A` 写成标准范围。

---

## 11. 最小可用检查清单

```text
[ ] 首包是不是 0x01 HELLO？不是就 RESET 或判断已在 Firehose/NAND。
[ ] HELLO 按 48B 解析；记录 version / compatible / max_len / mode。
[ ] HELLO_RESP 发 48B；0x10 填 0（成功），0x14 填 mode。
[ ] 收到 0x03 还是 0x12？后者按 8B image_id/offset/length 解析。
[ ] RAW_DATA 严格按请求长度发送，无包头。
[ ] END_IMAGE_TX.status 非 0 时先解析状态，不要发 DONE。
[ ] DONE 后消费 DONE_RESP / 后续包。
[ ] 读芯片信息：v2 用 0x02/0x03；v3 用 0x0A。
[ ] loader 不匹配时比较签名公钥哈希，不是文件 SHA256。
[ ] 遇到 0x1F 先想到 v3 client command 兼容（因果为推断）；遇到 0x21 先查签名根。
[ ] 0x12 是 2.8、0x14 是 3.0；v3 判据是 version>=3 + 0x02/0x03 不响应 + 0x0A。
[ ] 超时记录超时点与最后一包，区分协议超时与链路问题。
```

---

## 12. 参考来源

| 编号 | 类型 | 内容 | URL |
|---|---|---|---|
| S1 | 规范补丁 | `[PATCH v8 1/7] Add documentation for Sahara protocol`（HELLO/HELLO_RESP 表、命令表、流程） | https://lkml.iu.edu/2610.1/09435.html |
| S2 | 规范补丁 | `[PATCH v1 01/12] Add documentation for Sahara protocol` | https://lore-kernel.gnuweeb.org/20250825101926.2160554-2-kishore.batta@oss.qualcomm.com |
| S3 | 内核实现 | qaic Sahara 驱动 diff（版本宏、长度宏、结构体、64 位 dump） | https://kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/diff/drivers/accel?h=v6.14-rc5&id=93accc16a8d45a44e1f51fdf2c6014feedb13d27 |
| S4 | 源码 | libopenpst `sahara.h` | https://raw.githubusercontent.com/openpst/libopenpst/master/include/qualcomm/sahara.h |
| S5 | 源码 | bkerler/edl `sahara_defs.py` | https://raw.githubusercontent.com/bkerler/edl/master/edlclient/Library/sahara_defs.py |
| S6 | 源码 | bkerler/edl `sahara.py` | https://raw.githubusercontent.com/bkerler/edl/master/edlclient/Library/sahara.py |
| S7 | README | bkerler/edl Sahara V3 支持说明 | https://raw.githubusercontent.com/bkerler/edl/master/README.md |
| S8 | 源码 | linux-msm/qdl `src/sahara.c` | https://raw.githubusercontent.com/linux-msm/qdl/master/src/sahara.c |
| S9 | README | linux-msm/qdl README（VID/PID 匹配说明） | https://raw.githubusercontent.com/linux-msm/qdl/master/README.md |
| S10 | Rust 文档 | qedl-sahara `protocol.rs` | https://docs.rs/qedl-sahara/latest/src/qedl_sahara/protocol.rs.html |
| S11 | Rust 文档 | qedl-sahara `session.rs` | https://docs.rs/qedl-sahara/latest/src/qedl_sahara/session.rs.html |
| S12 | 第三方实测 | EDL loader key wall（48B HELLO_RSP、reserved、0x21、楔住） | https://www.getyahrootback.com/research/edl-loader-key-wall |
| S13 | XDA | Nothing Phone (2)：v3 + `Error 0x1f` | https://forum.xda-developers.com/t/help-nothing-phone-2-hard-brick-edl-mode-9008-loops-sahara-error-0x1f-pipe-error-32.4790474 |
| S14 | XDA | Redmi 15C：v3 输出与自动检测失败 | https://xdaforums.com/t/information-codesources-for-the-xiaomi-redmi-note-15-c-series.4776542/page-4 |
| S15 | XDA | REDMAGIC 10 Pro：reserved/DONE 后行为冲突 | http://forums.xda-developers.com/t/redmagic-10-pro.4711211/post-90339819 |
| S16 | crate 文档 | qedl-sahara workflow | https://lib.rs/crates/qedl-sahara |
| S17 | 官方文档 | 96Boards QDL / Sahara / Firehose 指南 | https://www.96boards.org/documentation/consumer/guides/qdl.md.html |
| S18 | 社区研究 | 0x13 状态机相关公开研究（仅高层引用） | https://www.cnblogs.com/hicode002/p/19648434 |
| S19 | 源码 | QSaharaServer `sahara_protocol.h` | https://github.com/Starlightbotanist/QSaharaServer/blob/main/sahara_protocol.h |
| S20 | 源码 | libqmi `qfu-sahara-message.h` / `.c` | https://gitee.com/wsgdb/libqmi/blob/1.24.2/src/qmi-firmware-update/qfu-sahara-message.h |
| S21 | 源码 | QSaharaServer `sahara_protocol.c`（HELLO_RESP reserved0..5 = 1..6） | https://raw.githubusercontent.com/Starlightbotanist/QSaharaServer/main/sahara_protocol.c |
| S22 | 源码 | Quectel QLog `sahara-ramdump.c`（模组 ramdump，reserved0..5 = 1..6） | https://github.com/JerryM-Quectel/QLog/blob/main/sahara-ramdump.c |
| S23 | 源码 | Qualcomm qdlrs `qdl/src/sahara.rs`（HelloResp unk0..unk5 = 0；只定义 `SAHARA_STATUS_SUCCESS`，NAK 不命名） | https://raw.githubusercontent.com/qualcomm/qdlrs/main/qdl/src/sahara.rs |
| S24 | 源码 | libopenpst `sahara_serial.cpp`（HelloResponse 零初始化） | https://raw.githubusercontent.com/openpst/libopenpst/master/src/qualcomm/sahara_serial.cpp |
| S25 | README | qedl-rs README（Rust EDL/Sahara/Firehose 工具链） | https://github.com/baiyao105/qedl-rs |
| S27 | 源码 | Qualcomm qdlrs CLI `--skip-hello-wait`（help 原文 Work around missing HELLO packet） | https://raw.githubusercontent.com/qualcomm/qdlrs/main/cli/src/main.rs |
| S28 | 源码 | Quectel QModemHelper `ql-qdl-sahara.c` | https://github.com/quectel-official/QModemHelper/blob/main/ql-qdl-sahara.c |
| S29 | commit | bkerler/edl e018243 “Updates”（请求侧字段改名） | https://api.github.com/repos/bkerler/edl/commits/e018243c2ce899a605dcba27bacb04921a3ff81c |
| S30 | commit | bkerler/edl a411f60 “Add support for Nothing Phones, add support for qc sahara v3” | https://api.github.com/repos/bkerler/edl/commits/a411f608ff9635fa107b8f49e178a9dc202ecc6d |
| S31 | GitHub issue/PR 检索 | `cmd_hello`、`HELLO_RESP`、`max_cmd_len` 检索结果 | https://api.github.com/search/issues?q=repo%3Abkerler%2Fedl+cmd_hello |
| S32 | 官方文档 | linux-msm/qdl `docs/ramdump.md`（900e crash dump + Sahara 内存段） | https://github.com/linux-msm/qdl/blob/master/docs/ramdump.md |
| S33 | 官方文档 | Qualcomm Ubuntu host setup（05c6:9008、udev `idProduct=="9008"`、QDL mode） | https://docs.qualcomm.com/bundle/publicresource/topics/80-70017-253Y/ubuntu_host.html |
| S34 | 官方文档 | Qualcomm PCAT crash collection parameters（`QUSB_BULK_SN` 示例） | https://docs.qualcomm.com/doc/80-88500-3/topic/111_Crash_collection.html |
| S35 | XDA | Xiaomi Firehose 讨论帖：900E = Qualcomm CrashDump mode，test point 回 9008 | https://forum.xda-developers.com/goto/post?id=89621052 |
| S36 | GitHub issue | bkerler/edl #505：主存储异常时 “go to 9008 (or sometimes 900e)” | https://github.com/bkerler/edl/issues/505 |
| S38 | Rust 文档 | qedl-sahara `SaharaError::Nak { code: u32 }` | https://docs.rs/qedl-sahara/latest/qedl_sahara/error/enum.SaharaError.html |
| S39 | 官方驱动补丁 | Qualcomm/Kishore Batta `[PATCH v1 08/12] drivers: soc: qcom: Support Sahara command mode packets(READY and EXECUTE)`（CMD_READY 长度 `0x8` 与长度校验） | https://lore-kernel.gnuweeb.org/20250825101926.2160554-9-kishore.batta@oss.qualcomm.com |
| S40 | 源码提交 | libopenpst 初始提交 `b7659f0c`（12B `SaharaCommandReadyResponse` 已存在） | https://github.com/openpst/libopenpst/commit/b7659f0c81fbab5ac64d4280dc3ade03f87475a5 |
| S41 | 源码 | openpst/sahara `sahara_window.cpp`（未使用 `clientCommand.imageTxStatus`） | https://raw.githubusercontent.com/openpst/sahara/master/src/sahara_window.cpp |
| S42 | 代码检索 | grep.app 精确检索 `SaharaCommandReadyResponse`（仅命中 libopenpst 两个文件） | https://grep.app/search?q=SaharaCommandReadyResponse |
| S43 | 官方驱动补丁 | Qualcomm/Kishore Batta `[PATCH v3 7/9] bus: mhi: Capture DDR training data using command mode`（CMD_READY 长度 `0x8`、错误字符串 `%u`） | https://lkml.indiana.edu/2603.1/03583.html |
| S44 | 官方驱动补丁 | Qualcomm/Kishore Batta `[PATCH v4 7/9] bus: mhi: Capture DDR training data using command mode`（CMD_READY 长度 `0x8`、错误字符串 `%u`） | https://lwn.net/ml/all/20260319-sahara_protocol_new_v2-v4-7-47ad79308762@oss.qualcomm.com |
| S45 | 官方驱动补丁 | Qualcomm/Kishore Batta `[PATCH v9 6/7] bus: mhi: Capture DDR training data via command mode`（CMD_READY 长度 `0x8`、错误字符串 `%u`） | https://marc.info/?m=179188144938604 |
| S46 | 官方规范补丁 | Qualcomm/Kishore Batta `[PATCH v3 1/9] Add documentation for Sahara protocol`（`0x14` Write data packet 定义） | https://lore-kernel.gnuweeb.org/mhi/20260310-sahara_protocol_new_v2-v3-1-994ea4b0d5ad@oss.qualcomm.com/ |
| S47 | 官方规范补丁 | Qualcomm/Kishore Batta `[PATCH v4 1/9] Add documentation for Sahara protocol`（`0x14` Write data packet 定义） | https://lore.gitlab.freedesktop.org/20260319-sahara_protocol_new_v2-v4-1-47ad79308762@oss.qualcomm.com |
| S48 | 官方规范补丁 | Qualcomm/Kishore Batta `[PATCH v6 1/7] Add documentation for Sahara protocol`（`0x14` Write data packet 定义） | https://lists.freedesktop.org/archives/dri-devel/2026-July/581414.html |
| S49 | 官方规范补丁 | Qualcomm/Kishore Batta `[PATCH v7 1/7] Add documentation for Sahara protocol`（`0x14` Write data packet 定义） | https://lists.freedesktop.org/archives/dri-devel/2026-October/603156.html |

> 本文以公开资料为主；不同实现差异按公版规范与工程实现补充的关系整理。
