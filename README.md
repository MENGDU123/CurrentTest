# CurrentTest

CurrentTest 是一个基于 Python `socket` 的轻量级 TCP Banner 探测工具。项目由服务端 `BannerServer` 与客户端 `BannerClient` 组成：服务端监听 TCP 端口并返回系统指标 Banner，客户端连接目标端口，根据是否收到 Banner 判断服务是否可用。

适合内网环境下的端口级服务存活性检查、批量巡检和二次开发。

> 请只探测你有授权访问的主机与端口。不要将本工具用于未授权的网络扫描。

## 功能概览

- **Banner 存活检测**：按 IP 和端口发起 TCP 连接，依据服务端返回的 Banner 判断服务是否可用。
- **服务端指标 Banner**：`BannerServer` 使用 `psutil` 采集 CPU、内存、Swap 使用率并返回给客户端。
- **单目标 / 批量客户端**：`client_main.py` 支持命令行单目标、批量 `IP:PORT` 扫描，也可作为 Python 类库导入。
- **周期扫描模板**：`client_run.py` 提供 `while True` 循环模板，可按 `interval` 重复探测一组目标。
- **日志封装**：`client.sh` 使用 `tee` 把标准输出和标准错误追加写入带时间戳的日志文件。
- **IPv4 校验**：`IPv4Check` 对 IP 格式、地址范围和端口范围进行检查。
- **邮件告警扩展示例**：`MailNotifyingBannerClient` 在探测失败时记录失败目标，并在扫描结束后发送邮件。
- **依赖很少**：客户端核心只使用 Python 标准库；服务端额外使用轻量级库 `psutil`。

## 环境要求

- Python 3
- 服务端：`psutil`（仅 `server_main.py` 需要）
- 日志封装脚本：Bash（Linux / macOS）；Windows 可直接运行 Python 程序并重定向输出

仅使用客户端探测（`client_main.py`、`client_run.py`）时不需要安装任何第三方包。

```bash
# 运行服务端前安装 psutil
pip install psutil
```

## 目录结构

```text
.
├── server_main.py     # BannerServer：监听、采集系统指标、返回 Banner
├── server_run.py      # 服务端启动入口（默认 127.0.0.1:7800）
├── client_main.py     # BannerClient、IPv4Check 与命令行入口
├── client_run.py      # 周期扫描模板（默认 targets、interval、timeout）
├── client_email.py    # 邮件通知扩展示例（需要配置 SMTP）
├── client.sh          # Linux / macOS 日志封装脚本
├── logs/              # client.sh 生成的日志目录（运行后自动创建）
├── README.md
└── LICENSE            # MIT License
```

## 快速开始

### 1. 启动服务端

```bash
python3 server_run.py
```

默认在 `127.0.0.1:7800` 监听。启动成功后终端会打印：

```text
[*] Banner Server is running on 127.0.0.1:7800
[*] Press Ctrl+C to stop
```

`server_run.py` 中的 `listen_ip` 默认是 `127.0.0.1`，只允许本机访问。若要监控局域网中的其他主机，请把 `listen_ip` 改为 `0.0.0.0`（或直接实例化 `BannerServer("0.0.0.0", 7800)`）。`BannerServer` 构造函数本身的默认值是 `0.0.0.0:7800`，但 `server_run.py` 与 `server_main.py` 的 `__main__` 入口都把监听地址写成了 `127.0.0.1`。

> 修改监听地址后，请确认防火墙与网络访问范围，只在受信网络中开放端口。

服务端每次接受连接后，会立即采集一次 CPU、内存和 Swap 使用率，返回四行 Banner，然后关闭连接。

### 2. 客户端单目标与批量探测

```bash
# 单目标：IP 和端口分两个参数
python3 client_main.py 127.0.0.1 7800

# 批量：使用 IP:PORT 格式，可传入任意数量
python3 client_main.py 127.0.0.1:7800 192.168.200.128:7800
```

参数规则：

