# netx 功能介绍

> 本地优先的网络链路诊断 CLI · Blood v0.0.25 实现 · MVP v0.1

## 1. 产品概览

`netx` 面向开发者和运维人员，把日常网络排障中分散的系统命令、VPN 客户端、SSH、数据库客户端和网络工具串成一条可解释、可复现、可分享的诊断流程，帮助快速回答三个问题：

- **请求卡在哪一段？**（DNS、路由、SSH、TCP、TLS 还是 HTTP）
- **现有证据是什么？**（执行位置、目标、命令、退出码、stdout / stderr、阶段耗时）
- **下一步应该检查什么？**（失败后仍输出已有结果，并对依赖项明确标注 `SKIP`）

`netx` 不重新实现 `ping`、`dig`、`mtr`、`curl`、OpenSSH 等成熟工具，而是负责组织检查、收集证据、解释结果和生成文本 / JSON 报告。

### 设计原则

1. **失败可追查**：能分类就说明失败阶段；不能分类就透出具体错误、执行位置、命令、退出码和原始输出，不把猜测写成结论。
2. **只读优先**：默认只检查，不修改 DNS、路由、网卡、VPN、防火墙或系统配置。
3. **分段定位**：每项结果标明执行位置（本机 / 跳板机）和实际目标地址。
4. **复用成熟工具**：DNS 用 `std.sys.Dns`，TCP 用 `std.sys.Net.connect`，HTTP/TLS 用系统 `curl`，SSH 用系统 OpenSSH。
5. **本地优先**：默认不上传任何网络信息，不依赖云端账号或服务。
6. **先跑通再完善**：第一版聚焦 `doctor`、`check`、`diagnose` 三个核心命令。

---

## 2. 快速开始

```bash
# 检查本机环境与依赖
./netx doctor

# 快速检查一个目标
./netx check example.com
./netx check 192.168.0.75:3306
./netx check https://api.example.com/health

# 检查本机到目标的链路（不需要配置文件）
./netx diagnose 192.168.0.75:3306
./netx diagnose https://api.example.com/health

# 经过 SSH 跳板机检查完整链路（不需要配置文件）
./netx diagnose 192.168.0.75:3306 --bastion prod-bastion

# 连续采样看板（不需要配置文件）
./netx watch 192.168.0.75:3306 --bastion prod-bastion --interval 2s --duration 10m
./netx watch https://api.example.com/health --samples 3 --jsonl

# 可选：使用配置文件里的命名 profile
./netx diagnose rds-prod
./netx watch rds-prod

# JSON 输出（stdout 只输出 JSON）
./netx check https://api.example.com/health --json
./netx diagnose 192.168.0.75:3306 --bastion prod-bastion --json > ./rds-result.json
```

配置文件是**可选的**：直接传 `host:port` 或 `http(s)://URL` 时不会读取任何 YAML；只有传 profile 名称（如 `rds-prod`）时才读取 `~/.config/netx/config.yaml` 或用 `--config PATH` 指定的文件。示例配置见 [`examples/config.yaml`](../examples/config.yaml)。

---

## 3. 命令详解

### 3.1 `netx doctor`：检查当前诊断环境

检查并展示：

- 操作系统、版本、网络接口、默认路由
- DNS 配置（通过 `scutil --dns` 或 `/etc/resolv.conf` 读取；解析能力由 `check` 验证）
- HTTP / HTTPS / SOCKS 代理配置：读取环境变量（`HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY`、`SOCKS_PROXY` 及小写形式）和 macOS 系统代理（`scutil --proxy`），只显示是否设置与来源，**默认不打印地址、端口和凭证**
- 必需工具：`ssh`、`curl`
- 可选工具：`nc`、`dig`、`tailscale`

输出示例：

```text
netx doctor

Environment
  ✓ OS              macOS 15.4 / arm64
  ✓ Interfaces      lo0, en0, en1, en2, en3, en4, en5, en6 (+4 more)
  ✓ Default route   en0 → 192.168.1.1
  ✓ DNS             192.168.1.1, 1.1.1.1, 8.8.8.8
  ✓ HTTP proxy      configured (system, value hidden)
  ✓ HTTPS proxy     configured (system, value hidden)
  ✓ SOCKS proxy     configured (system, value hidden)

Dependencies
  ✓ ssh             found
  ✓ curl            found
  ✓ nc              found
  – dig             not found (optional)
  – tailscale       not found (optional; integration planned)

Result: environment collected · SSH / HTTP probes available
```

