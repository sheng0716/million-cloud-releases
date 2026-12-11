# Release notes · 版本说明

Every Million Cloud test build, newest first. The latest APK is on the
[Releases page](https://github.com/sheng0716/million-cloud-releases/releases/latest).

Million Cloud 每个测试版本的更新内容，最新的在最上面。最新的 APK 在
[Releases 页面](https://github.com/sheng0716/million-cloud-releases/releases/latest)下载。

## v1.4.1 (2026-12-11)

### English

Installs over v1.4.0, so you don't need to uninstall first.

**Changed**
- **One phone or tablet per account**: signing in on another device signs the first one out. The first device
  then shows "Signed in on another device" on its login screen. Logging in there again signs the other device out.
- **Signing in on the app no longer signs you out of the website.** The website and the app each keep their own
  sign-in.

### 中文

可以直接覆盖安装在 v1.4.0 上，不用先卸载。

**改动**
- **一个账号只能在一台手机或平板上登录**：在另一台设备登录后，原来那台会被登出，登录页上会显示
  "Signed in on another device" 说明原因。在原来那台重新登录，另一台就会被登出。
- **在 App 登录不会再把网页版登出。** 网页版和 App 各自保持登录。

## v1.4.0 (2026-12-03)

### English

Installs over v1.3.0, so you don't need to uninstall first.

**New**
- **The app tells you about new versions** (Android): when a newer test build is out, the app says so when you
  open it or come back to it, with a Download button. Tap Later to skip it; you can still get it from the menu
  (⋮) at the top right, under "Update to …". You won't need to be told about new versions by hand any more.

### 中文

可以直接覆盖安装在 v1.3.0 上，不用先卸载。

**新功能**
- **App 会提醒你有新版本**（Android）：有新的测试版时，打开 App 或切回 App 就会提示，点 Download 下载。点 Later 可以先不
  更新，之后也可以在右上角菜单（⋮）里点 "Update to …" 下载。以后有新版本不用再等人通知了。

## v1.3.0 (2026-12-02)

### English

Installs over v1.2.0, so you don't need to uninstall first.

**New**
- **Sales by agent**: an Overview / By agent switch at the top of the Sales tab lists each agent's net sales for
  the period and what their customers owe today. The agents, plus "No agent" for invoices without one, add up to
  net sales. Tap an agent for their own page: sales, receivable, monthly and daily sales, and their customers.
  The switch appears only for companies that put agents on their invoices, and only for roles allowed to see
  agent sales. **It will appear once our server is updated, with no new app version needed.**
- **One day at a time** in By agent: tap the period at the top and choose Month, Year to date or Day. For a day,
  the list shows each agent's sales on that day. A single day shows no change on last year.
- **Daily Sales on an agent's page**: the same calendar as on the Overview, for that agent only. The days add up
  to the agent's month.

**Fixed**
- After the app had been left for a while, the company list could show a server error until you tapped Try
  again. It now reconnects by itself.

### 中文

可以直接覆盖安装在 v1.2.0 上，不用先卸载。

**新功能**
- **按 agent 查看销售**：Sales tab 顶部新增 Overview / By agent 切换，列出每个 agent 在所选期间的净销售额，以及他们的
  客户今天还欠多少。各 agent 加上 "No agent"（没有指定 agent 的发票）等于净销售额。点一个 agent 进入他的页面：销售额、
  应收款、月度和每日销售，以及他的客户。只有在发票上设有 agent 的公司、并且角色有权限查看 agent 销售的用户才会看到这个
  切换。**服务器更新后就会出现，不需要再装新版本。**
- **By agent 可以按单日查看**：点顶部的期间，选择 Month、Year to date 或 Day。选某一天时，列表显示每个 agent 当天的销售。
  单日不显示与去年比较的增减。
- **agent 页面新增 Daily Sales**：和 Overview 一样的日历，只显示这个 agent 的销售。每天加起来等于这个 agent 的整月销售。

**修复**
- App 放置一段时间后，公司列表可能会显示服务器错误，要点 Try again 才恢复。现在会自动重新连接。

## v1.2.0 (2026-11-27)

### English

Installs over v1.1.0, so you don't need to uninstall first.

**New**
- **A new look** that matches the web: the Million Cloud red, new fonts, cards and buttons, and a login page like
  the web's. Overdue amounts now sit in their own tinted card and are always labelled. No figures changed.
- **Customize the Dashboard**: the new button at the top of the Dashboard tab lets you hide cards you don't need
  and drag the rest into the order you like. Net position and the overdue strip always stay at the top. Reset
  asks before it discards your layout.
- **Switch company by tapping its name** at the top of the screen.
- **Report table headers stay in view** while you scroll, so you always know which column a figure belongs to.
- **The company list** now names each company as the web's Company List does, and shows its company ID.
- Signing out is instant, and screens fade into each other.

**Fixed**
- Customer and Supplier Aging: an advance payment or unapplied credit now shows in its aging bucket, so the
  buckets add up to the total. Empty buckets show a dash instead of 0.00.
- The shared aging PDF no longer prints the Total column twice.
- The month picker on the Sales tab now fits on tablets and in landscape.
- Dragging a Dashboard card no longer lets it slip outside the list.

### 中文

可以直接覆盖安装在 v1.1.0 上，不用先卸载。

**新功能**
- **全新外观**，和网页版一致：Million Cloud 红色、新字体、新的卡片和按钮，登录页面也和网页版一样。逾期金额现在放在单独的
  浅色卡片里，并且一定会标明。所有数字都没有改变。
- **自定义 Dashboard**：Dashboard tab 顶部新增的按钮可以隐藏不需要的卡片，并拖动其余卡片调整顺序。净头寸（Net Position）
  和逾期提示条始终固定在最上面。重置之前会先确认，避免误删你的布局。
- **点屏幕顶部的公司名就能切换公司**。
- **报表的表头在滚动时会固定在顶部**，随时知道每个数字属于哪一栏。
- **公司列表**现在按网页版 Company List 的方式显示公司名称，并显示公司 ID。
- 登出会立即完成，画面之间改为淡入淡出切换。

**修复**
- Customer Aging 和 Supplier Aging：预付款和未核销的贷项现在会显示在对应的账龄栏里，各栏加起来等于总额。空的账龄栏显示
  横线，不再显示 0.00。
- 分享的账龄 PDF 不会再把 Total 栏印两次。
- Sales tab 的月份选择器在平板和横屏时不会再超出范围。
- 拖动 Dashboard 卡片时不会再拖出列表之外。

## v1.1.0 (2026-11-18)

### English

Installs over v1.0.0, so you don't need to uninstall first.

**New**
- **Sales tab**: net sales compared with last year, a monthly chart, a daily calendar, and top customers and top
  products, each with its change on last year. It only appears if your role can see sales reports.
- **Dashboard**:
  - A new layout that starts with your net position, and says what it's made of.
  - Receivable and payable, split into overdue and not yet due.
  - Receivable aging.
  - What falls due in the next 30 days.
- **Stay signed in**: you stay signed in until you sign out or change your password. In v1.0.0 you were signed
  out every 24 hours.
- **Expired subscriptions**: a company whose subscription has ended shows as expired in the company list. If it
  ends while you're using it, the app tells you and goes back to the list.
- A "Forgot password" link on the login screen, and a link to the privacy policy.

**Fixed**
- Receivable aging bars now draw at their real height.
- A company that refused a report can be tried again without restarting the app.
- Failed requests are no longer retried in the background.

### 中文

可以直接覆盖安装在 v1.0.0 上，不用先卸载。

**新功能**
- **Sales tab**：净销售额与去年对比、每月图表、每日日历，以及销售额最高的客户和产品，每一项都显示与去年相比的变化。
  只有你的角色有销售报表权限时才会出现。
- **Dashboard**：
  - 新的布局，最上面是净头寸（Net Position），并说明它由哪些部分组成。
  - 应收和应付，分成已逾期和未到期。
  - 应收账龄。
  - 未来 30 天内到期的款项。
- **保持登录**：除非你自己登出或修改密码，否则会一直保持登录。v1.0.0 每 24 小时就会被登出一次。
- **订阅到期**：订阅已到期的公司会在公司列表中显示为已到期。如果正在使用时订阅到期，app 会提示你并回到公司列表。
- 登录页面新增「Forgot password」（忘记密码）链接和隐私政策链接。

**修复**
- 应收账龄的柱状图现在会按实际高度显示。
- 某个公司的报表被拒绝后，可以直接重试，不用重启 app。
- 请求失败后不会再在后台自动重试。

## v1.0.0 (2026-09-21)

### English

The first test build. This version can no longer be downloaded; install v1.1.0 instead.

- Sign in with your Million Cloud account, choose a company, and switch between companies without signing in
  again.
- Six reports: Profit & Loss, Balance Sheet, Trial Balance, Cash Flow, Customer Aging and Supplier Aging. You
  only see the reports your role can open, and you can share any of them as a PDF.
- Dashboard tab with Cash & Bank, overdue payments, and income vs expenses.
- Pull down on any report to refresh it.

### 中文

第一个测试版本。这个版本已经不能下载了，请安装 v1.1.0。

- 用 Million Cloud 账号登录，选择公司，切换公司时不用重新登录。
- 六个报表：损益表（Profit & Loss）、资产负债表（Balance Sheet）、试算表（Trial Balance）、现金流量表（Cash Flow）、
  客户账龄（Customer Aging）和供应商账龄（Supplier Aging）。只会显示你的角色有权限查看的报表，每个报表都可以导出成
  PDF 分享。
- Dashboard tab：现金与银行（Cash & Bank）、逾期款项、收入与支出。
- 在任何报表上往下拉就可以刷新。
