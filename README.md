# 天枢 Zenith · 官方发布与更新

这里是 **天枢 Zenith · FB 投放工作台** 的公开更新渠道，存放扩展发行成品、Windows 原生授权助手安装包、版本清单和更新说明。

- **最新稳定版与下载：** [Releases](https://github.com/HankyTeosn/fb-workbench-releases/releases/latest)
- **扩展内检查的版本清单：** [`channel/stable.json`](channel/stable.json)
- **开发者 / 仓库：** HankyTeosn
- **许可：** MIT（随扩展包附 `LICENSE`）

> 本仓库只分发扩展发行包与原生授权助手安装程序，不存放扩展开发仓库、授权服务源码、客户数据或任何生产密钥。扩展包含运行所需脚本、界面、免费基础算法与云端客户端；部分客户端业务逻辑仍可阅读，云端付费结果与评分规则不以明文随包分发。Release 页面自动附带的 `Source code (zip)`、`Source code (tar.gz)` 仅为 GitHub 自动生成的公开渠道快照，不是扩展或原生助手安装包。

## 首次安装：扩展与 Windows 原生授权助手

免费功能只需要扩展；激活专业版还需要 Windows 原生授权助手。它们是两个独立安装项，均从 [最新 Release](https://github.com/HankyTeosn/fb-workbench-releases/releases/latest) 的 **Assets** 下载：

| 附件 | 用途 | 当前版本校验（v3.21.0） |
|---|---|---|
| `fb-workbench-v3.21.0.zip` | 天枢扩展包，后续也从这里更新 | 1,594,142 字节；SHA-256 `d945785b013f357e9e2cd4acb1dc15876703b7188d3c51851f6eb3f9ef871528` |
| `zenith-auth-host-win64.zip` | Windows 10/11 原生授权助手，只在本机计算设备机器码 | 219,345 字节；SHA-256 `b62c04d458f4a16e166c4413089373ca0787469262b58a9747ec90f12a7ead8c` |

### 安装原生授权助手

1. 完整解压 `zenith-auth-host-win64.zip`，**不要只在压缩包里双击运行**。
2. 双击解压目录中的 `安装.bat`，看到安装成功后，完全关闭并重新启动浏览器。
3. 打开扩展的授权页，确认可显示「本机机器码」，用「复制」将机器码发给管理员办卡或换机。该机器码与这台设备绑定。
4. 重装或换机时先按客服指引处理原设备绑定，再在新机安装助手并激活。仅更新扩展不需要重装助手。

安装脚本只写当前用户目录（`%LOCALAPPDATA%\ZenithAuth`）和浏览器原生消息注册表项，不需要管理员权限。助手负责计算设备机器码，不联网、不读取扩展数据，也不包含付费计算或授权判定。它目前未做代码签名，Windows SmartScreen 可能弹出提示。

### 安装扩展

1. 完整解压 `fb-workbench-v3.21.0.zip`；记住解压后直接含 `manifest.json` 的那一层目录。
2. 在 Chrome 或 Chromium 兼容浏览器打开 `chrome://extensions`，开启「开发者模式」。
3. 点「加载已解压的扩展程序」，选择含 `manifest.json` 的目录。
4. 如果中文 Windows 自带解压后的文件中文名显示异常，请用支持 UTF-8 文件名的方式解压；Chrome 不能读带 `_` 开头条目的目录（`_locales` 除外），也不支持直接安装拖入的 zip。

## 扩展内怎么更新

在扩展的「设置与授权 → 关于天枢」里找到 **版本与更新**，点「重新检查」。

- 有新的稳定版：卡片会显示版本号、更新说明、包大小，以及「下载更新包」。
- 已是最新：显示当前版本，不出现下载按钮。
- 检查失败：不影响已有功能和授权，稍后可重试。

更新包由扩展固定到本仓库的 Releases 地址；版本清单也会核对通道、版本、文件大小、SHA-256 和下载地址。扩展不会下载并执行远程脚本，也不会静默改写正在使用的扩展目录。

## 手动更新（Chrome / Chromium 系浏览器）

1. 下载 `fb-workbench-v<版本>.zip` 到一个**新的空文件夹**后解压。
2. 在 `chrome://extensions` 打开开发者模式。原来就是从解压目录加载的，把新文件解压覆盖到**同一个扩展目录**（先退出浏览器或保留一份旧目录备份更稳妥）。
3. 回到扩展管理页，点天枢卡片上的 **重新加载**。扩展 ID 保持 `fnggmnngggdnhjjbjchfpkefcfoipepb`。
4. 打开扩展的「关于天枢」确认版本号。已有本地设置、模板与工作台数据保留；授权仍绑定本机，到期、作废或解绑会照常锁定付费功能。

> 正在使用 AdsPower 等独立浏览器资料时，请更新该浏览器里加载的那一份扩展，并重新加载扩展。页面里打开的旧工作台如果是更新前已经载入的，关闭重开一次。

## 校验下载包

`channel/stable.json` 的 `sha256` 与 `size` 对应发布包。Windows PowerShell：

```powershell
Get-FileHash .\fb-workbench-v3.21.0.zip -Algorithm SHA256
(Get-Item .\fb-workbench-v3.21.0.zip).Length
```

两个值都要和发布页 / 版本清单一致。不要使用来历不明、版本号更高或校验不符的包。

## 发布节奏与边界

- 通道：`stable`（稳定版）；发布前先在本地完成授权、核心加密与界面回归。
- 扩展更新与**商用授权**是两条独立链路：更新不会自动发卡、续期或解除机器绑定。
- GitHub 的 `raw.githubusercontent.com` 与 Releases 在部分网络下需要可用的网络环境；扩展检查超时为 8 秒，失败不阻断使用。

---

王老吉团队 · 天枢 Zenith
