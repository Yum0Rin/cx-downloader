# macOS 打包 .app 与登录态修复（v1.4.11，2026-12-15）

## 为什么改

1. **macOS 产物不好用**：v1.4.10 及以前 Release 里的 macOS 包是无扩展名单文件
   `cx-downloader-<版本>-macos`，要开终端 `chmod +x` 再敲命令启动，不能双击、没有图标、
   没有被系统认成应用。用户要求打包成 `.app`。
2. **「换号」弹窗没有「用 Firefox 自动」**：mac 用户反馈点「换号」后看不到这个选项。
   根因是 `_fill_accounts()` 在 `firefox_accounts()` 返回空列表时直接 `return`：
   Firefox 磁盘里只有残缺 Cookie（截图日志显示 `Firefox Cookie 3 项，没看到 UID/_uid/uname`，
   没有登录票的组被 `firefox_accounts()` 过滤掉 → 空列表），于是连下面两个按钮都没渲染。
3. **手动 Cookie 报 latin-1 编码错误**：截图日志 `读取课程列表失败：请求失败：
   'latin-1' codec can't encode character '\u2026' in position 512: ordinal not in range(256)`。
   用户粘贴的 Cookie 里混入了省略号 `…`（U+2026，非 ASCII），urllib 发请求时按 latin-1
   编码请求头直接抛异常，扫描/读课程列表整个中断。

## 改了啥

| 位置 | 改动 |
| --- | --- |
| `cx_download.py` `sanitize_cookie_header()` | 新增：剥掉 `Cookie:` 前缀、全角分号转半角、按分号逐段检查，丢弃含非 ASCII 字符（如 `…`、中文标点）的项，同名只留第一个 |
| `cx_download.py` `cookie_unsafe_chars()` | 新增：列出 Cookie 里不能进 HTTP 头的字符（给日志报原因） |
| `cx_download.py` `fetch_status` / `download` / `_get_text` / `remote_probe` | 把 Cookie 统一过 `sanitize_cookie_header()` 再放进请求头，任何来源（手贴/配置文件/CLI）都不会再触发 latin-1 崩溃 |
| `cx_download.py` `__version__` | 1.4.10 → 1.4.11 |
| `cx_download_gui.py` `_fill_accounts()` | 空账号列表分支不再提前 `return`：始终渲染「用 Firefox 自动（cookie 最全的那个）」，无实时票时始终渲染「让 Firefox 开启实时读取」；空列表提示补一句说明 |
| `cx_download_gui.py` `paste_cookie()` | 粘贴时调用 `sanitize_cookie_header()`，有非法字符/丢弃项时写 warn 日志说明；清洗后为空则弹窗提示回浏览器重新复制 |
| `cx_download_gui.py` `_resolve_cookie()` / `_cookie_candidates()` / `_update_auth_label()` | 手动 Cookie 统一取清洗后的值 |
| `cx_download_gui.py` `_show_update()` | 非 Windows 更新提示按平台区分，macOS 写「下载 .zip 解压后替换 .app」 |
| `cx-download.spec` | 按平台分支：darwin 走 onedir + `COLLECT` + `BUNDLE` 产出 `超星文件下载器.app`（含 Info.plist、`app.icns`、bundle id、版本号）；Windows/Linux 保持 onefile |
| `build.sh` | 识别 Darwin：产物为 `dist/超星文件下载器.app`，图标改找/生成 `app.icns`，自检跑 `.app/Contents/MacOS/超星文件下载器`，完成提示按平台区分 |
| `.github/workflows/build.yml` | Linux / macOS 产物步骤拆开：Linux 仍拷裸二进制，macOS 用 `ditto -c -k --sequesterRsrc --keepParent` 压成 `cx-downloader-<tag>-macos.zip`；Release 上传拆成 Linux / macOS 两步 |
| `packaging/make_update_manifest.py` | `ASSET_SUFFIXES` 加入 `-macos.zip`（保留 `-macos` 兼容旧包） |
| `selftest.py` | `REQUIRED_CORE_ATTRS` 加 `sanitize_cookie_header`；`ASSET_NAMES["macos"]` 改为 `-macos.zip` |
| `requirements.txt` | 增加 `pillow>=10`（打包时生成 `app.icns` 用） |
| `README.md` | mac 安装步骤改成解压 `.zip` → 双击 `.app` / 右键打开；更新清单协议与产物名；补 latin-1 报错 FAQ；已知限制改为「未签名未公证」 |
| `CHANGELOG.md` | 新增 `[1.4.11] - 2026-12-15` 条目 |

## 前后对比

| 场景 | 之前 | 现在 |
| --- | --- | --- |
| macOS 安装 | 无扩展名二进制，终端 `chmod +x` 运行 | 解压得到 `超星文件下载器.app`，双击打开 |
| 换号弹窗遇到残缺 Firefox Cookie（列表为空） | 只有提示文字，没有「用 Firefox 自动」按钮 | 始终显示「用 Firefox 自动」和「让 Firefox 开启实时读取」 |
| 手动 Cookie 含 `…` 等非 ASCII | `'latin-1' codec can't encode character '\u2026' ...` 崩溃 | 含非法字符的段被忽略并在日志提示，合法段照常发送；仍登录失败会提示重新复制 |
| 更新清单的 mac 资产 | `-macos` | `-macos.zip`（旧 `-macos` 仍匹配） |

## 口径影响 / 已知取舍

- 被 `…` 截断的 Cookie 项整段丢弃（而不是把 `…` 删掉拼回去）：拼回去的值也是错的，
  丢弃后由服务端判定是否还有效，日志里明确告知用户重新复制。
- macOS 的 `.app` 仍未签名 / 未公证，首次打开需右键 →「打开」或 `xattr -dr com.apple.quarantine`；
  CI runner 产出 arm64 包，Intel Mac 仍建议跑源码。
- 本机是 Windows，PyInstaller 不能跨平台打 macOS 包；`.app` 必须由 CI 的 macos job 产出。
- 老版本（≤1.4.10）mac 客户端检查更新时 `asset_matches_platform` 按子串匹配 `macos`，
  `-macos.zip` 仍能识别到该资产；手动更新提示已改为解压替换 `.app`。

## 怎么回滚

```bash
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/cx_download.py.before cx_download.py
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/cx_download_gui.py.before cx_download_gui.py
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/selftest.py.before selftest.py
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/build.sh.before build.sh
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/cx-download.spec.before cx-download.spec
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/requirements.txt.before requirements.txt
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/README.md.before README.md
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/CHANGELOG.md.before CHANGELOG.md
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/.github/workflows/build.yml.before .github/workflows/build.yml
cp 历史版本/macOS打包app与登录态修复-1.4.11-20261215/packaging/make_update_manifest.py.before packaging/make_update_manifest.py
```
