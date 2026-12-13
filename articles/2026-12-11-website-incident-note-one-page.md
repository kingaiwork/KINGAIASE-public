# Website Incident Note: What to Write Down While a Problem Is Still Fresh
## 网站故障记录：问题还新鲜时，一页纸该记什么

> **TL;DR:** A website incident note fits on one page when it records the symptom, the time it was first seen, what was affected, what changed recently, and what restored service. Write the first lines during the incident, while error messages and times are still on screen. Separate observed facts from guesses about the cause. Close the note with one follow-up task, an owner, and a date, so the lesson turns into a check someone can repeat.

## Memory fades faster than the problem

Details that look obvious during an outage can be hard to reconstruct a week later. The exact wording of an error message matters when you search a provider's documentation. The minute a form stopped accepting submissions matters when you compare it with a deployment or a settings change. A short note preserves those details before chat threads scroll away and browser tabs close.

The note serves the next person who meets a similar symptom. It also helps a support provider, because a ticket with times and exact messages gives their team something concrete to look up. Keep the format small enough that a busy person will actually use it during a stressful hour.

## The fields worth keeping

One page is enough for most small-site incidents. The table below gives a starting set of fields. Leave a field blank and mark it unknown when the answer is unclear. An honest blank is more useful than a confident guess.

| Field | What to record | Example of useful detail |
|---|---|---|
| Symptom | What a visitor or staff member saw | The contact form returned a 500 error after submit |
| First seen | Date, time, and time zone | 2026-12-11 09:14 Pacific |
| Scope | Pages, accounts, or regions affected | Contact form only; the rest of the site loaded |
| Recent changes | Deployments, settings, renewals, new tools | Form recipient address changed the previous evening |
| Evidence | Error text, screenshots, log lines, ticket numbers | Screenshot saved with the full error message |
| Actions taken | Each fix attempted, in order, with times | Cache cleared at 09:31; no change |
| Restoration | What brought service back and when | Previous form settings restored at 09:47 |
| Follow-up | One task, its owner, and a date | Add a test submission to the weekly check by Friday |

Times deserve a time zone. Hosting dashboards, email headers, and a colleague in another city may each show a different clock, and a bare "9:14" can send a later reader to the wrong hour of logs.

## Facts first, causes second

Observed facts and explanations belong in separate lines. "The form failed after the recipient address changed" is a sequence you can verify. "The new address broke the form" is a conclusion that still needs a test. Writing both, labeled as such, lets the next reader trust the timeline while treating the cause as a working idea.

This separation also keeps the note fair to people. Incidents often involve a setting that looked harmless, a provider change nobody announced clearly, or a step missing from a handover. A note that records actions and times, rather than blame, is easier for a team to read and reuse. Our earlier piece on [logging hygiene for small platforms](2026-11-27-operations-logging-hygiene-small-platforms.md) covers which records to keep and which details should stay out of logs, and the same caution applies here: leave passwords, tokens, and customer personal data out of the note.

## Write during the incident, tidy afterwards

The first draft can be rough. Paste the error message, note the time, and add one line for each action as you take it. If two people are working on the problem, let one person keep the note while the other changes settings, so the record stays in one place.

After service returns, spend a few minutes tidying. Fill in the scope, check whether any customer messages were lost or delayed, and record how you verified recovery. Verification should use the path a visitor uses. For a form, send a clearly marked test submission and confirm it arrives. For a login problem, sign in with a test account. A green status page alone tells you little about your own pages.

## Turn the note into one repeatable check

A note earns its keep when it changes a routine. Pick the smallest follow-up that would have caught the problem earlier or shortened it. That might be a weekly test submission, a calendar reminder before a certificate renewal, or a line added to a deployment checklist. Give the task an owner and a date. A list of five vague improvements tends to sit untouched, while one named task has a chance of being done.

Keep the notes in one folder with dates in the file names. After a few months, the folder shows patterns a single incident hides, such as forms failing after settings changes or problems clustering around renewals. Review the folder when you plan maintenance, and retire checks that no longer match how the site works.

