# 天枢 Zenith · 官方发布与更新

这里是 **天枢 Zenith · FB 投放工作台** 的公开更新渠道，只存放发布成品、版本清单和更新说明。

- **最新稳定版与下载：** [Releases](https://github.com/HankyTeosn/fb-workbench-releases/releases/latest)
- **扩展内检查的版本清单：** [`channel/stable.json`](channel/stable.json)
- **开发者 / 仓库：** HankyTeosn
- **许可：** MIT（随扩展包附 `LICENSE`）

> 本仓库只分发已编译的扩展成品，不包含扩展源码、生产授权服务代码、客户数据或任何密钥。它不是源代码仓库，也不接收问题反馈单。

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
Get-FileHash .\fb-workbench-v3.6.2.zip -Algorithm SHA256
(Get-Item .\fb-workbench-v3.6.2.zip).Length
```

两个值都要和发布页 / 版本清单一致。不要使用来历不明、版本号更高或校验不符的包。

## 发布节奏与边界

- 通道：`stable`（稳定版）；发布前先在本地完成授权、核心加密与界面回归。
- 扩展更新与**商用授权**是两条独立链路：更新不会自动发卡、续期或解除机器绑定。
- GitHub 的 `raw.githubusercontent.com` 与 Releases 在部分网络下需要可用的网络环境；扩展检查超时为 8 秒，失败不阻断使用。

---

王老吉团队 · 天枢 Zenith