行为说明：

- 必需工具 `ssh` / `curl` 缺失会使 `doctor` 返回退出码 `1`。
- 可选工具缺失标记为 `SKIP`（`not found (optional)`），不影响整体成功。
- 代理检测合并环境变量与 macOS 系统代理：仅环境变量时显示 `env`，仅系统代理时显示 `system`，两者都有显示 `env + system`；空字符串或空白值视为未设置；`ALL_PROXY` 作为 HTTP/HTTPS/SOCKS 的回退环境变量；系统代理配置读取失败时标为 `WARN` 并保留具体错误，不影响 doctor 其余结果。
- 环境信息读取失败显示具体错误（命令、退出码、stderr 等），不阻塞其他项目继续输出。
- 接口列表过长时文本输出折叠为前 8 项 + `(+N more)`，JSON 保留完整列表。

---

### 3.2 `netx check <target>`：快速检查一个目标

支持三类目标，自动按类型执行检查：

| 目标类型 | 示例 | 检查阶段 |
|---|---|---|
| 域名 | `example.com` | DNS 解析地址（IPv4 / IPv6）与耗时 |
| `host:port` | `192.168.0.75:3306`、`[2001:db8::1]:443` | DNS（IP 字面量跳过）、本机路由选择、TCP 建连 |
| HTTP(S) URL | `https://api.example.com/health` | 系统 `curl` 的 DNS、TCP、TLS（HTTPS）、HTTP 状态码与阶段耗时 |

#### 域名

```text
netx check
target   example.com

  ✓ DNS   23 ms  2 address(es) resolved
      IPv4       104.20.23.154, 172.66.147.243

Summary
  all checks passed
```

#### `host:port`

执行顺序：

1. **DNS**：解析主机名；IP 字面量跳过并说明 `literal address; DNS lookup not needed`。
2. **Route**：macOS 使用 `route -n get <ip>`，Linux 使用 `ip route get <ip>`，解析出口网卡和网关。路由读取失败标为 `WARN`，不替代后续 TCP 结果。
3. **TCP**：按解析结果顺序尝试连接，记录每次尝试和首个成功地址；失败时保留底层 `IoError` 类型与信息。

连接拒绝示例（退出码 `1`）：

```text
netx check
target   127.0.0.1:1

  – DNS     0 ms  literal address; DNS lookup not needed
      address    127.0.0.1
  ✓ Route   7 ms  lo0 (direct)
      at         local · 127.0.0.1
  ✗ TCP     0 ms  TCP connection failed: connection refused
      attempt 1  127.0.0.1:1 — connection refused
      error      tcp_refused · Connection refused (127.0.0.1:1)

Summary
  TCP failed
```

#### HTTP(S) URL

- 通过系统 `curl` 执行 GET，**不跟随重定向**（不传 `-L`）。
- 从 `curl --write-out` 解析阶段耗时、远端 IP / 端口、HTTP 状态码；无法取得的字段不伪造。
- 收到 HTTP 4xx / 5xx 时，TCP / TLS 仍为 `PASS`，HTTP 项标为 `FAIL` 并给出 `http_status` 和状态码，不会误报成“TCP 不通”。
- 独立 DNS / TCP 探测与 `curl` 请求不假定使用同一个 IP 或代理路径（`curl` 默认沿用 `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` 等环境变量；`doctor` 会展示 macOS 系统代理状态，但不会自动把它注入 `curl`，如需 HTTP 检查走代理请设置对应环境变量）。

成功示例：

```text
netx check
target   https://example.com

  ✓ DNS     4 ms  curl DNS lookup · 4 ms · peer 104.20.23.154:443
  ✓ TCP     0 ms  104.20.23.154:443 · TCP connected · 0 ms
  ✓ TLS   365 ms  TLS handshake completed · 365 ms
  ✓ HTTP   89 ms  HTTP 200 · 458 ms total
      timings    DNS 4 ms · TCP 4 ms · TLS 369 ms · first byte 458 ms · total 458 ms
      remote     104.20.23.154:443

Summary
  all checks passed
```

HTTP 404 时文本会突出 HTTP 状态，原始 `curl` 命令与 write-out 仅在 JSON 中保留：