Teams that want help setting up steady operations routines for a business site can see how KINGAI approaches that work at [kingai.work](https://kingai.work).

An incident note will not prevent the next problem. It can shorten the next diagnosis, because the person on duty starts from recorded times and tested actions instead of memory. One page, written while the details are fresh, is a reasonable price for that head start.

*Technical support by kingai.work*

---

# 网站故障记录：问题还新鲜时，一页纸该记什么

> **摘要：** 网站故障记录一页纸就够用，前提是记清症状、首次发现的时间、受影响的范围、近期改动，以及最后靠什么恢复。开头几行要在故障进行中就写，趁报错信息和时间还留在屏幕上。亲眼看到的事实与对原因的猜测要分开写。结尾落一项后续任务，写明负责人和日期，让这次教训变成一个可以重复执行的检查动作。

## 记忆退得比故障快

故障当时看似一目了然的细节，过一周可能就拼不回来了。报错信息的原文，在你去查服务商文档时很关键。表单停止接收提交的具体时刻，在你拿它和某次部署或设置改动对照时同样关键。一份简短记录，能在聊天记录被刷走、浏览器标签页被关掉之前，把这些细节留下来。

这份记录是写给下一次遇到类似症状的人看的。它对服务商的支持团队也有用，因为一张带时间和报错原文的工单，能让对方有具体的东西可查。格式要小到忙碌的人在紧张的一小时里也愿意用。

## 值得保留的字段

多数小站故障，一页纸足够。下表是一组可以起步的字段。答案不清楚时，把那一栏留空并标明未知。诚实的空白，比自信的猜测有用。

| 字段 | 记什么 | 有用细节的例子 |
|---|---|---|
| 症状 | 访客或同事实际看到的现象 | 联系表单提交后返回 500 错误 |
| 首次发现 | 日期、时间与时区 | 2026-12-11 09:14 太平洋时间 |
| 范围 | 受影响的页面、账号或地区 | 只有联系表单；站内其他页面正常打开 |
| 近期改动 | 部署、设置、续费、新工具 | 前一晚改过表单的收件地址 |
| 证据 | 报错原文、截图、日志行、工单号 | 已保存含完整报错信息的截图 |
| 已采取动作 | 每一次尝试的修复，按顺序带时间 | 09:31 清过缓存；没有变化 |
| 恢复 | 靠什么恢复、什么时间恢复 | 09:47 恢复表单原设置后正常 |
| 后续 | 一项任务、负责人与日期 | 周五前把测试提交加入每周检查 |

时间值得带上时区。托管后台、邮件头、另一座城市的同事，各自看到的时钟可能不同；一个光秃秃的「9:14」，可能把后来的读者带到日志的错误时段里。

## 先事实，后原因

观察到的事实和解释，应当分行写。「收件地址改动之后表单失效」是你能核实的先后顺序。「新地址把表单弄坏了」是一个还需要验证的结论。两者都写，并标清各自是什么，后来的读者就能信任时间线，同时把原因当作一个工作假设。

这样分开写，对人也更公道。故障常常牵涉一个看似无害的设置、一次服务商没有讲清的变动，或者交接里漏掉的一步。一份只记动作和时间、不追责的记录，团队更容易读下去，也更容易复用。我们早先关于 [小平台的日志卫生](2026-11-27-operations-logging-hygiene-small-platforms.md) 的文章，讲了哪些记录该留、哪些细节不该进日志；同样的谨慎也适用于这里：密码、令牌和客户个人数据不要写进记录。

## 故障中先写，事后再整理

第一稿粗糙一点没关系。把报错信息贴进来，记下时间，每做一个动作加一行。如果两个人一起处理问题，让一个人记记录、另一个人改设置，记录就能留在同一处。

服务恢复之后，花几分钟整理。补齐影响范围，确认有没有客户留言丢失或延迟，并记下你是怎样验证恢复的。验证要走访客走的那条路。表单出问题，就发一条标明是测试的提交，并确认它真的到达。登录出问题，就用测试账号登录一次。单看状态页是绿色的，对你自己的页面说明不了多少。

## 把记录变成一个可重复的检查

一份记录的价值，在于它改变了某个例行动作。挑一项最小的后续任务，要能让问题下次更早被发现，或者持续时间更短。它可能是一次每周测试提交、一个证书续费前的日历提醒，或者部署清单上新加的一行。给任务指定负责人和日期。五条含糊的改进意见往往一直放着没人动，一项有名有姓的任务才有机会被做完。

把记录放在同一个文件夹里，文件名带日期。几个月之后，这个文件夹能显出单次故障看不到的规律，比如表单总在设置改动后出问题，或者麻烦集中在续费前后。规划维护时翻一翻这个文件夹，把已经不符合网站现状的检查退役。

想找人协助为企业网站建立稳定的运营例行动作的团队，可以在 [kingai.work](https://kingai.work) 了解 KINGAI 的做法。

故障记录挡不住下一次问题。它能缩短下一次排查，因为值班的人是从记下来的时间和试过的动作出发，而不是从记忆出发。趁细节还新鲜写下的一页纸，换这个先手，代价合理。

*由 kingai.work 提供技术支持*
