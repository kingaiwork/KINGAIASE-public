# Domain and Certificate Renewal Calendar: Keeping Renewal Dates Current With Simple Checks
## 域名与证书续期日历：用简单检查让到期日保持更新

> **TL;DR:** A renewal calendar works when each domain, certificate, and related service has a named owner, a confirmed expiry date, and a reminder set well before that date. Record where the date was verified, because reminder emails and invoices can carry different dates. After a renewal, read the new expiry date back from the provider or the live service before closing the task. Review the calendar monthly so transfers, new services, and changed payment methods enter the same routine.

## Put every expiry date in one calendar

One calendar gives a small team a single place to see what needs attention in the coming months. Start with registered domains, TLS certificates that are renewed manually, hosting and DNS services, business email, and software subscriptions that support the website. Add services that renew automatically as well. Automatic renewal still depends on a current payment method, an active account, and settings that have not changed since the service was set up.

Each entry needs more than a date. Record the service name, the account or provider where it is managed, the person responsible, the expiry date, and the date when work should begin. A calendar event titled "domain renewal" leaves too much to memory. "Renew example.com at the registrar; owner: operations lead; expiry March 20, 2027" tells the next person what the task covers and when the service actually ends.

Keep login details out of the calendar. Point to the password manager or account register by name instead.

## Confirm dates at the source

The provider account is the first place to confirm an expiry date. For a domain, check the registrar account and compare the result with the public registration record when the dates look inconsistent. For a TLS certificate, check the certificate served by the live website as well as the hosting or certificate account. The live certificate shows what visitors receive today, while the account shows how the next renewal is configured.

Invoices and reminder emails are useful prompts, and they can also reflect an earlier term or a billing cycle that differs from the service term. When a reminder disagrees with the account, resolve the difference before changing the calendar. Note the source and verification date in the entry, such as "registrar account, checked December 14, 2026." That short note saves the next reviewer from repeating the same search.

This habit pairs well with the broader [vendor account register](2026-12-02-vendor-account-register-trials-renewals.md) described in an earlier article. The register records accounts and access; the calendar turns the dates in that register into timed work.

## Set the reminder by the work involved

Reminder timing should reflect how long a renewal can reasonably take. A domain with automatic renewal and a current payment method may need a check a few weeks ahead. A service that requires approval, a purchase order, or a manual certificate installation needs more room. Transfers also need lead time, because the losing and gaining providers may each require confirmation steps.

The table below offers starting points that a team can adjust to its own approval process:

| Item | Confirm the date at | Start checking | Evidence after renewal |
|---|---|---|---|
| Domain | Registrar account | 45 days before expiry | New expiry date in the registrar account |
| Manual TLS certificate | Live site and certificate account | 30 days before expiry | Live site serves the new certificate |
| Automatic TLS certificate | Hosting account and live site | 21 days before expiry | Renewal status and live expiry date |
| Hosting or DNS service | Provider account | 30 days before expiry | New service term in the account |
| Business email | Email provider account | 30 days before expiry | Active mailboxes and new term date |
| Website software subscription | Vendor account | 30 days before expiry | License or subscription shows the new term |

These intervals are planning defaults. Start earlier when finance approval is required.

## Check the details around the date

A correct date can still sit beside an outdated account. During each renewal check, confirm that the account contact email reaches a monitored mailbox, the payment method is current, and the responsible person can still sign in with the required verification step. For domains, also review the registrant contact details and the transfer lock setting. For certificates, confirm that the names covered still match the hostnames the business uses in public.

Other changes affect renewals too. A new subdomain may need certificate coverage, and a staff departure may leave reminders going to a mailbox nobody reads. Add a calendar review to those change procedures.

## Close the task with a read-back

Payment confirmation alone does not finish a renewal. After renewing, return to the source and read the new term back. For a domain, confirm the later expiry date in the registrar account. For a certificate, open the live site and confirm that visitors receive a certificate with the expected dates and hostnames. For hosting, email, or software, confirm that the account shows the new term and the service remains active.

Then update the calendar in the same sitting. Replace the old expiry date, set the next reminder, and record the verification source and date. If the provider shows a pending state, leave the task open with a follow-up date. A pending renewal deserves a visible next check, especially when the old expiry date is close.