```text
netx check
target   https://api.example.com/missing

  ✓ DNS     2 ms  curl DNS lookup · 2 ms · peer 203.0.113.5:443
  ✓ TCP     0 ms  203.0.113.5:443 · TCP connected · 0 ms
  ✓ TLS    80 ms  TLS handshake completed · 80 ms
  ✗ HTTP   35 ms  HTTP 404 (service responded) · 117 ms total
      timings    DNS 2 ms · TCP 2 ms · TLS 82 ms · first byte 117 ms · total 117 ms
      remote     203.0.113.5:443
      error      http_status

Summary
  HTTP failed
```

常见失败分类：

| 阶段 | `error_class` 示例 | 说明 |
|---|---|---|
| DNS | `dns_not_found`、`dns_temporary_failure`、`dns_server_failure`、`dns_timeout`、`dns_resolution_failed` | 解析失败或超时 |
| 本机路由 | `route_lookup_failed`、`route_timeout`、`route_unavailable`、`route_parse_failed` | 路由信息读取失败（`WARN`） |
| TCP | `tcp_refused`、`tcp_timeout`、`tcp_host_unreachable`、`tcp_network_unreachable`、`tcp_connect_failed` | 建连失败 |
| TLS | `tls_handshake_failed`、`tls_certificate_error`、`tls_timeout` | 握手 / 证书 / 超时 |
| HTTP | `http_status`、`http_timeout`、`http_empty_reply`、`http_receive_error`、`http_partial_response` | 已建连后的应用层失败 |
| 工具/命令 | `tool_missing`、`timeout`、`command_failed`、`curl_output_unparsed` | 缺少工具、超时或输出无法解析 |

---

### 3.3 `netx diagnose <host:port | URL | profile>`：诊断目标链路

默认直接传 `host:port` 或 `http(s)://URL`，不需要配置文件：

```bash
# 本机直达：DNS / 本机路由 / TCP
netx diagnose 192.168.0.75:3306

# URL：本机 curl 的 DNS / TCP / TLS / HTTP
netx diagnose https://api.example.com/health

# 经过 SSH 跳板机：本机环境 / SSH / 远端路由 / 远端 TCP
netx diagnose 192.168.0.75:3306 --bastion prod-bastion

# 可选：使用 YAML profile 名称
netx diagnose rds-prod
```

选项：

| 选项 | 说明 |
|---|---|
| `<target>` | `host:port`（如 `192.168.0.75:3306`、`[2001:db8::1]:3306`）、`http(s)://URL`，或 YAML 中的 profile 名称 |
| `--bastion <alias>` | 可选；指定后增加 SSH 跳板机、远端路由、远端 TCP 三段检查；配置 profile 时可用它覆盖 `path.bastion`；URL 目标暂不支持与 `--bastion` 组合 |
| `--timeout <DUR>` | 可选；直接模式默认 `5s`，profile 模式默认使用配置中的 `timeout`，此参数可覆盖 |
| `--config <PATH>` | 可选；仅当 target 是 profile 名称时读取 YAML（默认 `~/.config/netx/config.yaml`） |
| `--json` | stdout 只输出 JSON |

`--bastion` 模式固定执行四个检查点：

```text
Local environment（本机）
  → SSH bastion（本机发起）
  → Remote route（跳板机执行）
  → Remote TCP（跳板机执行）
```

- **Local network**：本机默认路由、DNS 配置、`ssh` 工具是否存在。环境读取失败标 `WARN` 并保留错误，不阻断后续检查。
- **SSH bastion**：`ssh -T -o BatchMode=yes -o ConnectTimeout=N <bastion> true`，复用 `~/.ssh/config`、密钥和 SSH Agent；不保存私钥，不修改 SSH 配置。
- **Remote route**：通过 SSH 在跳板机执行固定命令 `ip route get <host>`，解析 `dev` / `via`。
- **Remote TCP**：通过 SSH 在跳板机执行固定命令 `nc -zv -w <secs> <host> <port>`，验证跳板机到目标的 TCP 可达性；不在目标服务器上执行命令，也不认证业务协议（例如 MySQL 账号口令）。

不指定 `--bastion` 时不读取 YAML 配置：`host:port` 复用 `check` 的探测逻辑做本机 DNS（IP 字面量跳过）/ 路由 / TCP 检查；`http(s)://URL` 通过本机 `curl` 做 DNS / TCP / TLS / HTTP 检查；报告结构与 `--json` 一致。

#### 配置示例（可选，仅用于命名 profile）

