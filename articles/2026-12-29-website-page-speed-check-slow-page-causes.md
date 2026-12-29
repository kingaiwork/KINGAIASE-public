# Website Page Speed Check: Finding What Slows a Page Down, One Page at a Time

## 网站页面速度检查：一页一页找出页面变慢的原因

> **TL;DR**
> A slow page usually has a short list of causes that a business team can find without specialist tools. Check one page at a time on a phone connection, record what loads on that page, and work through images, scripts, embedded content, and server response in a fixed order. Write each finding in a simple log with the page address, the suspected cause, and the change you made. Recheck the same page after each change, so the log shows which change helped and which change changed nothing.

## Start with one page and a phone

Pick the page customers open most often, and open it on a phone over a mobile connection. A desktop on office Wi-Fi hides delays that a visitor on the street feels at once. Time the visit with a stopwatch if that is all you have, and note what you see: when text appears, when images settle, and when buttons start responding. Repeat the visit once after clearing the browser cache, because a first visit and a return visit load different amounts of data.

Record the starting point before you change anything. A short baseline note, with the date, the device, the connection type, and your timed result, lets you compare later visits honestly. Add one sentence about what felt slow, in plain words.

## Check images first

Oversized images account for a large share of slow business pages. Open the page and look at each image in turn. Ask whether the file is larger than the space it fills on screen. A photo displayed in a small card should be prepared at a size close to that card, with a larger version reserved for a full-width banner. Check the file format as well. Modern formats such as WebP or AVIF often produce smaller files than older formats at similar visual quality, and your publishing tool may offer them as a setting.

Look for images that load below the visible area at the same moment as the opening screen. Browsers can defer off-screen images, and most site platforms expose that as a loading setting. Note any image that arrives late and pushes text down the page. That shift has a plain cause: the page reserved no space for the image, so set explicit width and height values or an aspect ratio in the page template.

## List scripts and embedded content

Third-party additions accumulate quietly on business pages. A chat widget, a map, a video embed, a review badge, and an analytics tag each add their own files, and each file adds waiting time. Walk the page from top to bottom and write down every element that came from another service. Then ask an owner question for each one: who added it, and does this page still need it?

A practical way to test an embed is to copy the page into a draft, remove one embed, and time the draft. Put the embed back if the business needs it on that page. Some embeds belong on a single page, such as a map on a contact page, and add cost everywhere when a template repeats them site-wide.

## Watch the order things arrive

A page can carry a modest total size and still feel slow when early files block later ones. Stylesheets and scripts placed at the top of a page can hold back the first visible content while the browser fetches them. You can see the effect without reading code: text arrives late in one jump, or the page shows a blank screen and then a finished layout. Record that pattern in your log, because it tells a developer exactly where to look.

Fonts deserve a check of their own. A page that swaps fonts mid-load redraws its text, and visitors read that redraw as slowness. Limit the number of font weights a page loads, and prefer a setting that shows fallback text right away while the chosen font downloads.

## Measure the server response

Some delay happens before any file travels. Open the page in a browser developer panel and look at the waiting time for the first document. A long wait points at the hosting side: an overloaded plan, a page that rebuilds itself on every visit, or a redirect chain that sends the browser through extra addresses. Type your page address into a redirect checker and count the hops. Each hop is a round trip your visitor pays for.

Caching settings decide how much work the server repeats for return visitors. Ask your hosting provider or developer two questions. Which pages are stored as ready files, and how long do browsers keep copies of images and stylesheets? Write the answers in the log next to the page you checked. Vague answers are a finding in themselves.

## Keep a speed log the team can reuse

One check helps once. A log turns the check into a routine, much like the weekly review habit described in [The Fifteen-Minute Weekly Check](2026-12-05-weekly-operations-review-business-website.md). Give each page a row and each finding a short line.

| Page | What we timed | Suspected cause | Change made | Result on recheck |
| --- | --- | --- | --- | --- |
| Home | First visit on a phone | Banner image larger than its display size | Prepared a right-sized version | Record the new timing here |
| Services | Return visit | Map embed loading on every page | Moved the map to the contact page | Record the new timing here |
| Contact | First visit | Long wait before the page started | Asked host about caching | Record the reply here |

Work the log in a steady order:

1. Check one important page per session, starting with the pages customers open most.
2. Fix the clearest cause on that page, and change one thing at a time.
3. Recheck the page on the same device and connection, and write the result in the same row.
4. Pass any cause you cannot fix in-house to your developer with the log row attached.

