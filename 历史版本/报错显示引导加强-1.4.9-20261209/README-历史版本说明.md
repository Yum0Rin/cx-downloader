# 报错显示与引导加强（v1.4.9 第二轮，2026-12-09）

## 为什么改

群里一位 macOS / Windows 用户在 12-08 17:36 发来的截图是**决定性证据**：

- v1.4.8 macOS，**Cookie 框是空的**（没有手贴 Cookie）；
- 登录态那一行绿色写着「本机 Firefox（3 条 chaoxing cookie）」；
- 日志只有两行循环：「读取账号全部课程… / 登录态：Firefox Cookie」，**没有原因、没有下一步**；
- 弹窗写着「账号里没读到课程，检查登录态后再试。」

对照她 12-09 早上的三条回答（① 控制台跑接口 = 需要重新登录 ② 没提示重新登录，只说没扫到课程
③ 能看到账号名但扫描全部课程说没识别到登录态），可以确定：

> 她那份磁盘 cookie 是**半死登录态**（身份票在、会话票没了），而界面把这件事说成了
> 「账号里没课」，并且那一行绿色的「3 条」在截图里**完全看不出缺了什么**。

第一轮（`历史版本/登录态误报修复-1.4.9-20261208/`）修的是"过期手贴 Cookie 盖住浏览器票"，
她的截图证明**她不是那个成因**（她根本没粘 Cookie）→ 本轮改的是**说清楚**这一件事。

## 改了啥

| 位置 | 改动 |
| --- | --- |
| `cx_download.py` `cookie_ticket_brief()` | 新增：行内用的极短结论 `票齐 / 缺会话票 / 缺身份票` |
| `cx_download.py` `cookie_count()` | 新增：有几项票（取代「1001 字符」这种无意义数字） |
| `cx_download.py` `describe_cookie(c, with_names)` | 新增 `with_names`：日志里把**每张票的名字**列出来 |
| `cx_download.py` `cookie_ticket_note()` | 新增：只剩身份票时给一句「账号名还能看到、课程接口不认」 |
| `cx_download_gui.py` `_update_auth_label()` | 重写：按 **失效 > 哪份票在干活 > 票的细节 > 账号名** 取舍，避免被裁 |
| `cx_download_gui.py` `_refresh_firefox_cookies()` | 顺带存下分组结论 `_fx_ticket_brief` 供那一行用 |
| `cx_download_gui.py` `_try_with_cookies()` | 最后一份被拒时不再说「换下一份登录态…」，改「后面没有可试的了」 |
| `cx_download_gui.py` `_run_list_courses()` | 「几份都被拒了」→「试了 N 份：…」+ 服务器原话 + 缺票提示 |
| `cx_download_gui.py` `_scan_finish()` | 「先把登录态弄好」→ 具体三步；无附件那条指向日志的候选行 |
| `cx_download_gui.py` `_fill_accounts()` | 换号弹窗加一句：点账号 = 把这一刻的 cookie 粘进框，以后不自动跟上 |

## 前后对比

| 场景 | 之前 | 现在 |
| --- | --- | --- |
| 她那种半死票 | 登录态：本机 Firefox（3 条 chaoxing cookie）（绿） | 登录态：本机 Firefox（3 条，缺会话票） · 账号 X |
| 课程列表被拒（只有一份票） | 几份登录态都被拒了 —— 课程列表接口：请重新登录 | 课程列表接口不认这份登录态（试了 1 份：Firefox Cookie） —— 服务器原话：请重新登录<br>+ Firefox Cookie：没读到会话票 p_auth_token/cx_p_token —— … |
| 手贴 Cookie 过期 | 登录态：手动 Cookie（1001 字符） | 登录态：手动 Cookie（11 项，缺身份票） |
| 失效 + 回退同时成立 | 一整行拼起来 816px，**被卡片裁成半截** | 503px，只留「已失效：重新登录后点「换号」」 |
| 扫描中断 | 先把登录态弄好，再点「扫描」重试 | 浏览器里退出学习通再重新登录一次，回来点「换号」重选账号，然后再点「扫描」 |

## 口径影响 / 已知取舍

- `cookie_ticket_brief` 的「缺会话票」是**观察不是判据**：本机 12 项那份两种票都有且能扫，
  但没证明少了就一定扫不了；文案一律写成「常常是…」，并把判定交给服务端。
  （上一轮就是被「缺 JSESSIONID」这种断言带偏过，别再犯。）
- 失效那一行不再显示账号名 —— 刻意取舍，宽度只有 693px。
- 换号弹窗那句可能让人不敢点账号；但**不写更糟**：点了就等于复制出一份将来会过期、
  并且会盖住浏览器登录态的手贴 Cookie。

## 怎么回滚

```bash
cp 历史版本/报错显示引导加强-1.4.9-20261209/cx_download.py.before     cx_download.py
cp 历史版本/报错显示引导加强-1.4.9-20261209/cx_download_gui.py.before cx_download_gui.py
pwsh -NoProfile -File build.ps1 -Python C:\Python314\python.exe -NoNetwork
```

## 怎么验的

- `Temp/probe_r2.py`：纯函数 + 三种登录态行 + 「只有一份半死票被拒」+「手贴死/Firefox 活」
  + 换号弹窗文案 + 两条收尾文案，全部断言通过（**不联网**，接口用桩）。
- `Temp/measure_r2b.py`：九种组合把窗口挪到屏幕外（`geometry("+-32000+-32000")`）
  量 `winfo_reqwidth()`，最宽 605px < 可用 693px。**不截屏、不置顶**（用户当时在用电脑）。
- `pwsh build.ps1` → `SELFTEST PASS`，exe 15:20:19 / 15,606,504 B，
  已同步到桌面的分发目录，sha256 前缀 `fe1380d2c5b3ddd4` 两端 MATCH。