```yaml
profiles:
  rds-prod:
    description: Production RDS through bastion
    target:
      host: 192.168.0.75
      port: 3306
      protocol: tcp
    path:
      bastion: prod-bastion   # 对应 ~/.ssh/config 中的 Host 别名
    timeout: 5s               # 支持 ms / s / m，默认 5s
```

字段说明：

| 字段 | 必填 | 说明 |
|---|---|---|
| `profiles.<name>.description` | 否 | 描述文本 |
| `profiles.<name>.target.host` | 是 | 目标主机名 / IPv4 / IPv6，仅允许安全字符（字母、数字、`.`、`-`、`_`、`:`） |
| `profiles.<name>.target.port` | 是 | 目标端口，1–65535 |
| `profiles.<name>.target.protocol` | 否 | 默认 `tcp`，第一版仅支持 `tcp` |
| `profiles.<name>.path.bastion` | 是 | SSH Host 别名，作为 `ssh` 参数传递，不能以 `-` 开头 |
| `profiles.<name>.timeout` | 否 | 单步 / 整体预算基准，默认 `5s` |

配置错误（文件缺失、YAML 语法错误、缺少必填字段、端口非法、协议不支持等）返回退出码 `2`，并在 stderr 给出具体消息。

#### 成功示例

```text
netx diagnose
target   192.168.0.75:3306
path     Local → prod-bastion → 192.168.0.75:3306

  ✓ Local network   8 ms  Default route: en0 → 192.168.1.1 · DNS: 192.168.1.1, 1.1.1.1
      ssh        found (/usr/bin/ssh)
  ✓ SSH bastion    86 ms  prod-bastion · connection established · 86 ms
      at         local · prod-bastion
  ✓ Remote route   42 ms  Bastion has a route to 192.168.0.75 via eth0 → 10.0.0.1
      at         prod-bastion · 192.168.0.75
  ✓ Remote TCP     12 ms  192.168.0.75:3306 · connection established · 12 ms
      at         prod-bastion · 192.168.0.75:3306

Summary
  all checks passed

Note: This test verifies TCP reachability only; it does not authenticate to the service.
```

#### 远端 TCP 失败示例

```text
  ✗ Remote TCP    5.0 s  192.168.0.75:3306 · connection timed out · 5.0 s
      at         prod-bastion · 192.168.0.75:3306
      error      tcp_timeout
      cmd        ssh -T -o BatchMode=yes -o ConnectTimeout=5 prod-bastion 'nc -zv -w 5 192.168.0.75 3306'
      exit       1
      stderr     nc: connect to 192.168.0.75 port 3306 (tcp) failed: Connection timed out

Summary
  Remote TCP check failed; SSH access worked in this test. The error does not establish the root cause.

Note: This test verifies TCP reachability only; it does not authenticate to the service.
```

#### 失败与 `SKIP` 规则

- SSH 认证失败 / 超时 / 主机密钥错误 / DNS 失败等：保留 OpenSSH 原始 stderr 和退出码，`SSH bastion` 标 `FAIL`；认证或主机密钥失败附带手动执行 `ssh <bastion>` 的提示。
- SSH 失败后，`Remote route` 和 `Remote TCP` 标 `SKIP`，`error_class` 为 `dependency_failed` 并说明原因。
- 跳板机缺少 `ip` 或 `nc`：对应检查标 `SKIP`，`error_class` 为 `remote_tool_missing`，不伪造失败；但属于必需检查未完成，整体退出码为 `1`。
- 远端路由失败不覆盖 Remote TCP 结果：即使路由读取失败，仍继续执行 Remote TCP 并分别报告。

### 3.4 `netx watch <host:port | URL | profile>`：连续采样实时看板

```bash
netx watch 192.168.0.75:3306 --interval 2s
netx watch 192.168.0.75:3306 --bastion prod-bastion --interval 2s --duration 10m
netx watch https://api.example.com/health --samples 3 --jsonl
```

在交互终端中原地刷新：

