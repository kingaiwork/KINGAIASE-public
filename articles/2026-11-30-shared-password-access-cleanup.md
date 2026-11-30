# Retire the Shared Password: A One-Week Access Cleanup for Small Teams
## 告别共用密码：小团队用一周完成访问权限清理

> **TL;DR:** Shared passwords hide who did what, survive staff changes, and spread by chat and sticky notes. A small team can retire them in one week with a simple sequence: list every shared login, assign each account a named owner, move people to individual accounts or a password manager, rotate any secret that was shared, and close the accounts nobody can justify. The week ends with a short register that shows each remaining account, its owner, and its next review date.

## Shared passwords fail in quiet ways

A shared password creates three practical problems. Accountability disappears, because an audit log shows the account name and gives no clue about the person behind it. Changes in the team leave access behind, because a departing colleague keeps knowledge that the team cannot revoke for one person alone. Distribution spreads on its own, because a password passed around in chat threads and notes tends to reach inboxes and screenshots that nobody tracks.

Most shared passwords started as a shortcut. A vendor tool allowed one login, a social account predated the team, or two people needed access on the same afternoon. The shortcut solves the day and stays for years. Cleaning it up takes a bounded project with an owner, a list, and a deadline, and a single week is enough for the first full pass in a small team.

## Day one and two: build the list

Start with discovery, because an account nobody lists keeps its shared password. The cleanup lead walks through the places where shared logins usually live:

- Billing and banking portals, domain registrars, and hosting dashboards
- Social media accounts and advertising platforms
- Vendor tools bought on a company card over the years
- Shared mailboxes, cloud storage, and the company website admin
- Wi-Fi, printers, and other office devices with default or shared codes

For each account, record four fields in a register: service name, current login method, who uses it, and a named owner who answers for it. Owners matter more than the tool. An account with an owner gets reviewed and rotated; an account with a vague team label drifts. The register can live in a spreadsheet at this stage, as long as one person maintains it and the team treats it as the current record.

## Day three: give every person their own way in

Individual access replaces sharing in most modern tools. Many business services support multiple users, role-based permissions, or delegated access through a main account. Where a service offers seats, add each person by name and set the least access each role needs. Our earlier guide to [role-based access control for small business systems](2026-11-26-role-based-access-control-small-business.md) covers how to scope those roles before adding features on top.

A password manager handles the cases that remain. Some services still offer a single login, and a team password manager stores that credential in a shared vault with per-person access, an activity log, and revocation when someone leaves. The password itself stays hidden from daily view, which stops casual copying into chats and notes. Multi-factor authentication belongs on the manager itself and on every account that supports it, with recovery codes stored in the vault rather than in a desk drawer.

## Day four: rotate everything that was shared

A shared secret that stays unchanged keeps working for everyone who ever saw it. Once individual access or the vault is in place, rotate each previously shared password and each office device code. Rotation follows a simple order:

1. The owner signs in and sets a new, unique password, generated and stored in the vault.
2. Sessions on other devices are signed out where the service offers that option.
3. Recovery email and multi-factor settings are checked and pointed at accounts the business controls.
4. The register entry is updated with the rotation date and the next review date.

Vendor accounts deserve a close look during rotation. Trials and tools bought for a project often keep billing details and broad access long after the project ends. Closing an account the team no longer uses removes the risk entirely, and assigning a little-used account a named owner and a review date keeps the rest visible.

## Day five: close, confirm, and write the rule

The last day turns a cleanup into a standing habit. The lead confirms each register entry against reality: the owner can sign in, the old password fails, and multi-factor prompts appear where expected. Accounts with no owner and no clear purpose are closed or suspended pending a decision, with the closure noted in the register.

Finish by writing the rule the team will follow from now on, in one short paragraph the whole team can find:

| Situation | Standing rule |
|---|---|
| A new tool joins the stack | Create named accounts for each user from day one |
| A tool offers only one login | Store it in the team vault; the owner rotates it quarterly |
| Someone leaves the team | Disable their accounts and rotate any vault items they could view |
| A device code is shared in the office | Rotate it on staff changes and record the date in the register |
| A vendor account goes unused for a quarter | Owner reviews it for closure at the next quarterly check |

