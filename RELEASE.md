# 发布与上传指南（GitHub + 外部下载）

## 1. 准备发布内容

- 本仓库包含说明文档（`docs/`）与 README，不包含 4.8GB 的便携版 ZIP。
- 将便携版 ZIP 上传到外部存储（百度网盘 / OSS / COS / Kodo / OneDrive / Google Drive 等），并获取下载链接。
- 当前外部下载链接（百度网盘）：<https://pan.baidu.com/s/1FDiHYtiJrPBfudUCozxbTQ?pwd=amtf> （提取码：amtf）
- 校验值（SHA256）：`1A9B3C2434D5E27F45AB0BDE2DB3C371B78CFAABDCD2F223A23CAB86D389C13B`

提示：`CidianApp-portable.zip` 是压缩包文件名，不是网址。请使用上面的“https://pan.baidu.com/...”链接访问并下载；下载完成后在文件管理器中双击 ZIP 解压。

## 2. 初始化并上传到 GitHub（命令行示例）

在 PowerShell 或命令行中执行：

```bash
cd E:\cidian\github

# 初始化仓库
git init

# 设置主分支
git add .
git commit -m "Initial release docs"
git branch -M main

# 替换为您的 GitHub 仓库地址
# 例如：https://github.com/<your-username>/<repo-name>.git
git remote add origin https://github.com/<your-username>/<repo-name>.git

# 推送到 GitHub
git push -u origin main
```

## 3. 创建 GitHub Release（推荐）

- 在 GitHub 仓库页面 → Releases → “Draft a new release”。
- 版本号建议如：`v1.0.0`。
- Release 内容包含：
  - 本次更新说明（新增词库/经文等）。
  - 外部下载链接（贴上网盘或对象存储地址）。
  - SHA256 校验值（用于校验下载文件完整性）。

## 4. 如果必须在 GitHub 上传大文件（不推荐）

- 方案：使用 7-Zip 多卷分割，每卷 ≤ 2GB。
- 命令示例（需安装 7-Zip）：

```bash
# 将 ZIP 分割为 2GB 多卷（生成 .7z.001、.7z.002、...）
7z a -v2000m CidianApp-portable.7z E:\cidian\installer\output\CidianApp-portable.zip
```

- 然后将各卷文件上传到同一个 Release 下，用户下载全部卷后用 7-Zip 解压。

## 5. 外部下载地址的建议与说明

- 百度网盘：上传后生成分享链接，建议同时提供校验值。
- 对象存储（OSS/COS/Kodo）：可设置公开读，并用 CDN 加速；适合稳定分发。
- OneDrive/Google Drive：跨平台易用，适合海外访问。

## 6. 后续维护流程（简版）

- 更新词库与经文：替换便携版目录中的 `cdsj/` 与 `jssj/` 对应文件。
- 本地验证通过后，重新生成便携版 ZIP，更新外部下载链接与校验值。
- 在 GitHub 仓库更新 README 与 Release 说明，标注更新内容与新链接。

## 常见问题（FAQ）

- 浏览器提示“无法找到 cidianapp-portable.zip 的 DNS 地址”？
  - 原因：把文件名误当成网址输入到了地址栏。
  - 解决：点击或复制上面的百度网盘链接（必须包含 https://），进入页面后输入提取码下载；下载完成后在本地打开 ZIP 文件。