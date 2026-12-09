# Handover Notes That Work: Writing a Process a Colleague Can Run Cold
## 真正管用的交接笔记：把流程写成同事拿起就能执行的操作说明

> **TL;DR:** A handover note earns its keep when a colleague who has never run the process can complete it from the note alone, on the first attempt, without asking the author a question. Writing to that standard takes a specific shape: state the outcome and the trigger first, give the steps in the order they happen, name where each tool and file lives, and write down the checks that confirm the work is done. Finish with the known failure points and a contact for each one. Teams can test a note with a cold run: a second person executes it while the author watches and records every question the note failed to answer.

## Write for the reader who starts from zero

Most process notes fail in a predictable way: they were written by the person who does the task every week, for an audience of themselves. Steps that feel obvious to the author get skipped. Tool names appear without locations. The reader, meanwhile, needs guidance for the moments when something looks different from usual.

A cold reader has no shared context with the author. They may be covering a holiday, joining the team, or picking up the task after a reorganisation. Writing for that reader changes the drafting habit: every step stands on its own, every reference points somewhere findable, and every decision point says how to decide.

## Start with the outcome and the trigger

A useful note opens with two facts before any steps appear. The first is the outcome: what finished looks like, stated so a reader can recognise it. The second is the trigger: the event, schedule, or request that starts the work. Readers who know the destination and the starting signal can judge whether they hold the right note.

A compact opening block carries both facts, plus the time the task takes and the access it needs:

| Opening field | What to write |
|---|---|
| Outcome | The finished state, in one sentence a reader can verify |
| Trigger | The schedule, event, or request that starts the task |
| Time needed | A realistic range, including waiting time |
| Access needed | The accounts, files, and tools the task touches |
| Owner and cover | Who normally runs it, and who covers during absence |

