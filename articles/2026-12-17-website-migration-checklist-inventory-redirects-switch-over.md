# Website Migration Checklist: Inventory, Redirects, and Checks Before Switch-Over
## 网站迁移清单：盘点、跳转与切换前检查

> **TL;DR:** A website move usually goes more smoothly when the team writes down what exists before building the replacement. List the public addresses, forms, files, accounts, and domain records that people still use. Give each old address a destination or a recorded decision to retire it, then test the new site before changing where the domain points. Keep the old copy available through the switch so a missed page can still be recovered.

## Inventory the site people actually use

Start with addresses. Export or crawl the current site and save every public URL you find, including older service pages and downloadable documents. Add addresses that appear in printed material, email signatures, directory listings, and links from other websites.

Record the working parts beside the pages. Note where each form sends its submissions, who receives them, and whether the site stores a copy. List booking tools, maps, payment links, analytics accounts, and any login area. Write down the account owner for the domain, hosting, and email service, using role names in shared notes and keeping passwords in the team's password manager.

Domain records deserve their own page in the inventory. A move often changes web hosting while email stays where it is. Save the current DNS records before anyone edits them, and mark which records serve the website and which serve mail or verification. That one precaution can prevent a website project from interrupting ordinary email.

Our earlier article on [backup restore drills](2026-11-19-backup-restore-drill.md) covers the companion habit: a saved copy counts for more when someone has tested opening and restoring it.

## Decide what happens to each address

Give every inventoried URL one of four outcomes. It can keep the same address, move to a new address, merge into a stronger page, or retire with a clear reason. Keeping the same address is often the simplest choice for service pages whose wording still fits the business.

Merged pages need a reader's-eye check. If two old pages covered nearby towns or closely related services, the destination page should answer the questions both pages answered. A redirect to a generic home page leaves the visitor to start over, so use the closest relevant page you have.

Retirement is reasonable for expired announcements and duplicate pages. Record the decision in the inventory anyway.

## Build the redirect map early

The redirect map is a working document; leaving it until launch day is too late. Use two columns for the old and new addresses, then add the outcome and the person who checked it. Permanent redirects suit addresses that have genuinely moved. Test a sample from each group: a service page, a document, a merged page, and an address with capital letters or a trailing slash.

Watch for chains. An old address should reach its final destination in one hop where practical. Also check that no redirect points back to itself or to a page that only exists on the staging copy.

Images and documents belong in the same review. A price list, menu, form, or brochure may be linked from messages the business sent long ago. If the file still matters, give it a stable address on the new site and redirect the old one.

## Test on a temporary address

Build and review the replacement away from the live domain. Check the pages on a phone as well as a desktop screen, submit each form with a clearly marked test message, and confirm where that message arrived. Click the phone number and email links. Open the downloadable files instead of trusting that they were copied.

Content checks matter as much as technical ones. Read hours, addresses, service areas, and staff names against current facts. Old sites tend to carry small leftovers, such as a former location in a footer or a service the business stopped offering. Migration is a good moment to correct them, with the owner approving the wording.

| Check | What to confirm | Evidence to keep |
|---|---|---|
| URL inventory | Public pages and files have an outcome | Dated inventory file |
| Redirects | Old addresses reach the closest relevant page | Tested redirect map |
| Forms | A marked test reaches the right inbox or queue | Test message and time |
| Domain records | Web records are identified apart from mail records | Copy of records before editing |
| Accounts | Domain, hosting, and email owners are known | Owner list without passwords |
| Content | Hours, locations, and services match current facts | Owner approval note |
| Old copy | Files and data remain available after launch | Backup location and restore note |

## Plan the switch-over window

Choose a quiet period for the business and tell the people who answer the phone. Lowering the DNS time-to-live ahead of the move can shorten how long some networks keep the old address, although caches vary. Make the change, then check the site from more than one network, such as office Wi-Fi and a phone using mobile data.

During the window, freeze ordinary edits to the old site. If an urgent correction appears, write it in the migration notes and apply it to the new copy as well. Keep one person in charge of the checklist so two helpers do not edit the same record in different ways.

