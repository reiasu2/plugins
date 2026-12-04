# Reims-Go 插件市场

本仓库维护 [Reims-Go](https://github.com/Nwflower/Reims-Go) 的官方与社区插件市场目录。插件压缩包由作者托管在各自仓库的 GitHub Releases 中，本仓库只登记仓库链接，并定时自动同步最新版本与安全校验结果。

## 如何上架插件

只需提交一次 Pull Request 登记插件仓库，后续你在自己仓库发布新的 GitHub Release 时，市场会自动拉取最新版本、执行安全检查并更新索引，无需每次发版都重新提 PR。

### 第一步：打包并检查插件

使用最新版 Reims-Go 命令行工具对插件目录做体检并打包：

```powershell
reims-go plugin doctor ./my-plugin
reims-go plugin pack ./my-plugin
```

打包完成后会生成一个标准插件压缩包。

### 第二步：发布到 GitHub Releases

在你的开源插件仓库新建一个 Release，并将上一步生成的 `.zip` 压缩包上传为 Release 附件：

- 面向普通用户的正式版本发布为普通 Release（对应 `stable` 通道）。
- 仍在测试中的预览版本勾选「Pre-release」（对应 `alpha` 通道）。

### 第三步：登记到本仓库

在 [registry.json](registry.json) 的 `plugins` 列表中新增一条登记记录并提交 PR：

```json
{
  "id": "yourname.theme.example",
  "repo": "your-name/reims-theme-example",
  "kind": "theme",
  "trust": "community",
  "channel": "stable",
  "tags": ["theme", "dark"]
}
```

如果同一个仓库还发布了其他用途的 Release，可额外加上 `tag_prefix` 来限定只同步特定前缀的标签。插件名称、简介、版本号、图标、许可证、兼容范围与校验哈希均由市场自动从压缩包提取，无需手动填写。

## 编写建议

- **插件图标**：在插件清单中声明背景色令牌（支持 `indigo`、`purple`、`sky`、`rose`、`emerald`、`amber`、`teal`、`slate`）和包内的单色 SVG 前景图标，市场与客户端会统一使用你声明的图标。
- **语言包**：标题和简介直接用对应语言书写即可，无需额外适配中英文，简介保持精炼的一句话（例如繁体中文语言包：「為 Reims-Go 提供繁體中文介面。」）。

## 安全审核与红线

市场会在 PR 审核与每次自动同步时运行静态安全检查，以下内容会被直接拦截：

- 包含任何 Apple 专有系统文件、闭源固件、SMC OSK 或真实硬件序列号。
- 在 SVG 图标中嵌入脚本、内联事件或外部链接。
- 夹带未声明的可执行程序、系统脚本或未纳入校验清单的文件。
- 含原生可执行程序或交互脚本的插件必须开源，且客户端在安装和更新导致文件哈希变化时都会向用户披露风险并要求重新确认。

## 软撤回

若插件停止维护、发现安全问题或已有替代品，维护者会将其移入 [withdrawn.json](withdrawn.json)。新用户将无法继续安装并会看到替代提示，已安装用户的本地插件不会被静默删除。