```text
netx watch · 192.168.0.75:3306
every 2s · samples 7 · elapsed 12s

  uptime 85.7% · p50 92 ms · p95 5.1 s · last FAIL

  Local network    ✓ ✓ ✓ ✓ ✓ ✓ ✓
  SSH bastion      ✓ ✓ ✓ ✓ ✓ ✓ ✓
  Remote route     ✓ ✓ ✓ ✓ ✓ ✓ ✓
  Remote TCP       ✓ ✓ ✗ ✗ ✓ ✓ ✓

  latency          ▁▂▃▂▅▇▆▃▂▁▂▃▅▆▇▅▃▂▁  (42 ms – 5.1 s)

  latest           ✗ FAIL · Remote TCP · 192.168.0.75:3306 · connection timed out · 5.0 s
    class  tcp_timeout
    at     prod-bastion · 192.168.0.75:3306
  failures         Remote TCP ×2
  cases            tcp_timeout ×1 · tcp_refused ×1
  timings          Local network 8 ms · SSH bastion 86 ms · Remote route 42 ms · Remote TCP 5.0 s
```

选项：

| 选项 | 默认 | 说明 |
|---|---|---|
| `<target>` | 必填 | `host:port`、`http(s)://URL` 或 profile 名称 |
| `--bastion <alias>` | 无 | 可选；指定后每轮执行完整 SSH 跳板机链路 |
| `--timeout DUR` | `5s`（profile 用配置值） | 每轮的单步超时预算 |
| `--interval DUR` | `2s` | 采样间隔，支持 ms / s / m |
| `--duration DUR` | 无限 | 到达时长后停止（Ctrl-C 也可随时退出） |
| `--samples N` | `0`（无限） | 采样 N 次后停止 |
| `--jsonl` | 关 | 每个样本输出一行 JSON：`{"index":1,"report":{...}}`，不做看板刷新 |
| `--config PATH` | — | 仅当 target 是 profile 名称时读取 YAML |

行为说明：

- 每轮复用一次完整的 `diagnose` 流程（`--bastion` 可选，含 timeout 的单步与整体预算）；直接传 `host:port` 时不需要任何配置文件。
- 聚合统计：uptime（通过样本占比）、P50/P95（样本总耗时）、每个检查点最近 24 次状态历史、延迟 sparkline（最近 32 个样本）、失败阶段 / `error_class` 分布。
- 交互终端（TTY）每轮按终端行列数自适应布局，使用 ANSI 光标上移 + 清行原地覆盖重绘（不做整屏清屏、不污染 scrollback），遵循 `NO_COLOR`；窗口过小时自动切换紧凑布局并截断超宽行，避免自动换行导致错位；非 TTY 输出每样本一行紧凑记录，结束时追加一次纯文本看板汇总。
- `--jsonl` 只输出 JSONL 流，便于脚本采集；适合长跑或接入监控。
- 退出码：所有采样通过返回 `0`；任意一次采样失败返回 `1`；参数 / 配置错误返回 `2`。

---

## 4. 输出样式

### 文本输出

- 标题：`netx doctor` / `netx check` + `target` / `netx diagnose` + `profile`、`target`、`path`。
- 检查项：每项一行，格式为 `  <符号> <名称> <耗时>  <摘要>`，名称与耗时按列对齐：
  - `✓` PASS（绿色）
  - `✗` FAIL（红色）
  - `!` WARN（黄色）
  - `–` SKIP（暗色）
  - `?` UNKNOWN（洋红色）
- 仅当 stdout 是交互式终端且未设置 `NO_COLOR` 时启用 ANSI 颜色；管道、`--json` 与测试输出为纯文本。
- 子证据行缩进 6 个空格，使用两列键值布局（键宽 10，暗色）：
  - `at`：执行位置 / 实际目标（本机且与报告目标一致时省略，减少重复）
  - `timings`：合并后的阶段耗时（如 `DNS 4 ms · TCP 4 ms · TLS 369 ms · first byte 458 ms · total 458 ms`）
  - `remote`：合并后的远端地址（`IP:port`）
  - `IPv4` / `IPv6` / `address` / `ssh` / `hint` 等业务明细
  - `error` / `reason`：失败或跳过原因；错误文本与 `stderr` 相同时只显示 `error` 分类，原文在 `stderr` 行展示一次
  - `cmd` / `exit` / `stdout` / `stderr`：外部命令失败证据（PASS 时文本省略，JSON 保留）
- HTTP 4xx / 5xx 属于服务已响应：文本只突出状态码、耗时和 `http_status`，不打印整条 curl 命令与原始 write-out；完整原始证据在 JSON 中保留。
- 多行 stdout / stderr 按值列缩进对齐。
- 结尾：`Summary`（检查类）或 `Result:`（doctor）；diagnose 附带 `Note:` 说明。
- `doctor` 使用状态符号 + 对齐两列表格，长接口列表自动折叠；代理值永不显示。
- `watch` 看板使用同款状态符号与颜色：顶部显示 uptime / P50 / P95 / 最近状态，中部是检查点状态历史与延迟 sparkline，底部是最新错误、失败阶段 / 分类计数和各阶段耗时。