Teams reviewing access as part of wider website and systems upkeep can see related practices at [kingai.work](https://kingai.work), which covers access governance within its business systems work.

## Keep the register alive with a quarterly pass

Access drifts back when nobody revisits it. A quarterly review of the register typically takes under an hour for a small team: confirm owners, check for staff changes, rotate vault-held credentials on schedule, and close what the quarter made obsolete. Each pass gets shorter, because the list starts complete and changes arrive in small batches.

Retiring shared passwords improves daily work as well as security. People sign in as themselves, recovery stops depending on one colleague's memory, and a departure becomes a short checklist instead of an anxious search. One focused week sets the baseline, and the quarterly pass keeps it true.

*By KINGAIWORK LLC · Technical support by kingai.work*

---

# 告别共用密码：小团队用一周完成访问权限清理

> **摘要：** 共用密码让操作无法追溯到人，员工变动后权限收不回来，还会顺着聊天记录和便签越传越散。小团队用一周就能完成第一轮清理：先列出全部共用登录，给每个账户指定具名负责人，再把成员迁到个人账户或密码管理器，轮换所有曾经共用的口令，最后关掉说不清用途的账户。一周结束时留下一张简短台账，写明每个保留账户的负责人和下次复查日期。

## 共用密码的问题出在日常细节里

共用密码带来三个实际问题。一是责任无法落实，审计日志只显示账户名，看不出背后操作的人是谁。二是人员变动后权限残留，离职同事记住的口令无法只对他一个人收回。三是传播失控，在聊天和便签里传来传去的密码，会进入没人登记的收件箱和截图。

多数共用密码起初都是权宜之计。某个供应商工具只给一个登录，某个社交账号比团队成立还早，或者某天下午两个人急需同时访问。权宜之计解决了当天的问题，却留了好几年。清理它需要一个有负责人、有清单、有截止日期的短项目，对小团队来说，一周足够完成第一轮全面梳理。

## 第一天到第二天：先把清单建起来

从盘点开始，因为没被列出的账户会一直保留共用密码。清理负责人按共用登录常见的存放位置逐项排查：

- 账单与银行门户、域名注册商、主机管理后台
- 社交媒体账号与广告投放平台
- 历年用公司卡购买的各类供应商工具
- 共享邮箱、云存储和公司网站后台
- 办公室 Wi-Fi、打印机等使用默认或共用口令的设备

每个账户在台账里记四项：服务名称、当前登录方式、使用者、具名负责人。负责人比工具更重要。有负责人的账户会被复查和轮换，只写团队名称的账户会慢慢失管。这一阶段台账用电子表格即可，关键是由一个人维护、全队以它为准。

## 第三天：让每个人用自己的方式登录

多数现代工具可以用个人访问取代共用。许多企业服务支持多用户、角色权限或通过主账户授权访问。服务提供席位时，按姓名逐个添加成员，并按岗位设置够用即可的权限。本系列早先的[小企业系统角色权限管理](2026-11-26-role-based-access-control-small-business.md)一篇，详细讲了如何在加功能之前先划定这些角色的范围。

剩下的情况交给密码管理器处理。有些服务仍然只提供单一登录，团队密码管理器可以把这类凭据存入共享保险库，按人授权，留操作记录，人员离职时可单独撤销。密码本身在日常使用中不可见，也就减少了随手复制到聊天和便签的情况。密码管理器本身以及所有支持的账户都应开启多因素认证，恢复代码存入保险库，不放在抽屉等随手可及之处。

## 第四天：轮换所有曾经共用的口令

曾经共用过的口令只要不变，对见过它的每个人就一直有效。个人访问或保险库就位后，逐个轮换此前共用的密码和办公室设备口令。轮换按固定顺序进行：

1. 负责人登录后设置新的唯一密码，由密码管理器生成并存入保险库。
2. 服务支持时，退出其他设备上的已有会话。
3. 检查恢复邮箱和多因素认证设置，确认指向企业自己控制的账户。
4. 在台账中更新该账户的轮换日期和下次复查日期。

轮换时要特别留意供应商账户。为某个项目开通的试用和工具，项目结束后往往还留着付款信息和较宽的访问权限。团队已不再使用的账户直接关闭，风险随之消失；使用较少的账户指定负责人并写明复查日期，其余部分保持可见可管。

## 第五天：关闭、确认，并把规则写下来

最后一天把一次清理变成长期习惯。负责人把台账逐项与实际情况核对：负责人能正常登录，旧密码已失效，该出现的多因素认证提示正常出现。没有负责人、用途也说不清的账户，先关闭或暂停并等待决定，处理结果记入台账。

收尾时，把团队今后遵循的规则写成一小段文字，放在全队都能找到的地方：

| 情形 | 固定规则 |
|---|---|
| 新工具进入在用清单 | 从第一天起为每位使用者建具名账户 |
| 工具只提供单一登录 | 存入团队保险库，由负责人每季度轮换 |
| 有成员离职 | 停用其个人账户，并轮换其曾可查看的保险库条目 |
| 办公室设备口令共用 | 人员变动时轮换，并把日期记入台账 |
| 供应商账户一个季度无人使用 | 负责人在下次季度检查时评估关闭 |

把访问治理放在网站与系统持续维护中一并考虑的团队，可以在 [kingai.work](https://kingai.work) 了解其业务系统工作中关于权限治理的做法。

## 每季度复查一次，让台账保持真实

没人复查，权限就会慢慢漂移回去。小团队每季度复查一次台账，通常不到一小时：确认负责人、核对人员变动、按计划轮换保险库中的凭据、关掉本季度已经不用的账户。清单从一开始就是完整的，后续变化都是小批量进入，复查会一次比一次快。

告别共用密码，改善的不只是安全。成员以自己的身份登录，账户恢复不再依赖某位同事的记忆，人员离职也变成一张短清单，而不是一场紧张的排查。一周的集中清理定下基线，季度复查让它长期成立。

*KINGAIWORK LLC 出品 · 由 kingai.work 提供技术支持*
