# Logging Hygiene for Small Platforms: What to Record, What to Keep Out, and How Long to Keep It
## 小平台的日志卫生：记什么、什么不进日志、留多久

> **TL;DR:** Useful logs answer three questions after something goes wrong: who did what, when, and with what result. A small platform gets there by recording a short, agreed list of events, giving every entry the same core fields, and keeping sensitive data out of the log entirely. Retention stays short and written down, access to logs follows the same role rules as the rest of the system, and a brief weekly review turns stored lines into actual oversight.

## Logs earn their keep on the bad days

Most days, nobody reads the logs. They matter on the day a payment record looks wrong, a customer reports a change they never made, or a service fails at 2 a.m. and the team needs to reconstruct the previous hour. At that moment, the log is either a clear timeline or a pile of noise, and the difference was decided months earlier by what the team chose to record. Logging hygiene is that set of choices, written down and reviewed like any other operating rule.

## Record events that change state or prove identity

A practical starting list covers events that change data, move money, alter access, or confirm who acted. The list stays short on purpose, because a log that records everything records too much to search.

| Event group | Examples to record |
|---|---|
| Sign-in and access | Successful and failed sign-ins, password resets, role changes, account disabling |
| Money movement | Payment created, payment confirmed, refund issued, payout account changed |
| Record changes | Create, edit, and delete actions on orders, customers, and published content |
| Settings and configuration | Price changes, notification settings, integration keys added or removed |
| System health | Service start and stop, failed background jobs, backup completion or failure |
| Outbound actions | Email or message sent on a customer's behalf, file export started and finished |

Each group maps to a question the business will ask one day. Access events answer who could have acted. Record changes answer what actually changed. Health events answer whether the platform itself was working at the time.

## Keep secrets and personal data out of the log

A log entry should prove an event happened while carrying as little sensitive content as possible. Passwords, full payment card numbers, API keys, session tokens, and one-time codes belong in their proper stores, and a log line that repeats them turns a debugging aid into a second copy of the secret. The same caution applies to personal data. Record that a customer updated an address; keep the new address itself in the customer record, where access rules and retention already apply.

Two habits make this rule hold in practice:

- Log identifiers instead of content. An order ID, account ID, and action name usually reconstruct the event; the full request body rarely adds value and often adds risk.
- Scan before you ship. When a new feature adds logging, one reviewer reads sample entries and checks them against the keep-out list before the feature goes live.

Error messages deserve the same check. A stack trace that includes a database connection string or a customer's email address spreads that data to every place the log is stored, searched, or exported.

## Give every entry the same core fields

Consistent fields make logs searchable under pressure. Each entry needs five pieces of information, recorded the same way every time:

1. **Timestamp** in one agreed format and time zone, so events from different services line up in order.
2. **Actor**: the account or system process that acted, using its stable ID.
3. **Action**: a short, consistent verb and object, such as `order.refunded` or `role.changed`.
4. **Target**: the record affected, again by ID.
5. **Outcome**: success or failure, plus a plain reason code when it failed.

Free-text notes can sit alongside these fields. The fields themselves stay structured, because the 2 a.m. search is usually a filter on actor, target, or time window, and free text filters poorly.

## Decide retention before storage decides for you

Logs grow quietly. Without a written retention rule, a platform keeps everything forever, pays for storage it never reads, and holds personal data longer than its own privacy commitments suggest. A workable pattern:

- Keep operational and health logs for a short window, long enough to cover a typical incident investigation.
- Keep security and money-related audit entries longer, because disputes and reviews reach further back.
- Delete or archive on a schedule the system runs automatically, and log that deletion job itself.
- Write the periods down in the same document that lists what gets recorded, with an owner who reviews them yearly.

Exact periods depend on the business and its obligations. What matters is choosing them deliberately, testing that deletion happens, and adjusting after a real incident.

## Treat log access as a permission

Logs reveal who did what across the whole business, so reading them is itself a sensitive action. Our earlier article on [role-based access control](2026-11-26-role-based-access-control-small-business.md) sets out how to group permissions by job; log access fits that same matrix. Day-to-day support staff may need recent operational entries for their own area. Full audit history, export of log files, and changes to retention settings belong to a smaller group. The platform should also record who viewed or exported logs, because oversight that leaves no trace invites quiet misuse.

## A fifteen-minute weekly review

Stored logs only help if someone reads a sample regularly. A short weekly review catches broken logging early, while the fix is still cheap:

1. Pick three events from the list above and confirm each one appears, with all five core fields filled.
2. Search the week's entries for items on the keep-out list, such as tokens or full email addresses in message fields.
3. Check that the deletion or archive job ran, and note the oldest entry still stored.
4. Read failed sign-in and failed job entries for patterns worth acting on.
5. File one line in the operations notes: what was checked, what was found, what changed.