Teams that want help setting up this kind of operating routine can review the service scope at [kingai.work](https://kingai.work). A team running it internally can begin with its domains and certificates, then add the remaining website services during the first monthly review.

## Review the calendar every month

A monthly review keeps small changes from accumulating. Look ahead at the next ninety days, confirm owners for upcoming items, and add any service purchased or transferred since the previous review. Remove entries only after confirming that the service has ended and the business no longer depends on it. Keep a short note when an entry is removed, so a later reviewer can tell a deliberate retirement from a missing record.

The calendar earns its keep through this steady attention. Dates confirmed at the source, reminders matched to the work, and a read-back after every renewal turn an easy-to-miss deadline into ordinary operations.

*By KINGAIWORK LLC · Technical support by kingai.work*

---

# 域名与证书续期日历：用简单检查让到期日保持更新

> **摘要：** 续期日历要真正管用，每个域名、证书和相关服务都要有具名负责人、经确认的到期日，以及设在到期日之前足够早的提醒。记录日期是在哪里核实的，因为提醒邮件和发票上的日期可能彼此不同。续期完成后，先从服务商账户或线上服务回读新的到期日，再关闭任务。每月复核一次日历，让转移、新购服务和付款方式变更都进入同一套流程。

## 把所有到期日放进同一份日历

同一份日历能让小团队在一个地方看清接下来几个月要处理什么。先收注册域名、需要手动续期的 TLS 证书、主机与 DNS 服务、企业邮箱，以及支撑网站运行的软件订阅。自动续期的服务也要收进来。自动续期同样依赖付款方式有效、账户处于活跃状态，而且设置自开通以来没有被改动过。

每条记录不能只有一个日期。写明服务名称、管理它的账户或服务商、负责人、到期日，以及应当开始处理的日期。日历事件只写「域名续期」，留给记忆的东西太多。写成「在注册商续期 example.com；负责人：运营主管；2027 年 3 月 20 日到期」，下一个人就能看懂任务范围，也知道服务确切何时结束。

登录信息不要放进日历。记录里按名称指向密码管理器或账户登记册即可。

## 到源头确认日期

服务商账户是确认到期日的第一站。域名先查注册商账户；日期看起来不一致时，再与公开注册记录对照。TLS 证书既要查线上网站实际提供的证书，也要查主机或证书账户。线上证书显示访客今天收到什么，账户则显示下一次续期如何配置。

发票和提醒邮件是很好的提示，也可能反映较早的期限，或与服务期限不同的计费周期。提醒与账户不一致时，先弄清差异，再修改日历。在记录中注明来源和核实日期，例如「注册商账户，2026 年 12 月 14 日核实」。这一行短注能让下一位复核者不必重复同样的查找。

这个习惯可以和本系列早先讲的[供应商账户登记册](2026-12-02-vendor-account-register-trials-renewals.md)配合使用。登记册记录账户与访问权限；日历把登记册里的日期变成按时推进的工作。

## 按工作量设置提醒时间

提醒时间应当反映一次续期合理需要多久。已开自动续期、付款方式有效的域名，可以提前几周检查。需要审批、采购单或手动安装证书的服务，需要留出更多时间。转移同样需要提前量，因为转出和转入的服务商可能各自要求确认步骤。

下表给出可以按团队自身审批流程调整的起点：

| 项目 | 到哪里确认日期 | 开始检查 | 续期后的证据 |
|---|---|---|---|
| 域名 | 注册商账户 | 到期前 45 天 | 注册商账户中的新到期日 |
| 手动 TLS 证书 | 线上网站与证书账户 | 到期前 30 天 | 线上网站提供新证书 |
| 自动 TLS 证书 | 主机账户与线上网站 | 到期前 21 天 | 续期状态与线上到期日 |
| 主机或 DNS 服务 | 服务商账户 | 到期前 30 天 | 账户中的新服务期限 |
| 企业邮箱 | 邮箱服务商账户 | 到期前 30 天 | 邮箱处于活跃状态且期限已更新 |
| 网站软件订阅 | 供应商账户 | 到期前 30 天 | 许可或订阅显示新期限 |

这些间隔只是计划默认值。需要财务审批时，应当更早开始。

## 检查日期周围的细节

日期正确，旁边的账户信息仍可能已经过时。每次续期检查时，确认账户联系邮箱能送到有人查看的邮箱、付款方式有效，负责人仍能通过所需的验证步骤登录。域名还要复核注册联系人资料和转移锁定设置。证书则要确认它覆盖的名称，仍与企业公开使用的主机名一致。

其他变更也会影响续期。新子域名可能需要证书覆盖，员工离职可能让提醒继续发往无人查看的邮箱。把日历复核加入这些变更流程。

## 用回读关闭任务

收到付款确认，还不算续期完成。续期后回到源头，把新期限读回来。域名在注册商账户确认更晚的到期日。证书打开线上网站，确认访客收到的证书日期和主机名符合预期。主机、邮箱或软件则确认账户显示新期限，而且服务仍处于活跃状态。

随后在同一次处理中更新日历。换掉旧到期日，设好下一次提醒，记录核实来源和日期。服务商显示处理中时，任务保持打开，并定一个跟进日期。处理中的续期值得有一个看得见的下次检查，旧到期日临近时尤其如此。

希望获得协助建立这类运营流程的团队，可以在 [kingai.work](https://kingai.work) 查看服务范围。自己在内部执行的团队，可以先从域名和证书开始，再在第一次月度复核时补齐其余网站服务。

## 每月复核一次日历

月度复核能防止小变化不断累积。向前看接下来九十天，确认即将到期项目的负责人，并加入上次复核以来新购或转移的服务。只有确认服务已经结束、企业不再依赖它之后，才删除记录。删除时留一行短注，让日后的复核者能分清这是有意退役，还是记录遗失。

这份日历的价值来自持续而稳定的关注。日期在源头确认、提醒与工作量匹配、每次续期后回读，原本容易错过的截止日，就变成了日常运营的一部分。

*KINGAIWORK LLC 出品 · 由 kingai.work 提供技术支持*