Teams that want outside help sorting the inventory and switch can review the service scope at [kingai.work](https://kingai.work). A team moving the site itself can use the table above as its launch sheet.

## Check again after the domain moves

Run the redirect sample again on the live domain, then submit one more marked form test. Look at server or hosting logs for addresses returning errors, because real visitors may still find links the inventory missed. Add redirects for relevant misses and note them in the map.

Keep the old hosting or a full copy for an agreed period. The length depends on contracts and on how much of the business ran through the site. Before closing anything, confirm that email still works, forms arrive, and the business holds its own copies of files and records.

A migration is finished when customers can reach the business, staff can receive their requests, and the team can explain where each important address went. The inventory that made that possible is worth keeping. It becomes the starting map for the next redesign, support question, or move.

*By KINGAIWORK LLC · Technical support by kingai.work*

---

## 网站迁移清单：盘点、跳转与切换前检查

> **摘要：** 换网站之前，先把现有东西写下来，迁移通常会顺一些。列出大家还在用的公开地址、表单、文件、账户和域名记录。每个旧地址都要有去向，或者留下明确的退役决定；新站先测好，再改域名指向。切换期间保留旧站副本，漏掉的页面还能找回来。

## 盘点大家真正在用的网站

先从地址开始。导出或抓取当前网站，保存找到的每个公开网址，包括旧的服务页面和可下载文件。印刷品、邮件签名、目录收录和其他网站链接里出现的地址，也要补进去。

页面旁边还要记正在工作的部件。写清每个表单把提交送到哪里、由谁接收、网站是否保存副本。预约工具、地图、付款链接、统计账户和登录区，都列出来。域名、托管和邮件服务的账户负责人也要记；共享记录里写岗位，密码放在团队的密码管理器里。

域名记录值得在清单里单独占一页。迁移常常只换网站托管，邮件还留在原处。任何人动手修改之前，先保存当前 DNS 记录，并标明哪些记录服务网站、哪些服务邮件或验证。这个预防动作，可以避免一个网站项目打断日常邮件。

我们早先那篇 [备份恢复演练](2026-11-19-backup-restore-drill.md) 讲了配套的习惯：一份保存下来的副本，有人实际试过打开和恢复，才更算数。

## 每个地址都要有去向

清单里的每个网址，给它四种结果之一：保留原地址、搬到新地址、合并进一个更完整的页面，或者带着清楚的理由退役。文案仍然符合业务的服务页面，保留原地址往往最简单。

合并页面要站在读者角度检查。如果两个旧页面讲的是邻近城镇或关系很近的服务，目标页面应当回答两个页面原本回答的问题。跳到一个笼统的首页，访客只能重新找；能用最相关的页面，就用最相关的页面。

过期通知和重复页面，退役是合理的。决定仍然记进清单。

## 跳转表要早点做

跳转表是一份工作文件，留到上线当天再想就晚了。用两列写旧地址和新地址，再加结果和检查人。真正搬走的地址，适合用永久跳转。每一类抽查一个样本：服务页面、文件、合并页面，以及带大写字母或末尾斜杠的地址。

留意跳转链。条件允许时，旧地址应当一次到达最终页面。还要检查有没有跳转指回自己，或者指向只存在于测试副本上的页面。

图片和文件也要进同一次复核。价目表、菜单、表格或宣传册，可能被企业很久以前发出的消息链接着。文件仍然重要，就在新站给它一个稳定地址，并把旧地址跳过去。

## 先在临时地址上测

新站在正式域名之外建设和复核。手机和电脑屏幕都要看；每个表单发一条标明测试的提交，并确认它到了哪里。电话号码和邮箱链接要点开试。可下载文件要实际打开，不要只相信它们已经复制过去。

内容检查和技术检查一样重要。营业时间、地址、服务区域和员工姓名，要对照当前事实读一遍。旧站容易带着小尾巴，比如页脚里的旧门店，或者企业已经停掉的服务。迁移是改正它们的好时机，文案由经营者确认。

| 检查项 | 确认什么 | 保留什么证据 |
|---|---|---|
| 网址清单 | 公开页面和文件都有去向 | 带日期的清单文件 |
| 跳转 | 旧地址到达最相关的页面 | 测过的跳转表 |
| 表单 | 标明测试的提交到达正确邮箱或队列 | 测试消息和时间 |
| 域名记录 | 网站记录与邮件记录分清 | 修改前的记录副本 |
| 账户 | 域名、托管和邮件负责人清楚 | 不含密码的负责人名单 |
| 内容 | 时间、门店和服务符合当前事实 | 经营者确认记录 |
| 旧站副本 | 上线后文件和数据仍然可用 | 备份位置和恢复记录 |

## 安排切换窗口

选企业相对安静的时段，并告诉接电话的人。提前调低 DNS 的缓存时间，可以缩短部分网络保留旧地址的时间，不过各处缓存情况不同。改完之后，从不止一个网络检查网站，比如办公室 Wi-Fi 和用移动数据的手机。

切换窗口里，冻结旧站的日常修改。如果出现紧急更正，写进迁移记录，并同样改到新站上。清单由一个人负责，免得两位帮手用不同方式改同一条记录。

想找外部协助梳理清单和切换的团队，可以在 [kingai.work](https://kingai.work) 查看服务范围。自己迁移的团队，可以把上面的表当作上线清单。

## 域名搬完后再查一遍

在正式域名上再跑一遍跳转样本，然后再发一条标明测试的表单。看服务器或托管日志里哪些地址返回错误，因为真实访客仍可能碰到清单漏掉的链接。相关的漏项补上跳转，并记回跳转表。

旧托管或完整副本，按约定保留一段时间。保留多久，取决于合同，也取决于多少业务曾经经过这个网站。关闭任何东西之前，确认邮件仍然正常、表单能到达、企业手里有自己的文件和记录副本。

客户能联系到企业、员工能收到请求、团队能说清每个重要地址去了哪里，迁移才算完成。让这件事成为可能的那份清单，值得留着。下一次改版、支持问题或搬家，它就是起点的地图。

*KINGAIWORK LLC 出品 · 由 kingai.work 提供技术支持*
