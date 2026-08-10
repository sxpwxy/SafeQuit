# SafeQuit

`SafeQuit` 是一个给 `macOS` 用的小工具，目标很简单：

关机前先检查系统代理，尽量先把代理清掉，再决定是否继续关机。

## 现在支持的常见客户端

- `v2rayN`
- `Clash Verge Rev`
- `Clash Verge`
- `ClashX Meta`
- `ClashX`
- `ClashFX`
- `V2rayU`
- `Surge`

## 它现在会怎么做

1. 先检查 `macOS` 当前是否还挂着系统代理
2. 如果检测到你正在运行受支持的代理客户端，先尝试退出它
3. 退出后等待一小会儿，再连续复查几次系统代理
4. 如果代理已经自动清掉，就直接进入“是否关机”
5. 如果代理还在，再询问你是否继续做系统级清理
6. 只有你同意时，才会申请管理员权限

## 关于不同客户端

- `v2rayN`：会额外尝试把它的代理模式改成“清除系统代理”，并优先调用它自带的清理脚本
- 其他客户端：先走“退出客户端 + 自动复查”的轻量路线；如果还残留，再走系统级清理兜底

## 适用边界

这个工具现在主要面向“系统代理模式”的客户端。

如果某些客户端使用的是 `TUN`、`增强模式`、`网络扩展` 这类更深层的接管方式，单纯清系统代理不一定覆盖全部情况，后面可以继续按客户端单独增强。

## 怎么用

1. 双击 [SafeQuit.app](/Users/shenxipeng/Documents/Codex/2026-08-10/new-chat-2/outputs/ProxySafeShutdown/SafeQuit.app)
2. 按弹窗提示继续
3. 如果系统代理已经清掉，就直接确认关机
4. 如果还没清掉，再选择是否允许管理员权限继续清理

## 源码

- [SafeQuit.sh](/Users/shenxipeng/Documents/Codex/2026-08-10/new-chat-2/outputs/ProxySafeShutdown/SafeQuit.sh)
- [SafeQuit.app](/Users/shenxipeng/Documents/Codex/2026-08-10/new-chat-2/outputs/ProxySafeShutdown/SafeQuit.app)
