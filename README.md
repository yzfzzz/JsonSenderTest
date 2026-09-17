# JsonSender

一个轻量的 TCP JSON 发送封装库，基于 C++11，包含可选的 CLI 测试工具和 UDS 代理进程。

## 文件说明

| 文件 | 说明 |
|---|---|
| `JsonSender.hpp` | **核心头文件**，TCP 连接 + JSON 发送封装，其他工程直接 include 此文件即可 |
| `TcpHandler.hpp` / `TcpHandler.cpp` | **TCP 发送端（带探活 + 断联自动重连）**，网络相关能力统一由它负责；header 只依赖 nlohmann/json，日志走可注入的 sink |
| `ansi_color.hpp` | ANSI 终端颜色辅助头文件，供上层使用 |
| `JsonSenderCli.cpp` | 可选：交互式 CLI 测试工具，支持 Tab 补全、历史记录、JSON 格式化打印 |
| `JsonSenderUds.cpp` | 可选：UDS 代理进程，将本地 UDS 客户端的 JSON 数据透传到 TCP 服务器 |
| `server_test.cpp` | 简单 TCP echo 服务器，用于本地测试（打印收到的数据并回复 JSON） |

## 依赖（子模块）

```bash
git submodule update --init --recursive
```

| 子模块 | 路径 | 说明 |
|---|---|---|
| [nlohmann/json](https://github.com/nlohmann/json) | `lib/json` | JSON 解析库（header-only） |
| [linenoise](https://github.com/Sheep118/linenoise) | `lib/linenoise` | 行编辑库，供 CLI 工具使用 |

---

## 方式一：作为头文件直接使用

只需将本仓库加入工程，include `JsonSender.hpp` 即可使用核心功能。

### 在外部工程的 CMakeLists.txt 中集成

```cmake
# 将本仓库作为子目录添加（例如放在 third_party/JsonSender）
add_subdirectory(third_party/JsonSender)

# 链接到你的目标
target_link_libraries(your_target PRIVATE JsonSender)

# 需要「断联自动重连」的 TCP 发送端时，再链接 JsonSenderTcp
target_link_libraries(your_target PRIVATE JsonSenderTcp)
```

之后在代码中：

```cpp
#include <JsonSender.hpp>

// 连接到 TCP 服务器
JsonSender sender("127.0.0.1", 9000);

// 发送 JSON 对象
nlohmann::json j = {{"cmd", "hello"}, {"value", 42}};
sender.send(j);

// 发送 JSON 字符串（会自动校验格式）
sender.send(R"({"cmd": "ping"})");

// 获取底层 fd，自行用 epoll 监听服务器返回数据
int fd = sender.get_fd();
```

---

## 方式一·B：TcpHandler（探活 + 断联自动重连）

`JsonSender` 是一次性连接：连不上就废了。若发送端需要长期在线（服务端会重启、
链路会抖动），用 `TcpHandler`——它自带一条看门狗线程做周期探活，断开后自动重连，
发送侧永远是非阻塞的。

```cpp
#include <TcpHandler.hpp>

TcpHandler tcp("192.168.43.1", 5005, /*check_interval_s=*/5,
               /*connect_timeout_s=*/3, /*auto_reconnect=*/true);
tcp.start();                                        // 拉起看门狗线程

tcp.sendJson(nlohmann::json{{"frame_id", 1}});       // 状态感知发送，非阻塞

tcp.isConnected();                                   // 当前是否连上
tcp.reconnectSuccessCount();                         // 重连成功次数
tcp.reconnectFailCount();                            // 重连失败次数
tcp.alertsDroppedCount();                            // 断联期间被丢弃的报文数

tcp.stop();                                          // 停止看门狗并关闭连接（析构也会调）
```

行为约定：

| 项 | 说明 |
|---|---|
| 连接建立 | 全部在后台看门狗线程里做，非阻塞 connect + poll 超时，**永远不会卡住调用线程** |
| 断连检测 | `recv(MSG_PEEK\|MSG_DONTWAIT)` 判对端 FIN、`getsockopt(SO_ERROR)` 判 RST、发送失败（EPIPE/ECONNRESET）立即转 BROKEN |
| 断联期间 | `sendJson` 直接返回 `false` 并计数，**不缓存重发**（过时报文重放可能误导下游） |
| 状态机 | `CONNECTED → BROKEN → RECONNECTING → CONNECTED`，重连失败等下一轮，不会忙转 |
| 线程安全 | `sendJson` 可从任意线程调用；一把 fd 锁保证 send/close 不打架 |

### 日志接入

库内**不依赖 spdlog/fmt**，默认把日志写到 `stderr`。宿主可以在 `start()` 之前
注入自己的日志出口：

```cpp
TcpHandler::setLogSink([](TcpHandler::LogLevel level, const std::string & msg) {
    switch (level) {
        case TcpHandler::LogLevel::WARN:  my_warn(msg);  break;
        case TcpHandler::LogLevel::ERROR: my_error(msg); break;
        default:                          my_info(msg);  break;
    }
});
```

---

## 方式二：通过 UDS 代理进程通信

如果你的进程不方便直接引入本库，可以先启动 `JsonSenderUds` 代理进程，
然后通过 Unix Domain Socket 与之通信，代理会负责 JSON 校验和 TCP 转发。

### 启动代理进程

```bash
# 构建
./build.sh --uds

# 运行（单向转发：UDS → TCP）
./build/JsonSenderUds --host 127.0.0.1 --port 9000

# 双向转发（TCP 服务器回包也会转发回 UDS 客户端）
./build/JsonSenderUds --host 127.0.0.1 --port 9000 --sync

# 自定义 UDS 路径（默认 /tmp/jsonsender.sock）
./build/JsonSenderUds --host 127.0.0.1 --port 9000 --uds /tmp/my.sock
```

### 外部工程通过 UDS 发送数据

只需连接 UDS socket 并发送 JSON 字符串，**无需引入本库**：

```cpp
#include <sys/un.h>
#include <sys/socket.h>
#include <unistd.h>
#include <string>

int fd = ::socket(AF_UNIX, SOCK_STREAM, 0);
sockaddr_un addr{};
addr.sun_family = AF_UNIX;
strncpy(addr.sun_path, "/tmp/jsonsender.sock", sizeof(addr.sun_path) - 1);
connect(fd, (sockaddr*)&addr, sizeof(addr));

std::string msg = R"({"cmd": "test", "value": 1})";
send(fd, msg.c_str(), msg.size(), 0);
```

> 发送非 JSON 格式数据时，代理会丢弃并打印错误，不会转发到 TCP 服务器。

---

## 方式三：CLI 交互测试

```bash
./build.sh --cli
./build/JsonSenderCli [--sync]
```

| 命令 | 说明 |
|---|---|
| `socket open <ip> <port>` | 连接到 TCP 服务器 |
| `socket send '<json>'` | 发送 JSON（严格校验，不合法则拒绝） |
| `socket close` | 断开连接 |
| `exit` / `quit` | 退出程序 |

支持 Tab 补全、右侧输入提示、历史记录持久化（保存在 `~/.jsonsender_cli_history`）。

---

## 构建脚本

```bash
./build.sh [选项]

  --cli      构建 JsonSenderCli
  --uds      构建 JsonSenderUds
  --clean    清理后重新构建
  --release  Release 模式（默认 Debug）
  -j N       并行线程数（默认 nproc）
```