- 参数中包含冒号时，使用 `split(':', 1)` 拆成 IP 和端口；
- 不包含冒号时，默认端口为 `7800`；
- 当 `python3 client_main.py <IP> <PORT>` 恰好为 3 个参数，且第 3 个参数全是数字时，会按单目标解析；
- 端口无法转成整数时会跳过该目标并给出提示。

成功时会打印对应目标返回的 Banner：

```text
[+] 127.0.0.1:7800 -> 200 OK - Heartbeat acknowledged
CPU: 3.5%
Memory: 59.6%
Swap: 3.1%
```

> 直接运行 `client_main.py` 的命令行流程目前不会自动调用 `IPv4Check`；`client_run.py` 与 `client_email.py` 在启动前会串联调用它。

### 3. 作为 Python 库使用

```python
from client_main import BannerClient

client = BannerClient([("127.0.0.1", 7800)], timeout=3.0)
client.run()
```

`BannerClient` 的构造函数接收 `targets`（`(ip, port)` 元组列表）和 `timeout`（默认 5.0 秒）。也可以直接调用：

```python
banner = client.fetch_banner("127.0.0.1", 7800)
# 成功：返回 Banner 字符串
# 失败：打印错误信息并返回 None
```

`fetch_banner` 区分 `socket.timeout`、`ConnectionRefusedError` 和其他异常；失败时不向外抛出异常，只返回 `None`，因此单个目标失败不会中断后续扫描。

### 4. 周期扫描

```bash
python3 client_run.py
```

`client_run.py` 默认配置：

| 配置 | 默认值 | 说明 |
|---|---|---|
| `interval` | `15` 秒 | 两轮扫描之间的间隔 |
| `targets` | 91 个 | `10.1.254.254` 与 `10.1.254.1`~`10.1.254.90`，端口 `23` |
| `timeout` | `2.0` 秒 | 创建 `BannerClient` 时传入 |

启动前会逐个用 `IPv4Check` 检查目标，只要有一个目标不合法就终止程序。请按实际网络修改文件顶部的 `targets` 和 `interval`。

**注意：** 当前 `client_run.py` 的 `while True` 循环处于注释状态。现在运行会先做一轮扫描，`sleep(interval)` 后结束；需要持续监控时，请取消 `if __name__ == "__main__":` 中以下代码的注释：

```python
# while True:
#     print(time.ctime())
#     client.run()
#     time.sleep(interval)
```

### 5. 日志封装

```bash
bash client.sh
```

`client.sh` 会：

- 设置 `PYTHONUNBUFFERED=1`，让输出即时写入；
- 设置 `LANG` / `LC_ALL` 为 `en_US.UTF-8`；
- 自动创建 `./logs/`；
- 生成 `logs/scan_YYYY-MM-DD_HH-MM-SS.log`，并通过 `tee -a` 同时显示到终端和追加到日志文件。

日志文件命名时间取自脚本启动时间。由于 `client_run.py` 默认只执行一轮扫描，日志封装当前也只会记录一轮；取消循环注释后即可持续追加。

Windows 用户可直接运行 `python client_run.py`，并使用命令提示符或 PowerShell 的重定向符号写入文件。

### 6. 邮件通知扩展示例

```bash
python3 client_email.py
```

`client_email.py` 中的 `MailNotifyingBannerClient` 继承自 `BannerClient`：

- 重写 `fetch_banner`：父类返回 `None` 时，把 `(ip, port)` 追加到 `self.failed_targets`；
- 重写 `run`：先清空上一轮失败列表，再调用 `super().run()`，扫描结束后若失败列表非空，就调用 `send_mail` 发送邮件；
- 邮件主题格式为 `[扫描失败] 共 N 个目标不可达`，正文列出失败目标。

使用前需在文件顶部填写 SMTP 配置：

```python
SMTP_SERVER = "smtp.qq.com"
SMTP_PORT = 587
SENDER_EMAIL = ""
SENDER_PASSWORD = ""
RECEIVER_EMAIL = ""
```

QQ 邮箱需要填写 SMTP **授权码**，不是登录密码。不要把邮箱密码或授权码提交到仓库。

