# Hugo Browser 下载与安装

Hugo Browser 可以录制网页操作，并通过本机桥让 Codex 在用户授权范围内读取和操作 Chrome。当前提供 Windows + 普通 Chrome 安装包。

**[下载最新版插件和本机桥](https://github.com/Treasure-Secret-Base/hugo-browser-downloads/releases/latest)**

**[📖 安装与使用教程：从下载、配对到日常操作](使用教程.md)**

## 安装

1. 下载 `Hugo-Behavior-Capture-Extension-*.zip` 和 `Hugo-Local-Bridge-*.zip`，分别解压到不会移动或删除的固定目录。
2. 打开 Chrome 的 `chrome://extensions`，开启开发者模式，点击「加载已解压的扩展程序」，选择插件包中包含 `manifest.json` 的目录。升级时不要先卸载旧插件。
3. 确保本机已安装 Codex CLI，终端中能运行 `codex --version`。双击桥包中的 `Setup-Codex.cmd`，自动注册 `hugo_browser` MCP。
4. 在插件侧栏「本机 Agent」点击「连接 Agent」，复制配对请求发给同一台电脑上的 Codex。连接成功后，新开 Codex 对话，请它使用 `hugo_browser` MCP 列出 Chrome 标签页。

请先阅读上面的完整教程；安装包内也有随版本提供的说明。默认连接端口为 55455，可在插件侧栏选择其他端口；配对请求会指导 Codex 同步配置。已有其他用途的同名 MCP 配置不会被覆盖。若找不到新工具，重启 Codex 后重试。

## 更新与校验

发布页的 `SHA256SUMS.txt` 包含下载包的 SHA-256；Windows PowerShell 可用 `Get-FileHash <文件路径> -Algorithm SHA256` 比对。校验清单与安装包同源，只能核对一致性，不能单独证明发布者身份。

Chrome 开发者模式安装的插件需要手动更新。已有录制数据请在旧浏览器档案内核对，不要通过卸载旧扩展来更新。桥目录移动后需要重新检查 Codex MCP 配置。

配对码仅限可信的本机 Codex 使用，请勿公开。插件包与桥包包含运行所需的 JavaScript；请只下载和运行你信任的发布版本。
