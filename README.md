# ezScreenShot（Windows）

轻量 Windows 托盘截图工具，.NET 8 WinForms。

## 功能

- 默认截图快捷键：`Ctrl + Shift + F`，可在托盘右键菜单中自定义。
- 首次选择矩形截图区域，之后记住该区域；可从托盘菜单重新选择。
- 保存目录首次选择后记住；可从托盘菜单更改。
- 截图后输入文件名，回车保存为 PNG；同名文件直接覆盖。
- 截图保存成功后不显示右下角通知。
- 不联网、不上传截图。
- 使用 Ed25519 验证授权，授权绑定到单台 Windows 电脑。
- 托盘右键菜单提供「软件授权…」和简明「软件使用说明」。

## 托盘右键菜单

- 选择/更改截图区域…
- 选择/更改保存文件夹…
- 打开保存文件夹
- 自定义快捷键…
- 软件使用说明
- 软件授权…
- 退出

右键菜单不再提供「复制本机授权机器码」入口。机器码仍可在「软件授权」窗口中查看和复制。

## 自定义快捷键

右击托盘图标，选择「自定义快捷键…」，点击输入框并按下组合键，至少需要包含 Ctrl、Alt 或 Shift 修饰键。快捷键注册失败（例如被其他程序占用）时，会恢复原快捷键。设置保存在程序目录的 `settings.json` 中，重启后继续生效。

## GitHub Actions：手动设置版本并发布 Releases

本仓库不会因导入源码、push 或普通提交自动构建。只有手动运行工作流才会构建。

1. 打开 GitHub 仓库的 **Actions**。
2. 选择 **Build ezScreenShot and publish Release**。
3. 点击 **Run workflow**。
4. 在 `Release 版本号` 填写版本，例如 `v1.0.0`。
5. 可选填写 Release 标题。
6. 点击运行。构建成功后，工作流会自动创建/更新对应 Release，并把 `ezScreenShot.exe` 直接上传到该 Release。

不会上传 Actions Artifacts，也不会自动由 push/tag 触发构建。工作流采用 Windows x64、.NET 8、自包含压缩单文件发布；用户无需单独安装 .NET 8。

## 授权

使用 Ed25519 验证授权。程序内置公钥：

```text
MCowBQYDK2VwAyEABLHkBjACjcxTjOw2P6yQUuTOau4hTVzp6/1NgtH9he4=
```

授权绑定本机机器码。授权 JSON 由配套离线签发工具生成；私钥绝不可放入本仓库或交给最终用户。签名字段规则必须与配套授权管理器保持一致。

授权文件默认保存至：

```text
%LOCALAPPDATA%\\ezScreenShot\\license.json
```
