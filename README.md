# SearchDog（阿旺）｜面向猎头公司的 AI 招聘智能体

[官网下载](https://searchdog.cc/zh/download.html) · [LinkedIn 寻访实录（抖音中文）](https://www.douyin.com/video/7719020482876793509) · [LinkedIn sourcing demo (YouTube · English)](https://www.youtube.com/watch?v=8ooFvPyCk1g&t=7s) · [English](#searchdog-for-executive-search-firms)

SearchDog 是闭源商业软件。本仓库公开产品指南和历史版本记录，不包含应用源代码。

## 从职位说明到候选人名单

顾问把客户的职位说明交给 SearchDog，确认寻访方向后，这位数字寻访员会在团队已授权的猎聘或 LinkedIn 账号里找人、读简历，交回一份候选人名单。顾问可以在名单里查看匹配理由和还要核实的问题，再决定约谁沟通、向客户推荐谁。[查看寻访流程](https://searchdog.cc/zh/ai-sourcing-agent.html)

### LinkedIn 寻访实录：怎样在美国找一位医药商务拓展负责人？

中文实录以创新药公司的商务拓展负责人为例。顾问要找的是熟悉肿瘤领域、有跨国药企经历，并亲自主导过创新药对外授权（License-out）的人选。

看演示时，可以重点关注三个问题：

1. 顾问用中文描述需求后，阿旺如何选取英文职位名、关键词和目标公司？
2. 阅读 LinkedIn 履历时，哪些经历能支持推荐，哪些细节还要在电话里核实？
3. 阿旺如何按设定发送联系邀请，并把候选人的经历和匹配分析整理成人才寻访报告（Mapping List）？

## 下载与版本记录

官网下载中心列出当前适用于 Windows 和 Mac 的安装包及系统要求。这个 GitHub 仓库保留团队早期发布的版本记录。[官网下载中心](https://searchdog.cc/zh/download.html) · [历史发布记录](https://github.com/charleschoi123/searchdog-releases/releases)

2026 年 11 月 20 日发布的桌面版 1.6.7 支持在猎聘寻访中拖入 Word 或 PDF 职位说明，整理出多组找人策略。官网保留了这次更新和配套扩展 2.0.2 的具体变化。[查看带日期的版本记录](https://searchdog.cc/zh/updates.html#desktop-1-6-7)

## 操作指南与交付样例

| 猎头顾问想核对什么 | 可以打开的资料 |
| --- | --- |
| 交给它一个职位以后，它怎么找人？ | [猎聘寻访实录](https://searchdog.cc/zh/liepin-sourcing-demo.html) · [LinkedIn 分步图文指南](https://searchdog.cc/zh/linkedin-sourcing-demo.html) |
| 我能看到每个人入选的理由吗？ | [下载虚构职位的 Excel 候选人名单，查看匹配理由和待核实问题](https://searchdog.cc/support/sourcing-shortlist.html#export) |
| 客户有固定的推荐报告格式，怎么交付？ | [下载 Word 空表、填好的示例和另一位虚构人选的简历](https://searchdog.cc/support/word-recommendation-report.html#samples) |
| 想拿自己正在招的职位看演示，联系谁？ | [官网演示预约与联系方式](https://searchdog.cc/contact.html) |

## 实战示例：怎样核对候选人的现场经验？

假设客户在新加坡招聘现场服务工程师，要求能独立排查设备故障。以下职位和人选均为虚构。

> 在 LinkedIn 搜索 Field Service Engineer 和 Service Engineer，地点限定为新加坡。请列出现场排障的具体经历，把只提到远程支持的履历单独标记。

| 人选 | 简历证据 | 顾问下一通电话要问什么 |
| --- | --- | --- |
| A | 在客户工厂更换传感器，恢复包装线生产 | 你怎样判断故障出在传感器？哪一步是你独立完成的？ |
| B | 提供远程诊断，协调当地工程师维修 | 最近一次亲自到现场是什么时候？你负责哪一步？ |

### 如何核对阿旺的招聘记忆？

在支持记忆功能的版本中，可以用两条模拟备注试一试。给 A 记录“愿意出差，周五确认出差频率”，给 B 记录“离职通知期四周”。下次问阿旺：

> A 对出差有什么顾虑？哪些已经谈妥，周五还要确认什么？

核对回答是否保留了“愿意出差”和“频率待定”的区别，有没有把 B 的通知期写到 A 名下。向客户提交报告前，请对照简历原文和最近一次沟通记录复核。

## 公开记录

2026 年 12 月 8 日，广州市人力资源和社会保障局公布“人工智能+人力资源服务”创新应用大赛结果。阿尔索斯（广州）咨询服务有限公司的“SearchDog——面向高端人才寻访的AI招聘智能体”列入通报表扬项目名单（表 2 第 9 项）。[查看正式通报](https://rsj.gz.gov.cn/zzzq/tzgg/content/post_11142987.html)

## SearchDog for executive search firms

SearchDog is a proprietary desktop AI recruiting agent for recruitment agencies and executive search firms. This repository contains public documentation and historical releases. The application source code is private. Give it a job brief and approve the search strategy. It then finds and reviews profiles through your team’s authorized Liepin or LinkedIn account and returns a shortlist. For each person, the recruiter can check what in the CV supports the match, what to ask next, and whom to approach. [See the sourcing workflow](https://searchdog.cc/en/ai-sourcing-agent.html)

The official download page lists current Windows and Mac installers and their system requirements. The releases in this GitHub repository document earlier versions. [Download SearchDog](https://searchdog.cc/en/download.html)

Desktop 1.6.7, released on 20 November 2026, accepts a Word or PDF job brief in a Liepin sourcing conversation and uses it to build several search strategies. The same page documents the changes to browser extension 2.0.2. [Read the dated release notes](https://searchdog.cc/en/updates.html#desktop-1-6-7)

- [Watch the English LinkedIn sourcing demo on YouTube](https://www.youtube.com/watch?v=8ooFvPyCk1g&t=7s) to see how SearchDog helps headhunters search for candidates on LinkedIn.
- [Watch the Mandarin demo on Douyin](https://www.douyin.com/video/7719020482876793509) for a US biotech business development search focused on oncology and out-licensing experience.
- [Follow the step-by-step guide in English](https://searchdog.cc/en/linkedin-sourcing-demo.html) for an earlier LinkedIn recording in Mandarin.
- Inspect an Excel shortlist with CV evidence and follow-up questions for two fictional candidates. [Download the sample shortlist](https://searchdog.cc/support/sourcing-shortlist-en.html#export)
- Try a client submission format with a blank Word form, a manually completed example and a second fictional CV. [Download the Word examples](https://searchdog.cc/support/word-recommendation-report-en.html#samples)
- Use an open role for a product demonstration. [Contact SearchDog](https://searchdog.cc/en/contact.html)

### From a LinkedIn search to a follow-up call

A fictional client in Singapore needs a field service engineer who can diagnose equipment failures independently. Search for both *Field Service Engineer* and *Service Engineer*. If a CV describes replacing a sensor at a factory, ask how the candidate isolated the fault. If it only mentions remote support, ask when the candidate last worked on site.

**Check candidate memory.** In a version with memory enabled, record that A is willing to travel and will confirm the frequency on Friday. Give B a four-week notice period. Ask what to confirm with A on Friday. Check that the travel frequency remains open and that B’s notice period stays with B. Verify the details against the latest call notes before submitting a report.

[Watch the sourcing demo on YouTube](https://www.youtube.com/watch?v=xSC2ZD6n8LE) · [Watch the LinkedIn outreach demo](https://www.youtube.com/watch?v=oZ--IGFTQ1k)
