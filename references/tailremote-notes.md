# TailRemote 远程桌面工具调研记录

- 记录日期：2027-01-01
- 状态：仅调研存档；尚未下载、安装、部署或实测。后续确认是否适用后再决定是否启用。
- 仓库：https://github.com/LewisOrton/tailremote
- 官网：https://tailremote.com/
- 许可证：AGPL-3.0

## 一句话结论

TailRemote 是一个轻量、开源、浏览器控制的远程桌面工具，适合自有设备之间通过局域网、Tailscale 或其他 VPN 点对点访问；但不是面向客户临时协助、开箱即用的成熟远程支持方案。公司外贸生产环境暂不建议直接部署。

## 基本定位

- 被控端为约 0.5 MB 的原生主机程序。
- 控制端可使用桌面、手机或平板浏览器，通常无需安装专用 Viewer。
- 支持 Windows 10/11 x64、Apple Silicon macOS 13+、Linux Wayland 环境。
- 画面通过 WebRTC 点对点传输，支持 HEVC/H.264 硬件编码，官方标称最高 120 fps。
- 支持剪贴板同步、拖拽文件传输、虚拟显示器、远程解锁、Wake-on-LAN、手机触控等。
- 提供 CLI 和 SKILL.md，便于脚本或 AI Agent 调用。
- 本身不要求 TailRemote 账号，也不依赖官方中继服务器。

## 连接方式

1. Tailscale 模式：设备加入同一 Tailscale 网络，通过 `https://<machine>.ts.net:7443` 访问；需要 Tailscale HTTPS 证书和相应 ACL。
2. LAN/VPN 模式：可在可信局域网，或通过 Headscale、NetBird、ZeroTier、WireGuard 等连接。
3. Direct 模式使用 `7444` 端口，支持主机端一键批准、6 位连接码、随机会话 Cookie 和撤销已信任设备。

## 与 ToDesk / 向日葵的差异

| 项目 | TailRemote | ToDesk / 向日葵 |
|---|---|---|
| 主要场景 | 自己的设备之间远程访问 | 客户协助、无人值守、设备管理、远程支持 |
| 控制端 | 浏览器为主，也有原生客户端 | 通常安装客户端 |
| 账号/中继 | 无 TailRemote 账号，不依赖官方中继 | 有账号、设备管理、云端能力和中继 |
| 外网访问 | 需自行配置 Tailscale/VPN/网络 | 开箱即用，跨网络连接更简单 |
| 临时客户协助 | 不适合；无 VPN 的临时协助能力缺失 | 更适合临时远程协助 |
| 无人值守 | 可结合 VPN、WOL、远程解锁等，但配置较复杂 | 成熟度和设备管理能力通常更完整 |
| 商业授权 | AGPL-3.0，需注意开源协议义务 | 商业使用需按官方规则购买授权 |
| 成熟度 | 2026 年 12 月才发布，迭代快，仍可能有兼容问题 | 产品、客服、企业功能和兼容性更成熟 |

## 安全风险

- 不要把 `7443`/`7444` 等端口直接暴露到公网。
- 优先使用 Tailscale、WireGuard、ZeroTier 等私有网络，并收紧 ACL、防火墙和可访问设备。
- 第三方资料提示，局域网/VPN 直连模式的登录和连接协商可能使用明文 HTTP；只应在可信网络或加密 VPN 内使用。
- 远程解锁、UAC 提权和高权限控制风险较高；未完成安全评估前不要在生产机、服务器或存放客户资料的电脑上开启。
- 剪贴板和文件传输可能暴露邮箱、客户资料、网站后台、密码、报价单等敏感信息。
- 新项目发布时间短，需关注 GitHub Issues、安全公告、版本更新和已知兼容性问题。

## 后续如要测试的顺序

1. 先查看最新 Release、Issues、安全公告和官方文档。
2. 使用备用电脑或虚拟机，不直接安装到主力外贸电脑。
3. 仅接入 Tailscale 或可信 VPN，不做公网端口映射。
4. 关闭不必要的远程解锁、UAC 提权、文件传输和剪贴板同步。
5. 测试手机浏览器、断网重连、剪贴板、文件传输、多显示器和高 DPI。
6. 检查 Tailscale ACL、Windows 防火墙、连接日志和设备撤销功能。
7. 评估 AGPL-3.0 对公司内部使用、二次开发、分发和商业集成的影响。

## 当前判断

- 可作为“自有设备远程访问”的技术备选，待实测。
- 不优先替代 ToDesk/向日葵用于客户远程协助。
- 不建议在未完成备份、权限隔离、网络加固和敏感数据评估前接入外贸生产环境。

## 资料来源

- https://github.com/LewisOrton/tailremote
- https://tailremote.com/
- https://openuse.app/zh/apps/tailremote
- https://fosspost.org/tailremote-launches-as-an-open-source-zero-relay-browser-based-remote-desktop/
