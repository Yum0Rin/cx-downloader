# 登录态误报修复（并入 1.4.9）— 2026-12-08

## 为什么改

群里有 macOS 用户反馈：点「扫描全部课程」弹出「账号里没读到课程，检查登录态后再试」，
界面上登录态写着「本机 Firefox（3 条 chaoxing cookie）」。本机用同样的 cookie 复现，
抓到的原始返回是：

```
https://mooc1-api.chaoxing.com/mycourse/backclazzdata?view=json&rss=1
{"result":0,"msg":"请重新登录","status":false,"errorMsg":"请重新登录"}
```

这是**合法 JSON**，`fetch_course_list()` 拿不到 `channelList` 就返回空列表，
GUI 把空列表一律解释成「这个账号没有课」。也就是说：**登录失效被报成了没课**，
用户会去怀疑老师没建课、或者工具坏了，而真正要做的是重新拿登录态。

顺带查出第二个问题：登录票据 `JSESSIONID` 常常只在 Firefox 内存里、不写磁盘，
所以「读磁盘 cookie」天生容易缺它。为这种情况准备的「让 Firefox 开启实时读取」
（重启 Firefox 带 `--marionette`）按钮，代码里写了 `and sys.platform.startswith("win")`，
macOS / Linux 根本看不到这个按钮 —— 最需要它的人反而用不上。

## 改了啥

1. `cx_download.py: fetch_course_list()`
   解析完 JSON 后加一条判断：`status` 为 `false` 且没有 `channelList` → 抛 `LoginRequired`。
   只在这一组条件下抛，正常返回课程时行为完全不变。
2. `cx_download_gui.py: _find_firefox_exe()`
   按平台列候选路径：Windows（Program Files 两处）、macOS（`/Applications` 与
   `~/Applications` 下的 `Firefox.app/Contents/MacOS/firefox`）、
   Linux（`/usr/lib/firefox`、`/usr/bin`、`/snap/bin`、`/usr/local/bin`）。
3. `cx_download_gui.py: _restart_firefox_for_live()`
   关浏览器改成按平台走（Windows `taskkill`，其余 `pkill -x firefox`）；
   找不到程序时的提示不再写死 `firefox.exe`。
4. `cx_download_gui.py: 换号弹窗`
   去掉 `sys.platform.startswith("win")` 这道门槛，三平台都给「开启实时读取」按钮。
5. `cx_download.py: fetch_account_name()`
   实测发现 `accountManage` 在**未登录**时也返回 200 和完整模板，只是
   `<span id="messageName" value="">` 全空。旧代码把它当成「取不到名字」，
   于是界面挂着绿色的「登录态：本机 Firefox（3 条 chaoxing cookie）」，
   用户完全看不出问题。现在识别出这种空模板并抛 `LoginRequired`。
   （`firefox_accounts()` 里那个调用本来就 `except Exception` 吞掉，不受影响。）
6. `cx_download_gui.py: 登录态标签 / 日志`
   `_fetch_account_name_async` 记下「服务器明确说没登录」这个状态，
   `_update_auth_label` 在失效时追加「—— 已失效，需重新登录」并改用警示色；
   `_run_list_courses` 的失败分支把服务器原话写进日志
   （`课程列表接口：请重新登录`），并提示这一步需要含 `JSESSIONID` 的完整登录态；
   `need_login` 那句「服务器返回的是登录页」改成「服务器不认这份登录态」——
   课程列表这条路径拿到的并不是登录页，原话不准。

调用方只有一处（GUI 的 `_run_list_courses`），它本来就有 `LoginRequired` 分支，
所以第 1 条改完，界面上立刻变成：日志写明服务器原话 + 弹出登录引导。

## 前后对比

| 场景 | 改前 | 改后 |
| --- | --- | --- |
| cookie 缺失/过期，点「扫描全部课程」 | 弹窗「账号里没读到课程，检查登录态后再试」 | 日志「登录态失效」+ 弹出「需要学习通的登录态」引导 |
| 账号真的没有课（接口正常返回空列表） | 弹窗「账号里没读到课程」 | 不变，仍然弹窗「账号里没读到课程」 |
| macOS / Linux 换号弹窗 | 没有「开启实时读取」按钮 | 有，点了会按平台重启 Firefox |

## 口径影响

- 「没有课程」这个提示重新变成**只表示真的没课**，不再兼作登录失败的兜底。
- 判空的条件是 `status is False 且 channelList 为空`，两者同时成立才抛；
  接口哪天换成不带 `status` 字段的形状，行为退回改前（返回空列表、弹「没课」），
  不会误伤正常路径。

## 怎么回滚

同目录 `cx_download.py.before` / `cx_download_gui.py.before` 是改动前的整份文件，
直接覆盖回去即可；本次改动没有动配置文件格式，回滚不需要清 `~/.cx_download_gui.json`。