### JSON 输出（`--json`）

- **stdout 只输出 JSON**；运行提示与错误信息只写 stderr。
- 顶层结构：

```json
{
  "tool": "netx",
  "command": "check",
  "target": "https://api.example.com/health",
  "started_at": "2026-12-28T08:00:00.000000Z",
  "ended_at": "2026-12-28T08:00:00.450000Z",
  "duration_ms": 450,
  "summary": "all checks passed",
  "checks": [
    {
      "name": "HTTP",
      "status": "PASS",
      "required": true,
      "location": "local",
      "target": "https://api.example.com/health",
      "started_at": "2026-12-28T08:00:00.000000Z",
      "ended_at": "2026-12-28T08:00:00.450000Z",
      "duration_ms": 120,
      "summary": "HTTP 200 · 450 ms total",
      "command": "curl ...",
      "exit_code": 0,
      "details": [
        { "label": "total_ms", "value": "450" }
      ]
    }
  ],
  "exit_code": 0
}
```

- 空的可选字段（`profile`、`error_class`、`error`、`command`、`exit_code`、`stdout`、`stderr`、`details` 等）自动省略。
- `diagnose` 额外包含 `profile` 和 `note`。
- 外部命令失败时保留命令、退出码和可取得的 stdout / stderr；超时或启动失败不伪造退出码与输出。

---

## 5. 退出码

| 退出码 | 含义 |
|---|---|
| `0` | 成功（允许可选工具缺失、允许 `WARN`） |
| `1` | 检查失败，或必需检查未完成（必需项 `SKIP` / `UNKNOWN`） |
| `2` | 参数错误、用法错误或配置错误 |

具体底层命令退出码保留在单条结果的 `exit_code` 中，不直接作为 `netx` 整体退出码。

---

## 6. 超时与预算

- **外部命令**：通过 Blood `Command.timeout_ns` 设置硬超时；`curl` 同时设置 `--connect-timeout` / `--max-time`；SSH 同时设置 `ConnectTimeout`；远端 `nc` 使用 `-w`。
- **TCP**：`std.sys.Net.connect` 使用连接超时；解析出多个地址时顺序尝试并共享剩余预算。
- **DNS**：`Probe.Live` 将解析隔离到受控子进程（`std.sys.Process` 超时强杀，子进程内部使用 `std.sys.Dns`），避免阻塞解析突破预算；自身路径不可用时退回进程内解析。
- **整体预算**：`--timeout <DUR>` 控制单步预算，`check` 整体为 `3 × 单步`，`doctor` 为 `4 × 单步`，`diagnose` 使用配置 `timeout` 且整体为 `4 × timeout`。
- 每步实际超时取 `min(剩余整体预算, 单步上限)`；预算耗尽后尚未执行的检查标为 `SKIP`（`timeout_budget_exhausted`），不会无限等待或自动重试。

---

## 7. 架构概览

```text
CLI / Config（@derive(cli.Command)、yaml）
    ↓
Diagnostic Orchestrator（doctor / check / diagnose，固定流程 + 超时预算）
    ↓
Probe 服务接口（service Probe + Probe.Live / Probe.Stub）
    ├── DNS / TCP        std.sys.Dns、std.sys.Net（DNS 超时子进程隔离）
    ├── Route / 系统信息  本机命令 route / scutil / ifconfig / ip / which / uname / sw_vers
    ├── HTTP / TLS       系统 curl
    └── SSH Remote       系统 OpenSSH + 远端固定 ip / nc 命令
    ↓
Evidence Model（Status / CheckResult / Report / Detail，@derive(std.Json)）
    ↓
Formatter（终端文本 / JSON）
```

模块职责：