Access deserves its line because it is a common cold-start failure. A colleague reaches step three, discovers the task needs a login they do not hold, and the handover stalls. Listing access at the top lets the reader arrange permissions before the task falls due. The team at [kingai.work](https://kingai.work) treats this opening block as the fixed header for every internal process note, so readers know where to look first.

## Steps in working order, one action each

The body of the note is a numbered sequence in the order the work actually happens. Each step holds one action, written as an instruction the reader can perform and then confirm. "Prepare the monthly report" is a project; "Open the report template in the shared folder and save a copy named with this month" is a step.

Three habits keep the sequence runnable:

1. Name the exact location of every file, template, and tool the step uses, with the folder path or link.
2. State what the reader should see when the step succeeds, such as the confirmation message, the row count, or the status label.
3. Put waiting time inside the step that causes it, so the reader plans around a two-hour approval.

## Write the checks into the note

A process run by a covering colleague needs its own definition of done. Close the note with a short verification section: the checks the reader performs before calling the task complete. Good checks are observable: a status, a delivered message, a saved file, or a number matching an expected value.

Checks also protect the author. When a task later turns out to have gone wrong, the dated checks show which stage held and which stage drifted. That record turns a vague post-mortem into a specific repair: update the step that misled the reader.

## Record the failure points while they are fresh

Every recurring process has places where it tends to break: the export that sometimes arrives empty, the approval that stalls on Fridays, the file a supplier renames without warning, the shared login that expired last month. The author knows these by feel. The cold reader meets them as surprises.

Give the note a short section for known issues, written as symptom and response pairs. The symptom is what the reader sees. The response is the action to take, plus the point at which to stop and escalate. Naming an escalation contact for each failure point matters, because a covering colleague often lacks the author's informal network. A named person with a channel turns a dead end into a routed question.

## Test the note with a cold run

The reliable way to find the gaps in a handover note is a cold run. A colleague who has never done the task executes it from the note alone, while the author watches in silence and writes down every question and wrong turn. Each one marks a place where the note relied on knowledge in the author's head.

Revise the note the same day, and fold every answer into the step where the question arose. One cold run usually catches the large gaps; a second run after a tool or team change keeps the note honest. The companion piece on [the fifteen-minute weekly operations review](2026-12-05-weekly-operations-review-business-website.md) shows the same principle at a smaller scale: a fixed checklist, a named reviewer, and a dated note the next person can pick up without a briefing.

## Keep one current copy, dated and owned

Handover notes decay quietly. Tools move, suppliers change formats, and steps drift a line at a time. Assign each note an owner and a review date, and store the single current version in one findable place. Copies in personal folders and chat threads fork the truth; a reader under time pressure grabs whichever copy surfaces first.

A short review rhythm keeps the set alive. When a process changes, the person who ran it updates the note in the same week. Once a quarter, owners skim their notes for dead links, retired tools, contacts who have moved on, and steps nobody follows anymore. The set stays current and trusted, which is the whole point: when a colleague must run a process cold, the note on the shelf matches the process as it actually runs.

*By KINGAIWORK LLC*
*Technical support by kingai.work*

---

# 真正管用的交接笔记：把流程写成同事拿起就能执行的操作说明

> **摘要：** 交接笔记的价值，在于让从未做过这项工作的同事只凭笔记就能一次跑完，全程无需向作者提问。达到这个标准，写法有固定的形状：先写清结果与触发条件，再按实际发生的顺序列出步骤，标明每个工具与文件的位置，最后写下确认工作完成的检查项。结尾附上已知的易出问题环节，以及每一处对应的联系人。团队可以用「冷启动实测」检验笔记：由第二位同事照着笔记独立执行，作者只在旁观察，把笔记没有回答的问题逐条记下。

## 为从零开始的读者而写

流程笔记失效的方式往往很固定：作者按自己每周做这件事的经验，写给自己看。作者觉得理所当然的步骤被跳过，工具只写了名字、没有写位置。笔记记录的是作者平时怎么做，而读者真正需要的，是情况和平时不一样时该怎么办。

冷启动的读者与作者之间没有共享背景。他可能是在顶班，可能刚加入团队，也可能在组织调整后接手这项工作。为这样的读者写作，起草习惯随之改变：每一步都要能独立成立，每个引用都要指向找得到的地方，每个需要判断的节点都要写明判断依据。

## 先写结果与触发条件

一份好用的笔记，在步骤出现之前先交代两件事。第一件是结果：工作完成时是什么样子，写到读者能够辨认。第二件是触发条件：哪件事、哪个时间点或哪类请求会启动这项工作。读者先确认终点与起点信号，才能判断自己拿的是否是正确的笔记。

开头的简短信息块同时容纳这两件事，外加通常所需时间与所需权限：

| 开头字段 | 写什么 |
|---|---|
| 结果 | 一句话写明完成状态，读者可据此核对 |
| 触发条件 | 启动这项工作的时间安排、事件或请求 |
| 所需时间 | 符合实际的时长范围，包含等待时间 |
| 所需权限 | 这项工作会用到的账户、文件与工具 |
| 负责人与顶班人 | 平时由谁执行，缺席时由谁接手 |

权限值得单列一行，因为它是冷启动时常见的卡点之一。同事走到第三步，才发现这项工作需要一个自己没有的登录权限，交接就此停住。把权限写在最前面，读者可以在工作到期之前先把权限办妥。[kingai.work](https://kingai.work) 团队把这个信息块定为每份内部流程笔记的固定开头，读者永远知道先看哪里。

## 步骤按执行顺序排列，一步一个动作

笔记正文是按工作实际发生顺序排列的编号步骤。每一步只放一个动作，写成读者可以执行、执行完可以确认的指令。「准备月度报告」是一个项目；「打开共享文件夹中的报告模板，另存一份以本月命名的副本」才是一个步骤。

三个习惯能让步骤序列真正可执行：

1. 每一步用到的文件、模板与工具都写明确切位置，给出文件夹路径或链接，不凭记忆描述。
2. 写明这一步成功时读者应当看到什么，例如确认提示、行数或状态标签。
3. 等待时间写进引发等待的那一步里，读者就能提前为两小时的审批留出安排。

## 把检查项写进笔记

由顶班同事执行的工作，需要有自己的「完成」定义。笔记结尾设一小节核查项：读者在宣布完成之前逐项确认。好的检查项都是可观察的：一个状态、一条已送达的消息、一份已保存的文件，或一个与预期相符的数字。

检查项同时也在保护作者。日后发现某次执行出了问题，带日期的检查记录能显示哪一环当时是成立的、哪一环发生了偏移。复盘因此有了具体的修复对象：把误导读者的那一步改对。

## 趁记忆还新鲜，记下易出问题的环节

每项例行工作都有容易出问题的位置：偶尔导出一份空文件，周五容易卡住的审批，供应商不打招呼就改名的文件，上个月到期的共享登录。作者对这些位置有手感，冷启动的读者却是在最不巧的时刻迎面撞上。

给笔记留一小节写已知问题，采用「现象—处理」的成对写法。现象是读者会看到的情况，处理是应当采取的动作，并写明到哪一步应当停下来，改走既定的上报路径。每个问题点都注明上报联系人，这一点很重要，因为顶班同事往往没有作者平日的人脉网络。写明人名与渠道，原本的死胡同就变成了一个有去向的问题。

## 用冷启动实测检验笔记

找出交接笔记缺口的可靠办法，是做一次冷启动实测。从未做过这项工作的同事只凭笔记独立执行，作者在旁保持安静地观察，把每一个问题、每一次迟疑、每一次走错都记下来。每一处记录都标示着：笔记在那里依赖了只存在于作者脑中的知识。

实测当天就修订笔记，把答案补进问题出现的那一步。一次实测通常能抓出大的缺口；工具更换或人员变动之后再测一次，笔记就能持续诚实。配套的另一篇文章讲[每周十五分钟的运营复盘](2026-12-05-weekly-operations-review-business-website.md)，是同一原则的缩小版：固定清单、具名检查人、一份带日期的记录，下一位接手的人无需听简报就能接上。

## 只保留一份现行版本，带日期、有负责人

交接笔记会悄悄过期。工具搬了位置，供应商换了格式，曾经与现实吻合的步骤一行一行地偏离。为每份笔记指定负责人与复查日期，把唯一的现行版本存放在一处找得到的地方。个人文件夹与聊天记录里散落的副本会让真相分叉；时间紧迫的读者，会抓起最先浮上来的那一份就用。

一个简短的复查节奏能让整套笔记保持可用。流程有变，执行的人在同一周内更新笔记。每个季度，负责人快速翻看自己的笔记，清理失效链接、已停用的工具、已经调岗的联系人与没人再走的步骤。整套笔记因此保持现行、可信赖，这正是它的全部意义：当某位同事真的需要冷启动一项工作时，架上的那份笔记，就是这项工作实际运行的样子。

*作者：KINGAIWORK LLC*
*由 kingai.work 提供技术支持*