`client_email.py` 的 `__main__` 会先校验 `targets`，然后以 `interval = 60` 秒循环运行。该文件是扩展示例，当前没有告警去重、发送重试等生产级处理，建议先测试送达后再使用。发送失败时 `send_mail` 会打印异常信息，不会终止主循环。

## Banner 格式

Banner 是 UTF-8 编码的纯文本，共四行：

```text
200 OK - Heartbeat acknowledged
CPU: 3.5%
Memory: 59.6%
Swap: 3.1%
```

- 第一行是状态行；
- 后三行分别是 CPU、内存和 Swap 使用率（`psutil` 返回的百分比）；
- 服务端发送后主动关闭连接；
- 客户端调用一次 `recv(1024)` 接收并解码，不发送额外的应用层请求。

## 配置速查

| 文件 | 变量 / 参数 | 默认值 |
|---|---|---|
| `server_run.py` | `listen_ip` / `port` | `127.0.0.1` / `7800` |
| `server_main.py` | `BannerServer(listen_ip, port)` | `0.0.0.0` / `7800` |
| `client_main.py` | `BannerClient(..., timeout=...)` | `5.0` 秒 |
| `client_main.py` 命令行 | 创建客户端时的 `timeout` | `3.0` 秒 |
| `client_run.py` | `interval` | `15` 秒 |
| `client_run.py` | `BannerClient(..., timeout=...)` | `2.0` 秒 |
| `client_email.py` | `interval` | `60` 秒 |

## 当前限制与注意事项

- `client_run.py` 的持续循环默认被注释，默认行为是单轮扫描；需要手动取消注释。
- `client_main.py` 命令行入口没有调用 `IPv4Check`；`client_run.py` 与 `client_email.py` 才会在启动前校验。
- IP 校验只接受 IPv4 字面量，范围检查为每段 `0~254`；不支持主机名、CIDR 网段或 IPv6。
- 客户端按目标串行扫描，最坏耗时会随目标数量和 `timeout` 线性增长。
- `client_main.py` 只调用一次 `recv(1024)`；超过 1024 字节的响应会被截断。
- 服务端 `server_main.py` 的 `except OSError: break` 会在 `send` 等阶段发生套接字异常时跳出服务循环；当前没有重连、重试或告警去重。
- `server_run.py` 默认只监听 `127.0.0.1`；需要远程访问时请显式修改监听地址。
- Banner 通道目前是明文 TCP，没有认证、加密或限流；Banner 还会暴露 CPU、内存、Swap 使用情况。请不要直接暴露到公网。
- 当前配置主要写在源码里，没有配置文件或环境变量支持。

## 后续计划（尚未实现）

以下内容为路线图，当前版本尚未实现：

- **并发探测**：使用线程池或任务队列并行扫描多个目标；支持最大并发数、单个目标超时、结果汇总与有序输出。
- **异步探测**：用 `asyncio` 重写客户端探测与周期调度，使用异步连接、信号量限流和可取消的任务；服务端也可演进为多连接并发处理。
- **传输加密**：为 Banner 通道增加 TLS（Python `ssl`），支持证书校验和可选的双向认证（mTLS），避免系统指标以明文传输。
- **认证与访问控制**：增加共享令牌 / HMAC 校验、来源地址白名单、最大连接数和速率限制。
- **配置化**：通过命令行参数、配置文件或环境变量设置目标、端口、间隔、超时等参数，避免每次修改源码。
- **可靠的告警**：增加失败重试、连续失败阈值、告警去重、恢复通知，以及更细化的告警规则。
- **结构化日志**：支持 JSON Lines、日志轮转、统一时间格式和机器可读的探测结果。
- **目标发现**：支持 IPv6、主机名与 CIDR 网段，并扩展更多可采集的系统指标。
- **工程化**：增加单元测试、集成测试、依赖声明和打包发布，支持 systemd / 定时任务等运行方式。

## License

本项目使用 MIT License，详见 [LICENSE](LICENSE)。