Teams that maintain sites this way build a record of what each page carries and why. That record is the working material [kingai.work](https://kingai.work) uses when it reviews a business website.

## A short closing rule

Change one thing, recheck, and write it down. That rule keeps a speed check honest: every improvement in the log ties to a change you can name. A page that stays slow after the checks above has a cause below the surface, and your log gives the person who digs deeper a head start.

---

*By KINGAIWORK LLC*

*Technical support by kingai.work*

---

# 网站页面速度检查：一页一页找出页面变慢的原因

> **摘要**
> 页面变慢的原因通常就那么几类，企业团队用不着专业工具也能逐项查出来。一次只查一个页面，用手机网络打开，把页面上加载的东西逐项记下来，再按图片、脚本、嵌入内容、服务器响应的顺序排查。每条发现都写进一份简单的记录，注明页面地址、怀疑的原因和做过的改动。每次改完都用同样的办法复查同一个页面，记录里就能看出哪次改动有效，哪次改了等于没改。

## 先从一个页面和一部手机开始

挑客户打开最多的那个页面，用手机在移动网络下打开它。办公室无线网络下的台式电脑会掩盖延迟，街上的访客却立刻就能感觉到。手边只有秒表也够用，记下你看到的过程：文字什么时候出现，图片什么时候落位，按钮什么时候开始有反应。清掉浏览器缓存后再打开一次并计时，因为第一次访问和再次访问加载的数据量并不一样。

动手改任何东西之前，先把起点记下来。一份简短的基线记录，写明日期、设备、网络类型和计时结果，之后的对比才算实事求是。再用大白话补一句：慢在哪里，自己感觉到的就行。

## 先查图片

图片文件过大，是商业网站页面变慢的一大来源。打开页面，把图片一张一张看过去。每张都问一句：这个文件，是不是比它在屏幕上占的位置大得多？一张只在小卡片里显示的照片，处理成接近卡片大小的尺寸就够了，大尺寸版本留给整幅宽的横幅图。文件格式也顺手看一眼。WebP、AVIF 这类较新的格式，在画面质量相近时文件往往更小，你的发布工具里可能就有现成的设置选项。

再看首屏之外的图片是不是和首屏内容同时加载。浏览器可以推迟加载屏幕外的图片，多数建站平台都把这个做成了加载设置。还要留意姗姗来迟、把文字往下挤的图片。这种位移的原因很直白：页面没有给图片预留位置，在页面模板里写明宽高数值或宽高比就能处理。

## 把脚本和嵌入内容列出来

第三方加上去的东西，会在商业页面上悄悄累积。在线聊天挂件、地图、视频嵌入、评价徽章、统计代码，每一样都带来自己的文件，每个文件都增加等待时间。从页面顶部往下走，把来自其他服务的元素逐个写下来。然后给每一样问一个归属问题：这是谁加上去的，这个页面现在还用不用得上它？

测试某个嵌入内容有个实用的办法：把页面复制成草稿，去掉这一样，给草稿计时。业务上确实需要，就再放回去。有些嵌入内容只属于一个页面，比如地图就该在联系页，模板把它带到全站时，每个页面都在替它付成本。

## 看清东西到达的顺序

一个页面总体积不大，到达顺序不对，照样会让人觉得慢。放在页面顶部的样式表和脚本，可能挡住后面先要显示的内容，浏览器取它们的时候，首屏只能等。你不用读代码也能看出这种现象：文字迟迟不来，然后一下子全到；或者页面先白屏一阵，再整版出现。把这个现象写进记录，开发人员看到就知道该往哪里查。

字体值得单独查一遍。页面加载到一半换字体，文字会重排一次，访客会把这次重排读成卡顿。减少页面加载的字体字重数量，并优先选用先显示备用字体、目标字体下载好再替换的设置。

## 量一量服务器的响应

有些延迟发生在任何文件开始传输之前。在浏览器的开发者面板里打开页面，看第一个文档的等待时间。等待时间长，问题多半在托管一侧：套餐负载过重、页面每次访问都重新生成，或者跳转链把浏览器多绕了几个地址。把页面地址输入跳转检查工具，数一数跳了几次。每一跳，都是访客要多付的一次往返。

缓存设置决定服务器为回头客重复多少工作。向你的托管服务商或开发人员问两个问题：哪些页面是以现成文件存好的，浏览器把图片和样式表保留多久？把答复写进记录，放在你查的那个页面旁边。答复含糊本身就是一条发现。

## 留一份全队能接着用的速度记录

查一次，只帮一次。记录能把检查变成例行动作，这一点和 [每周十五分钟检查](2026-12-05-weekly-operations-review-business-website.md) 里讲的每周复盘习惯是相通的。每个页面占一行，每条发现写一句短句。

| 页面 | 计时方式 | 怀疑的原因 | 做过的改动 | 复查结果 |
| --- | --- | --- | --- | --- |
| 首页 | 手机首次访问 | 横幅图大于显示尺寸 | 处理了一张尺寸合适的版本 | 在此填入新的计时 |
| 服务页 | 再次访问 | 地图嵌入在每个页面加载 | 把地图挪到联系页 | 在此填入新的计时 |
| 联系页 | 首次访问 | 页面开始前等待过久 | 向托管方询问缓存 | 在此填入答复 |

按固定的顺序推进这份记录：

1. 每次查一个重要页面，从客户打开最多的页面查起。
2. 先修这个页面上最清楚的那个原因，一次只改一处。
3. 用同一台设备、同一种网络复查，把结果写回同一行。
4. 自己处理不了的原因，连同记录里的那一行一起交给开发人员。

这样维护网站的团队，会慢慢攒下一份记录：每个页面都带着什么、为什么带着。[kingai.work](https://kingai.work) 在审视一个企业网站时用的正是这类工作材料。

## 一条简单的收尾规矩

改一处，复查一次，记下来。这条规矩让速度检查保持诚实：记录里的每一点改善，都对得上一次说得清的改动。把上面几项都查过、页面还是慢，那就说明原因在更深一层，而你的记录能让接下来深挖的人省下不少起步功夫。

---

*作者：KINGAIWORK LLC*

*由 kingai.work 提供技术支持*
