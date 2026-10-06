# 新睿等级分 Wiki 审核稿

新睿等级分网站通过有效比赛成绩，记录牌手的等级分、排名和历史轨迹。你可以查看自己的近期变化、回顾对手和比分，也可以了解每场比赛如何影响评级。

网页上的等级分由比赛评级和起步阶段的显示规则共同决定。理解它时，需要区分三个概念：**实际分**用于计算实力预期，**等级分**是网页展示的分数，**表现分**描述某个计分日的发挥。完成前六场有效对局后，等级分与实际分相同；成为成熟牌手还需要满足有效副数和 $`\mathrm{RD}`$ 的条件。

## 阅读导航

1. [网站介绍与使用指南](https://github.com/ghj123h/xrbridge-rating/wiki/%E7%BD%91%E7%AB%99%E4%BB%8B%E7%BB%8D%E4%B8%8E%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97)：了解等级分的用途、网站功能及日期口径。
2. [哪些比赛和对局计入等级分](https://github.com/ghj123h/xrbridge-rating/wiki/%E5%93%AA%E4%BA%9B%E6%AF%94%E8%B5%9B%E5%92%8C%E5%AF%B9%E5%B1%80%E8%AE%A1%E5%85%A5%E7%AD%89%E7%BA%A7%E5%88%86)：了解赛事范围、有效对局和场数与副数的含义。
3. [等级分算法](https://github.com/ghj123h/xrbridge-rating/wiki/%E7%AD%89%E7%BA%A7%E5%88%86%E7%AE%97%E6%B3%95)：了解实际分初值、期望得分、$`K`$ 和单场改分公式。
4. [每日结算与表现分](https://github.com/ghj123h/xrbridge-rating/wiki/%E6%AF%8F%E6%97%A5%E7%BB%93%E7%AE%97%E4%B8%8E%E8%A1%A8%E7%8E%B0%E5%88%86)：了解日初冻结、日末汇总和表现分的计算。
5. [网页等级分与前六场机制](https://github.com/ghj123h/xrbridge-rating/wiki/%E7%BD%91%E9%A1%B5%E7%AD%89%E7%BA%A7%E5%88%86%E4%B8%8E%E5%89%8D%E5%85%AD%E5%9C%BA%E6%9C%BA%E5%88%B6)：了解网页等级分如何在前六场逐步释放初始分。
6. [暂定成熟与 RD](https://github.com/ghj123h/xrbridge-rating/wiki/%E6%9A%82%E5%AE%9A%E6%88%90%E7%86%9F%E4%B8%8E-RD)：了解 $`\mathrm{RD}`$ 的更新方式与暂定、成熟的判断条件。
7. [七级分档与用户名颜色](https://github.com/ghj123h/xrbridge-rating/wiki/%E4%B8%83%E7%BA%A7%E5%88%86%E6%A1%A3%E4%B8%8E%E7%94%A8%E6%88%B7%E5%90%8D%E9%A2%9C%E8%89%B2)：查看七级分档的固定门槛与用户名颜色。
8. [排行榜涨跌榜与统计口径](https://github.com/ghj123h/xrbridge-rating/wiki/%E6%8E%92%E8%A1%8C%E6%A6%9C%E6%B6%A8%E8%B7%8C%E6%A6%9C%E4%B8%8E%E7%BB%9F%E8%AE%A1%E5%8F%A3%E5%BE%84)：了解排行榜、涨跌榜、时间窗口及统计口径。
9. [如何读懂个人页面](https://github.com/ghj123h/xrbridge-rating/wiki/%E5%A6%82%E4%BD%95%E8%AF%BB%E6%87%82%E4%B8%AA%E4%BA%BA%E9%A1%B5%E9%9D%A2)：解读个人概览、等级分曲线和近期计分对局。
10. [计算案例与常见问题](https://github.com/ghj123h/xrbridge-rating/wiki/%E8%AE%A1%E7%AE%97%E6%A1%88%E4%BE%8B%E4%B8%8E%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)：通过常见问题理解赢输、起步、成熟及分数变化。
