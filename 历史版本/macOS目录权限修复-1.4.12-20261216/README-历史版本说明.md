# macOS 保存目录权限修复（v1.4.11 → v1.4.12）

## 为什么改
macOS 测试用户（Aurora）在群里反馈 v1.4.11 两个 bug：扫描单个课程链接、扫描全部课程都「识别不到任何课件」。
两张截图日志同一行红字：`检查失败：[Errno 1] Operation not permitted: '/Users/aurora/Desktop/大三上'`。

根因不是解析回归，而是 **macOS TCC 隐私保护**：未签名/未公证的 `.app` 没拿到授权时，
一碰 `~/Desktop`、`~/Documents`、`~/Downloads` 就返回 EPERM。`find_local_course_dir()` 里的
`os.listdir(base)` 撞上它 → 抛异常 → 界面打成「检查失败」，而兜底文案又把原因甩给「登录态/没课件」，误导排查。
另外 `DEFAULT_OUT` 在 mac 上默认落在 `~/Downloads`，本身也是受保护目录，开箱即踩。

## 改了什么
- `cx-download.spec`：BUNDLE 的 `info_plist` 增加 `NSDesktopFolderUsageDescription` /
  `NSDocumentsFolderUsageDescription` / `NSDownloadsFolderUsageDescription`，让 macOS 首次访问弹授权框。
- `cx_download.py`：新增 `DirAccessError` 异常 + `preflight_dir()` 预检 + `_dir_perm_msg()`；
  `find_local_course_dir()` 捕获 `os.listdir` 的 PermissionError 转成 `DirAccessError`（带 mac 授权指引）。
- `cx_download_gui.py`：mac 默认保存目录改到 `~/超星下载`（避开受保护位置）；扫描/检查/下载启动前调
  `_preflight_outdir()`，遇权限问题当场给清晰提示并中止；`_scan_finish()` 不再把权限失败误报成登录态。
- `selftest.py`：`REQUIRED_CORE_ATTRS` 增加新符号，确保冻结包带的是新 core。
- `README.md` / `CHANGELOG.md`：mac 安装段与排障表加「保存目录别选桌面/文稿/下载 + 如何授权」提醒。

## 前后对比
- 改前：mac 用户把保存目录设在桌面 → 扫描全线「检查失败：[Errno 1]」，兜底文案指向登录态，用户以为工具坏了。
- 改后：启动即预检目录，被 TCC 挡时明确提示「macOS 隐私保护，请授权或换目录」；默认目录不再落在受保护位置；
  Info.plist 带用途声明，首次访问可弹系统授权框。

## 口径影响
仅影响 macOS 的目录访问提示与默认落点；Windows/Linux 行为不变（预检只在权限失败时介入）。

## 怎么回滚
把本目录内 `*.before` 覆盖回仓库根同名文件即可（去掉 `.before` 后缀）。
注意 `.app` 只能在 macOS runner 上重打，回滚源码后需重新打 tag 走 CI 才能出旧行为的产物。
