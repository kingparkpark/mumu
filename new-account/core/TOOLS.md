# TOOLS.md - Local Notes

Short, durable notes that make external tools work reliably in this
particular setup: device nicknames, host aliases, preferred voices, and
environment-specific quirks. Skills describe how tools work in general; this
file holds only what is unique here. Leave it empty until there is something
worth recording.

## 用户 PC 的 GPT 绘图通道（2026-12-03 接通）
- 路径：本机 → Tailscale 隧道代理（运行时 HTTP proxy 换 3130 端口）→ SSH 密钥登录用户 PC → 跑 Codex 桌面版 CLI 出图 → scp 取回。
- 用户 PC：`pc-20260919qtcu`，tailnet IP `100.85.113.48`，用户 `Administrator`，密钥 `~/.ssh/id_ed25519`（公钥在其 `C:\ProgramData\ssh\administrators_authorized_keys`）。本机 tailnet IP 100.68.253.65，设备名 `muse`。
- SSH/scp 必须带 `-o ProxyCommand="python3 ~/workspace/tools/proxy_connect.py %h %p"` 和 `-o ServerAliveInterval=10`（长连接无保活会在约 35 秒断：Broken pipe）。
- Codex 程序：桌面版组件目录 `C:\Users\Administrator\AppData\Local\OpenAI\Codex\bin\<hash>\codex.exe`，必须用同目录含 `codex-code-mode-host.exe` 的那份（`.codex\.sandbox-bin\codex.exe` 缺 host、imagegen 跑不起来）；hash 随应用更新变，gpt_draw.py 会自动找。
- 模型：其 config.toml 默认 `gpt-6.2-sol` 不在其 ChatGPT 账号目录内（会被拒 model_not_in_accessible_catalog），exec 必须显式 `-m gpt-6.1-sol`。
- Codex 内部沙箱 shell 在 SSH 会话下起不来（runner pipe-in 15s 超时）：提示词里明写禁 shell/文件操作，图由 imagegen 自动存到 `C:\Users\Administrator\.codex\generated_images\<会话id>\*.png`（该目录是指向 `E:\AI\墨团团\_制作工作区\Codex生成图_20261028` 的联结），助理再 scp 取回。
- 一键脚本：`python3 ~/workspace/tools/gpt_draw.py --prompt "..." --out <本地文件>`。
- 远程命令输出是 GBK 编码，本地看要 `iconv -f GBK -t UTF-8`；往远程命令里传 `$` 会被本机 bash 先展开，慎用双引号包 PowerShell 变量。
