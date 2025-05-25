# WebSocket 聊天示例

这是一个多线程聊天服务器示例。

主要特性：

- 基于浏览器的 WebSocket 客户端，由静态 HTML+JS 提供服务
- 聊天服务器在独立线程中运行
- TCP 监听器在独立线程中运行
- 应用程序状态与 WebSocket 服务器和 `/count/` 资源共享
- 使用 actors 模式提高 server.rs 实现代码的可读性

## 服务器

1. 聊天服务器监听传入的 TCP 连接。服务器可以处理多种类型的消息：

- `/list` - 列出所有可用房间
- `/join name` - 加入房间，如果房间不存在则创建新房间
- `/name name` - 设置会话名称
- `some message` - 普通字符串，向同一房间内的所有用户发送消息
- 客户端必须响应心跳 `Ping` 消息，如果服务器在 10 秒内未收到心跳 'Pong' 消息，连接将被断开

2. [http://localhost:8080/count/](http://localhost:8080/count/) 是一个非 WebSocket 端点，会影响并显示状态。

启动服务器请使用以下命令

```sh
cd websockets/chat
cargo run --bin websocket-chat-server
```

## WebSocket 浏览器客户端

- 在浏览器中打开：<http://localhost:8080/>。
- 使用两个标签页进行正常对话。

## 使用 aiohttp 的 Python 客户端

- 客户端连接到服务器。从标准输入读取内容并发送到服务器。
- 创建虚拟环境 `python3 -m venv venv`。
- 激活虚拟环境 `source ./venv/bin/activate`。
- 安装所需的 Python 库 `pip3 install -r requirements.txt`。
- 然后启动客户端 `./client.py`。
