# CidianApp 发行版说明（便携版）

本仓库用于发布 CidianApp 的说明文档与版本信息。实际可运行的便携版程序不随仓库提交（体积较大），请通过下方“下载链接”获取。

## 下载链接

- 便携版 ZIP（百度网盘）：<https://pan.baidu.com/s/1FDiHYtiJrPBfudUCozxbTQ?pwd=amtf>  （提取码：amtf）
- 文件名：`CidianApp-portable.zip`（这是文件名，不是网址）
- SHA256 校验：`1A9B3C2434D5E27F45AB0BDE2DB3C371B78CFAABDCD2F223A23CAB86D389C13B`

> 提示：GitHub 对单个发布资产大小有限制（常见为 2GB），本项目便携包约 4.8GB，建议存放在百度网盘 / 阿里云 OSS / 腾讯云 COS / 七牛云 / OneDrive / Google Drive 等外部存储，并在此处提供下载链接。

## 便携版使用步骤

1. 下载并解压便携版 ZIP 到任意文件夹。
2. 进入解压后的目录，双击 `CidianApp.exe`。
3. 程序会在本地启动服务，浏览器自动或手动访问 `http://127.0.0.1:8000/`。
4. 常用检查：
   - `http://127.0.0.1:8000/api/ping`（返回 200 表示服务正常）
   - 首页与目录可访问。

## 常见问题（FAQ）

- 问：浏览器提示“无法找到 cidianapp-portable.zip 的 DNS 地址”？
  - 答：`cidianapp-portable.zip` 是文件名，不是网站域名。请不要把文件名直接输入浏览器地址栏。
  - 正确做法：点击上面的百度网盘链接下载；或在本地文件管理器中打开已下载的 ZIP 文件。

## 快速更新词库与经文数据

更新前建议先备份便携版目录。

- 词库（SQLite）：放置在 `cdsj/` 目录（如 `dfbcd.db`、`fxcd.db` 等）。替换或新增 `.db` 文件即可。
- 经文目录与内容：位于 `jssj/`
  - 目录文件：`jjml.txt`（基础目录，决定左侧目录展示）
  - 全量映射：`all_sutras.txt`（用于检索与索引，推荐同步更新）
  - 经文内容：`ftjw/`、`jtjw/`、`xdjw/` 等子目录下的 JSON（例如 `jingang.json`、`xinjing.json`）
  - 新增流程：将 JSON 放入对应子目录 → 在 `jjml.txt` 加入条目 →（可选）在 `all_sutras.txt` 维护映射 → 运行程序并点击目录验证。

更多细节请参考 `docs/README-使用说明.md` 与 `docs/更新词库与经文指南.md`。

## 仓库内容说明

- `docs/`：用户使用说明与维护指南。
- 不提交的内容：打包产物（便携版 ZIP）、可执行文件、超大数据文件。

## 发布与分发建议

- 源代码与说明在 GitHub；大文件（ZIP）放外部存储，在 README 中提供下载链接与 SHA256 校验。
- 如需在 GitHub Release 发布，可上传“校验文件（SHA256）与更新日志”，并附外部下载链接。
- 如必须在 GitHub 上传大文件，可考虑 7-Zip 多卷（每卷不超过 2GB），但用户需手动合并；不推荐 Git LFS 处理 5GB 级别文件。