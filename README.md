# 群星簿 Astil

> 看见爆款逻辑，一键拍出同款。把链接学成工作流，直接在桌面执行。

- **🌐 产品官网 / Official Website**: https://lyluna.github.io/astil/
- **⬇️ 下载最新 Windows 安装包 / Download Latest Installer**: https://github.com/Lyluna/astil/releases/latest/download/Astil_Windows_x64-setup.exe
- **Release 页面 / Releases**: https://github.com/Lyluna/astil/releases

## 核心能力 Highlights

1. **爆款视频拆解与同款复刻（Viral Studio）**：发抖音/小红书链接或本地 MP4，拆出钩子与五段节奏比例，换主题一键生成带离线中文配音与高清运镜画面的 1080×1920 竖屏成片，可存成爆款模板反复换题再拍。
2. **链接工作流学习与直接运行（Workflow Hub）**：粘贴 X 长文、网页链接或文案，自动提炼原则、指标、步骤，在后台 Agent 会话中一键执行。内置土豆姐原则·目标·实证、Theo 代码库提速审计等工作流；L0 常驻原则 1500 字预算封顶防上下文腐化，L1 默认按需调用。
3. **纯 API 工具循环与安全审批（Pure API Tool Loop）**：填一个 OpenAI 兼容 API Key 或选本机 Ollama 本地模型即可使用，文件写入先弹审批卡确认。
4. **四层记忆星云（Memory Nebula）**：分层记忆与预算封顶召回，本地保存。
5. **离线语音与隐私（On-device Voice）**：内置 `whisper.cpp` 与 tiny 模型开箱可用，人声不出本机。

## 安装说明 Installation (v0.3.24)

- **中英文双语安装界面**：安装包内置简体中文（Simplified Chinese）和 English，默认随 Windows 系统语言自动匹配。
- **免 UAC 当前用户安装**：默认安装到当前用户目录（`%LOCALAPPDATA%\Astil`），无需管理员权限；安装器默认提供简体中文与英文环境自适应。
- **文件大小 / Size**: 120.06 MiB
- **SHA-256**: `4855c3148a4bbc9d637ec2b78a8e18eb43a799bf390ab727c303c51b2e2c32dc`

在 Windows PowerShell 中核对哈希：
```powershell
certutil -hashfile "下载路径\Astil_Windows_x64-setup.exe" SHA256
```

## 隐私与说明

所有本地记忆、规则与离线语音识别默认保留在你自己的电脑上。软件安装包随 Release 发布，官网静态托管于 GitHub Pages。