| 文件 | 职责 |
|---|---|
| `src/model.blood` | 状态、检查结果、报告数据模型，JSON 派生，状态汇总与退出码计算 |
| `src/probe.blood` | `Probe` 服务接口、`.Live` 真实实现、`.Stub` 测试替身与 `ProbeStub` 控制面 |
| `src/config.blood` | YAML Profile 解析与必要字段 / 字符安全校验 |
| `src/doctor.blood` | 本机环境与依赖检查 |
| `src/check.blood` | 目标解析、DNS / 路由 / TCP / `curl` 阶段检查与分类 |
| `src/diagnose.blood` | 配置加载、本机环境、SSH 跳板机、远端路由 / TCP |
| `src/watch.blood` | 连续采样聚合统计与实时看板 / JSONL 输出 |
| `src/format.blood` | 文本样式渲染与 JSON 输出 |
| `src/cli.blood` | 命令定义、参数解析、退出码、内部受限 DNS 子进程入口 |
| `src/util.blood` | 预算、时长解析、命令引用、错误文本与分类辅助 |

---

## 8. 安全与边界

- 默认只读，不修改系统或网络配置，不自动安装工具，不保存凭证或私钥。
- 本地工具通过参数数组调用；远端只执行固定命令（`true`、`ip route get <host>`、`nc -zv -w <secs> <host> <port>`），不提供任意脚本执行入口。
- 配置中的 `target.host` 和 `path.bastion` 经过字符白名单校验；远端命令只拼接校验后的 host 和数字端口，避免 shell 注入。
- 代理只展示是否设置与来源（`env` / `system`）；JSON / 文本都不输出代理主机、端口或凭证。
- 原始错误可能包含内网地址、用户名和本地路径；第一版不承诺完整脱敏，对外分享前请自行检查。
- 不把未审计的 Blood 内置 TLS / HTTP 实现作为诊断依据：TLS / HTTP 证据来自系统 `curl`。
- 第一版文本 / JSON 不承诺长期稳定 Schema；后续版本再扩展 Markdown 报告、统一脱敏与稳定导出。

---

## 9. 测试与质量

```sh
blood check      # 静态检查
blood test       # 96 个测试
blood lint       # 0 error / 0 warning
blood build -o netx
```

测试使用 `Probe.Stub` + `ProbeStub` 控制面、`std.sys.Clock.Test`、`std.sys.Env.Test`、`std.sys.Stdio.Capture`，覆盖：

- 目标解析与配置校验（错误 YAML、缺字段、非法端口 / 协议 / 超时、不安全字符）
- 代理检测（环境变量大小写、`ALL_PROXY`、空值、macOS 系统代理开关、PAC、系统代理读取失败、值隐藏）
- DNS 成功 / 失败 / 超时、IP 字面量跳过
- TCP 成功 / 拒绝 / 超时、路由读取失败与解析失败
- HTTP(S) 成功、4xx、DNS / TCP / TLS 失败、超时、curl 输出无法解析、curl 缺失
- SSH 认证失败 / 超时 / DNS 失败、远端路由 / TCP 失败与工具缺失、`SKIP` 依赖传播
- 单项与整体超时预算、多地址 / 超时参数传递
- JSON 结构、stdout 纯净性、文本样式、代理值隐藏、退出码
- `watch` 聚合统计（uptime / P50 / P95 / 失败分布 / 状态历史 / sparkline）、TTY 相对光标覆盖重绘与 `NO_COLOR`、终端行列自适应 / ANSI 宽度截断、非 TTY 输出、`--jsonl`、`--samples` / `--duration` / 非法参数
- 直接目标解析与无文件模式（`host:port`、`http(s)://URL`、可选 `--bastion` / `--timeout`、本机直达、profile 模式与 CLI 覆盖）

---

## 10. 当前版本范围与后续规划

### v0.1（当前 MVP）

- `doctor`、`check`、`diagnose` 三个诊断命令，以及 `watch` 实时链路看板
- `diagnose` / `watch` 直接接受 `host:port` 或 `http(s)://URL`，`--bastion` 可选，无需配置文件即可使用
- 简单 YAML Profile，一个 SSH 跳板机 + 一个 TCP 目标
- 文本 / JSON 输出、失败分类、原始错误透传、单项与整体超时预算
- macOS（arm64）单文件二进制；`diagnose` 远端按 Linux 适配
- `blood check` / `blood lint` / `blood test` / `blood build` 全部通过

### 后续规划

- **v0.2**：Linux 本机 CLI 适配与多架构交付；Tailscale 状态 / 专用 ping / netcheck；Markdown 报告；扩充离线替身与平台测试。
- **v0.3**：多目标 watch 看板与持久化采样历史；Trippy / MTR 路径诊断；结果对比与失败阶段统计；Windows 评估。
- **v1.0**：完善配置校验；统一脱敏与分享预览；稳定 JSON Schema；安装升级与故障排查文档。
