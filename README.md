# netx

本地优先的网络链路诊断 CLI，用 Blood v0.0.25 实现。把本机环境、DNS、路由、SSH 跳板机、远端路由和 TCP 连通性串成一条可解释、可复查的检查流程。

详细功能介绍与输出示例见 [docs/feature-introduction.md](docs/feature-introduction.md)。

## 安装

运行时不需要安装 Blood 或 Clang；`netx` 是单文件原生二进制，按需调用系统已有工具（如 `curl`、`ssh`、`ip`、`nc`）。

### Homebrew

```bash
brew install donrel/tap/netx
```

### 预编译二进制

从 [GitHub Releases](https://github.com/donrel/netx/releases) 下载对应平台压缩包（macOS arm64 / Linux x86_64 / Linux arm64），解压后运行：

```bash
chmod +x netx
./netx doctor
```

## 命令

```bash
netx doctor
netx check example.com
netx check 192.168.0.75:3306
netx check https://api.example.com/health
netx diagnose 192.168.0.75:3306
netx diagnose 192.168.0.75:3306 --bastion prod-bastion
netx diagnose https://api.example.com/health
netx watch 192.168.0.75:3306 --bastion prod-bastion --interval 2s --duration 10m
netx watch https://api.example.com/health --samples 3 --jsonl
netx diagnose rds-prod                 # 可选：使用配置文件里的命名 profile
netx check https://api.example.com/health --json
netx diagnose 192.168.0.75:3306 --bastion prod-bastion --json > ./rds-result.json
```

- `doctor`：本机 OS / 接口 / 默认路由 / DNS 配置、代理来源（环境变量与 macOS 系统代理，只显示是否设置/来源，不打印地址和凭证）、`ssh` / `curl` 必需工具与 `nc` / `dig` / `tailscale` 可选工具。
- `check <target>`：
  - 域名：DNS 解析地址（IPv4 / IPv6）与耗时。
  - `host:port`：DNS（IP 字面量跳过）、本机路由选择、TCP 建连耗时。
  - `http(s)://URL`：调用系统 `curl` 做 GET（不跟随重定向），输出 DNS / TCP / TLS / HTTP 阶段状态、阶段耗时和 HTTP 状态码。
- `diagnose <host:port | URL | profile>`：默认直接传 `host:port` 或 `http(s)://URL`，无需配置文件；`host:port` 不指定 `--bastion` 时做本机 DNS / 路由 / TCP 检查，指定 `--bastion <ssh-alias>` 后按 `本机 → SSH 跳板机 → 远端路由 → 远端 TCP` 检查；URL 通过本机 `curl` 检查 DNS / TCP / TLS / HTTP（暂不支持与 `--bastion` 组合）；可选 `--timeout DUR`、`--json`。也可以传 profile 名称，从 YAML 读取配置。
- `watch <host:port | URL | profile>`：按间隔连续采样，交互终端实时刷新看板，展示每个检查点的状态历史、uptime、P50/P95 耗时、延迟 sparkline、失败阶段与错误分类分布；支持 `--bastion`、`--timeout`、`--interval`、`--duration`、`--samples`、`--jsonl`，非 TTY 输出逐样本行加最终汇总看板；URL 同样无需配置文件，按本地 `curl` 阶段采样。

## 配置（可选）

`doctor` / `check` 以及直接传 `host:port` 或 URL 的 `diagnose` / `watch` 都不需要配置文件。只有使用 profile 名称（如 `netx diagnose rds-prod`）时才读取 YAML，默认 `~/.config/netx/config.yaml`，也可用 `--config PATH` 指定：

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

SSH 复用系统 OpenSSH、`~/.ssh/config`、密钥和 SSH Agent，使用 `-T -o BatchMode=yes` 非交互执行，不保存私钥。远端假定 Linux 基础工具 `ip` 和 `nc` 可用；缺少时对应检查标为 `SKIP`。

## 输出与退出码

- 文本输出使用 `✓ / ✗ / ! / – / ?` 状态符号与对齐列，包含执行位置、目标、耗时和底层错误证据；交互终端自动启用克制的 ANSI 颜色（设置 `NO_COLOR` 可关闭），管道和 JSON 输出为纯文本。
- `--json` 时 stdout 只输出 JSON，运行提示写 stderr；外部命令失败保留命令、退出码和可取得的 stdout / stderr；标准库错误保留原始类型与信息。
- 退出码：`0` 成功（允许可选工具缺失）；`1` 检查失败或必需检查未完成；`2` 参数 / 配置错误；`watch` 所有采样通过返回 `0`，任意一次失败返回 `1`。

## 超时

- 每个外部命令通过 `Command.timeout_ns` 设硬超时；`curl` 同时设置 `--connect-timeout` / `--max-time`；SSH 同时设置 `ConnectTimeout`；远端 `nc` 使用 `-w`。
- TCP 建连使用 `std.sys.Net.connect` 的连接超时。
- DNS 解析在 `Probe.Live` 中隔离到受控子进程（`std.sys.Process` 超时强杀，子进程内使用 `std.sys.Dns`），并受整体预算约束；自身路径不可用时退回进程内解析。
- 单项和整体预算共享：每步超时取剩余总预算与单步上限的较小值；预算耗尽后尚未执行/依赖未完成的检查标为 `SKIP` 并说明原因。

## 开发

```sh
blood check
blood test
blood lint
blood build -o netx
./netx doctor
```

代码结构：

- `src/model.blood`：状态、检查结果、报告数据模型与 JSON 结构。
- `src/probe.blood`：`Probe` service 接口、`.Live` 真实实现和 `.Stub` 测试替身（`ProbeStub` 控制面）。
- `src/config.blood`：YAML Profile 解析与必要字段校验。
- `src/doctor.blood` / `src/check.blood` / `src/diagnose.blood`：三个诊断命令的检查逻辑。
- `src/watch.blood`：连续采样聚合统计与实时看板渲染。
- `src/format.blood`：文本与 JSON 渲染。
- `src/cli.blood`：`@derive(cli.Command)` 入口与退出码。
- `src/tests/*_tests.blood`：失败分类、错误透传、缺少工具、超时预算、配置校验和输出格式测试。

## 当前边界

- 只做只读检查，不修改 DNS、路由、网卡、防火墙、VPN 或 SSH 配置，不自动安装工具，不保存凭证。
- 第一版在 macOS 上交付本机检查；`diagnose` 远端按 Linux 适配。
- 不做端口扫描、抓包、TUI、自动根因分析、Tailscale/MTR/Trippy 集成（后续版本）。
- 原始输出可能包含内网地址、用户名或本地路径，对外分享前请自行检查。

## License

[MIT](LICENSE)
