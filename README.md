# SakuraScore · SakuraCat 纯净度选线

在 macOS 菜单栏和跟随 SakuraCat 的小窗口中，比较节点的 IP 历史风险与下载速度。只显示最近 24 小时内通过 ChatGPT 和 Gemini 公开网页检查且纯净度 ≥ 65 分的线路。点击「使用」会切换整机代理线路，现有连接可能短暂中断。

**[下载 v1.0.2 · Apple 芯片 Mac（ZIP）](https://github.com/wenbochen1001/SakuraScore/releases/download/v1.0.2/SakuraScore-1.0.2-arm64.zip)** · [查看版本说明](https://github.com/wenbochen1001/SakuraScore/releases/latest)

请选择 Releases 中的 arm64.zip。GitHub 自动生成的 Source code 压缩包不含应用。独立社区项目，不附带订阅、节点或官方客户端。

## 环境与安装

- Apple 芯片，面向 macOS 15 构建。需要 Xcode Command Line Tools 提供的 /usr/bin/python3（Python 3.9），可用 xcode-select --install 安装。其他 Python 次版本不兼容此构建。
- 已连接的 SakuraCat 中文客户端、客户端自带的 core 和服务商提供的 sing-box JSON。节点名称须与客户端一致。不支持直接导入订阅链接或 Clash YAML。
- 本版本仅作本地临时签名，未经过 Apple 公证，系统可能阻止运行。不建议关闭系统安全保护。

```mermaid
flowchart LR
 A[下载并解压 arm64.zip] --> B[双击 安装.command] --> C[连接 SakuraCat] --> D[导入 sing-box JSON] --> E[立即检测]
```

1. 需要 macOS 15 或更高版本。升级前先退出菜单栏中的「纯净度选线」。解压后双击「安装.command」，脚本检查环境，将两个应用安装到个人目录 `~/Applications`。升级时输入 `y` 确认，终端会显示旧版备份位置，已安装的同步助手会保留。
2. 连接中文版 SakuraCat。首次启动可按提示导入配置，已有配置的用户可以直接打开选线窗。若系统阻止运行，请先核对下载来源和下方校验值，勿关闭系统安全保护。
3. 点击「导入配置」，选取自己的 JSON。可点击「立即检测」，默认每天 08:00、20:00 检测。检测会消耗流量，独立检测不主动改选当前线路。
4. 如需一键切换，在「系统设置 → 隐私与安全性 → 辅助功能」中仅授权「纯净度同步」。保持官方主页可见，切换后核对主页、内核与出口地区。

## 怎样看结果

- 双站检测不登录、不发送消息，不能保证账号或模型可用。列表为空时请检查配置和网络。同时筛选节点地区及两站返回的服务端地区码，排除未知或不支持的地区。
- 左侧纯净度为 100 减 IPPure 历史风险值。先检测阿根廷和日本，再检测其他地区。组内按默认列表从下往上检测，每批最多 3 条并行。排序按纯净度 80%、速度 20% 综合计算，隐藏低于 65 分及无评分的线路。测速包含建连时间，使用 256 KiB 小文件，不代表峰值带宽。
- 卸载时先停止检测并退出应用，移除两个应用并撤销辅助功能权限。缓存与明文节点配置位于 `~/Library/Application Support/SakuraScore/`，请勿分享。

仅限个人非商业使用。未经书面许可，禁止修改、转发安装包、镜像、销售或其他再分发。欢迎分享本项目链接。请阅读[个人使用许可](LICENSE)和[隐私说明](SECURITY.md)。

ZIP SHA-256：`9caacb02691a35bcd5178fa3b015196da374981885c482b5783bfde9cd938ce7`