This review pairs well with the restore and access habits a small team already keeps. KINGAI follows this logging routine in the ongoing operations work behind [kingai.work](https://kingai.work), where log rules are set during setup and checked on a calendar. A small platform can adopt the same routine with the tools it already has: one event list, one keep-out list, one retention note, and fifteen minutes a week.

---

*Technical support by kingai.work*

---

# 小平台的日志卫生：记什么、什么不进日志、留多久

> **摘要**：有用的日志能在出事之后回答三个问题：谁做了什么、什么时候做的、结果如何。小平台的做法是列一份短而明确的事件清单来记录，每条日志带同一组核心字段，敏感数据一律不写进日志。保存期限要短且写成文字，日志的读取权限与系统其他部分共用同一套角色规则，再加每周一次的简短抽查，存下来的行才能变成真正的监督。

## 日志在出事那天才显出价值

平时没人翻日志。它要紧是在这种日子：一条收款记录对不上，客户说自己从没改过某项信息，或者服务在凌晨两点停了，团队要把停摆前一小时发生了什么拼回来。那一刻，日志要么是一条清楚的时间线，要么是一堆噪声。区别在几个月前就定下了，取决于团队当时选择记什么、又选择不记什么。日志卫生，说的就是这组选择，把它写下来，像其他运营规则一样定期复核。

## 记录改变状态、能证明身份的事件

起步清单可以只覆盖会改变数据、会动钱、会改权限、能确认行为人的事件。清单故意保持短，因为什么都记的日志，最后会多到没法查。

| 事件类别 | 建议记录的例子 |
|---|---|
| 登录与权限 | 登录成功与失败、重置密码、变更角色、停用账户 |
| 资金动作 | 创建收款、确认收款、发出退款、变更打款账户 |
| 记录变更 | 订单、客户与已发布内容的新建、编辑与删除 |
| 设置与配置 | 改价、通知设置、增删集成密钥 |
| 系统健康 | 服务启停、后台任务失败、备份完成或失败 |
| 对外动作 | 代客户发出邮件或消息、开始与完成文件导出 |

每一组都对应企业迟早会问的一个问题。权限类事件回答谁有可能做这件事，记录变更回答到底改了什么，健康类事件回答当时平台本身是否在正常工作。

## 密钥与个人数据不进日志

日志条目要证明一件事发生过，同时尽量少带敏感内容。密码、完整银行卡号、API 密钥、会话令牌、一次性验证码，各有各的存放位置；日志行把它们再抄一遍，排障工具就变成了密钥的第二份副本。个人数据同理。记下某位客户更新了地址就够了，新地址本体留在客户记录里，那里本来就有权限规则和保存期限管着。

让这条规则落地的习惯有两个：

- 记标识，不记内容。订单号、账户号加上动作名称，通常就能把事件拼回来；完整的请求正文很少增加价值，倒是经常增加风险。
- 上线前先抽查。新功能要加日志时，安排一位复核者读一遍样例条目，对照禁入清单检查，过了再上线。

报错信息也要过同一道检查。一段堆栈信息里如果带着数据库连接串或客户邮箱，这份数据就会跟着日志被存、被搜、被导出，散到每一个落点。

## 每条日志带同一组核心字段

字段一致，压力之下才查得动。每条日志需要五项信息，每次都用同一种方式记录：

1. **时间戳**：统一格式与时区，不同服务产生的事件才能排成一条线。
2. **行为人**：执行动作的账户或系统进程，用其稳定编号。
3. **动作**：简短且口径一致的动词加对象，例如 `order.refunded`、`role.changed`。
4. **对象**：受影响的记录，同样用编号。
5. **结果**：成功还是失败，失败时附一个简明的失败原因代码。

说明性文字可以附在这些字段旁边。字段本身保持结构化，因为凌晨两点的排查多半是按行为人、对象或时间段筛选，自由文本很难筛。

## 保存期限先定，别让存储替你做主

日志是悄悄长大的。没有写明的保存规则，小平台就会把一切留到永远，为从不翻看的存储付费，也把个人数据留得远超自己隐私承诺的期限。小团队可以参考这样一套安排：

- 运行与健康类日志留一个较短的窗口，够覆盖一次通常的事故排查即可。
- 安全与资金类的审计条目留得更久，因为争议与复核会追溯到更早。
- 删除或归档由系统按计划自动执行，这个删除任务本身也要记日志。
- 把期限写进记录清单所在的同一份文件，指定负责人，每年复核一次。

具体留多久，取决于业务与它承担的义务。要紧的纪律是主动选定期限、验证删除真的执行了、真出过一次事发现窗口太短或太长时再调整。

## 日志读取本身也是一种权限

日志能看到全公司谁做了什么，读它本身就是敏感动作。我们此前关于 [角色权限管理](2026-11-26-role-based-access-control-small-business.md) 的文章讲过如何按岗位归组权限，日志读取正好放进同一张矩阵。日常支持人员可能只需要看自己负责范围内的近期运行条目。完整的审计历史、日志文件导出、保存期限设置的变更，应归一个更小的群体。平台还要记录谁查看或导出过日志，因为没有痕迹的监督，容易被悄悄滥用。

## 每周十五分钟抽查

日志存下来，还得有人定期抽读才有用。每周一次简短抽查，能在日志损坏的早期发现问题，那时修起来还便宜：

1. 从上面的清单里挑三类事件，确认每类都出现，且五项核心字段齐全。
2. 在本周条目里搜一遍禁入清单上的东西，例如消息字段里出现令牌或完整邮箱。
3. 确认删除或归档任务跑过，并记下当前存着的最早一条是什么时候的。
4. 看登录失败与任务失败的条目，找值得处理的变化趋势。
5. 在运营笔记里留一行：查了什么、发现什么、改了什么。

这项抽查与小团队已有的恢复、权限习惯正好配套。KINGAI 在 [kingai.work](https://kingai.work) 背后的持续运营工作中就按这套日志例行动作执行，日志规则在搭建阶段定下，再按日历抽查。小平台用手头现有的工具就能照做：一份事件清单、一份禁入清单、一份期限说明，外加每周十五分钟。

---

*由 kingai.work 提供技术支持*
