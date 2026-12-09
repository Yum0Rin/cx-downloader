# 历史版本：更新源选择-v1.4.9-20261127

> **本目录内容 = 改动前（1.4.8 正式版）的 `cx_download.py` / `cx_download_gui.py`。**
> 当前正式版是仓库根目录里改动后的版本；本目录仅存档、不参与交付。

## 1. 为什么改

v1.4.8 把三平台产物都镜像到 Gitee 之后，更新链路出现两个不顺手的地方：

1. **用户没法自己定走哪边**。境内清单里同一个包有「Gitee 附件 + GitHub」两条地址，
   程序一律按清单顺序（境内优先）逐个回退。境内镜像快，但它**忽略 `Range`**，
   断线只能整包重下；也有人就是只信 GitHub。这个选择以前只能靠改清单内容间接影响。
2. **macOS / Linux 拿不到镜像**。`_release_info()` 和清单生成脚本都写死只认 `*.exe`，
   所以 mac/linux 用户的「下载新版本」永远跳 GitHub，境内不通就等于没镜像可用。

## 2. 改了哪些文件 / 核心差异

- `cx_download.py`（`__version__` 1.4.8 → 1.4.9）
  - 新增源归类常量与函数：`MIRROR_HOSTS` / `GITHUB_HOSTS` / `UPDATE_SOURCE_KEYS`、
    `_host_of()`、`asset_source(url)`（→ `mirror` / `github` / `other`）、
    `release_page_of(url)`（下载地址 → 该版 Release 网页）。
  - 新增平台过滤：`PLATFORM_TAGS`、`platform_tag()`、`asset_matches_platform(name, url)`
    —— 按产物名里的 `-windows.exe` / `-macos` / `-linux` 认领当前平台的包，
    顺带把清单里的 `latest.json` 这类非产物条目排除掉。
  - `_release_info()` 的资产筛选由 `endswith(".exe")` 换成 `asset_matches_platform()`，
    于是三平台都能带出 `asset_urls` / `asset_size` / `asset_digest`。
  - 新增挑选入口：`pick_update_urls(info, pref)`、`pick_release_page(info, pref)`。
    `pref` = `auto`（清单原顺序逐个回退）/ `mirror` / `github`；
    选定源没有地址时返回空列表，由界面提示，**不偷偷换源**。
- `cx_download_gui.py`
  - 模块级 `UPDATE_SOURCE_BY_VALUE` / `UPDATE_SOURCE_BY_LABEL`（复用 core 的
    `UPDATE_SOURCE_KEYS`，界面不再自己抄一份文案）。
  - 「设置 → 关于」新增「更新下载源」`ToggleGroup`（自动 / 境内镜像 / GitHub），
    写入设置项 `update_source`；`_restyle_for_theme()` 一并同步它的高亮。
  - `_show_update()` 打开时就按选定源算好 `self._upd_urls` / `self._upd_page`，
    「下载新版本」「浏览器下载」都打开这个页面；弹窗说明里写明「下载源设置：X（共 N 个地址）」。
  - `_auto_update()` 只下载 `_upd_urls` 里的地址；一个都没有时不匿名回退到另一源，
    而是日志提示 + 打开 Release 页。工作线程开头报一行「下载源：…」。
- `packaging/make_update_manifest.py`：`ASSET_SUFFIXES = ("-windows.exe", "-macos", "-linux")`
  取代只收 `.exe` 的判断，三平台各输出「境内附件 + GitHub 原地址」两条。
- `README.md` / `CHANGELOG.md`：快速开始改成「三平台都有 Gitee 镜像」；更新章节加第 4 步
  「选源」；写明境内附件不支持断点续传；维护者折叠块补上传三平台产物。

## 3. 前后对比

| 场景 | 1.4.8（本目录存档） | 1.4.9 |
| --- | --- | --- |
| Windows 一键更新选源 | 固定按清单顺序（境内→GitHub） | 自动 / 只用境内 / 只用 GitHub |
| macOS、Linux 更新 | 只有 GitHub 地址，「下载新版本」跳 GitHub | 清单含三平台，可按选定源落 Gitee 或 GitHub |
| 选定源没有包 | —— | 明确提示 + 打开 Release 页，不悄悄换源 |
| 清单里混入非产物文件 | Windows 靠 `.exe` 后缀过滤 | 按平台标记过滤，三平台都排除杂项 |
| 设置文件 | 无 `update_source` | 新增 `update_source`；缺省视为 `auto`，老配置无需清理 |

## 4. 口径影响

- 更新弹窗/日志新增「下载源」字样；「浏览器下载」打开的页面可能是 Gitee 的 tag 页
  （自动模式下境内优先），不再是固定 GitHub。
- 清单（`latest.json`）从「只有 exe」变成「三平台条目」，条目数变多，但每台机器只看自己那条。
- Gitee 附件不支持 `Range`，所以选「境内镜像」时**跨次断点续传失效**（同一次下载内仍续传）。

## 5. 怎么回滚

把本目录的 `cx_download.py.before` / `cx_download_gui.py.before` 覆盖回仓库根目录的
同名文件，重新 `build.ps1`（Windows）或 `bash build.sh`（Linux / macOS）打包即可；
`packaging/make_update_manifest.py`、README、CHANGELOG 可一并回退，不影响功能。
已写进 `~/.cx_download_gui.json` 的 `update_source` 字段在旧版会被忽略，无需手工删除。
