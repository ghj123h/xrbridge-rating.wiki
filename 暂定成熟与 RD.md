# 暂定成熟与 RD

[首页](https://github.com/ghj123h/xrbridge-rating/wiki) · [上一页](https://github.com/ghj123h/xrbridge-rating/wiki/%E7%BD%91%E9%A1%B5%E7%AD%89%E7%BA%A7%E5%88%86%E4%B8%8E%E5%89%8D%E5%85%AD%E5%9C%BA%E6%9C%BA%E5%88%B6) · [下一页](https://github.com/ghj123h/xrbridge-rating/wiki/%E4%B8%83%E7%BA%A7%E5%88%86%E6%A1%A3%E4%B8%8E%E7%94%A8%E6%88%B7%E5%90%8D%E9%A2%9C%E8%89%B2)

## RD 的含义

$`\mathrm{RD}`$ 是评级的不确定度。数值较大，表示目前评级依据较少或较久远；数值较小，表示评级依据更充分。$`\mathrm{RD}`$ 不直接评价水平高低，也不是当天发挥的指标。

所有牌手开始时 $`\mathrm{RD}=350`$，并处于暂定状态。

距离上一个有效计分日经过 $`d`$ 天时，本次计分日使用的日初 $`\mathrm{RD}`$ 为：

$$
\mathrm{RD}_{\mathrm{日初}}=\min\left(350,\ \mathrm{RD}_{\mathrm{上次日末}}\times2^{d/180}\right)
$$

首次计分没有前一个计分日，日初 $`\mathrm{RD}`$ 使用初始值。完成当日 $`B`$ 副有效牌后，日末 $`\mathrm{RD}`$ 为：

$$
\mathrm{RD}_{\mathrm{日末}}=\max\left(50,\ \mathrm{RD}_{\mathrm{日初}}e^{-B/400}\right)
$$

时间间隔使不确定度增加，有效副数使不确定度下降。$`\mathrm{RD}`$ 在现行规则中最低为 50，最高为 350。

在[每日结算与表现分的单场算例](https://github.com/ghj123h/xrbridge-rating/wiki/%E6%AF%8F%E6%97%A5%E7%BB%93%E7%AE%97%E4%B8%8E%E8%A1%A8%E7%8E%B0%E5%88%86#%E4%B8%80%E4%B8%AA%E5%AE%8C%E6%95%B4%E7%AE%97%E4%BE%8B)中，日初 $`\mathrm{RD}`$ 为 100，完成 8 副后，日末约为 98.02；若同日完成两场共 16 副，日末约为 96.08。比赛结果为胜、负或平，不直接改变这条 $`\mathrm{RD}`$ 更新公式。

## 成熟条件

成为成熟牌手必须同时满足：

- 累计至少 400 副有效牌。
- 本次有效计分后的日末 $`\mathrm{RD}\le225`$。

成熟表示达到当前可信度门槛，不能理解为评级已经完全收敛。完成六场只是显示分释放结束，与成熟条件分别判断。

例如，六场每场 8 副的比赛只有 48 副，即使网页等级分已与实际分相同，仍是暂定牌手。

成熟状态只在有有效对局的计分日重新判断。长期未参赛后，时间调整可能使 $`\mathrm{RD}`$ 回升；恢复参赛时，如果日末 $`\mathrm{RD}`$ 仍高于 225，牌手可以重新变为暂定。没有新的有效对局时，网页保留最后一次计分后的状态。

暂定牌手使用黑色用户名，可以出现在排行榜中，但没有正式名次：榜单显示“—”，个人页显示“#-”，不计算排名分位数。


[首页](https://github.com/ghj123h/xrbridge-rating/wiki) · [上一页](https://github.com/ghj123h/xrbridge-rating/wiki/%E7%BD%91%E9%A1%B5%E7%AD%89%E7%BA%A7%E5%88%86%E4%B8%8E%E5%89%8D%E5%85%AD%E5%9C%BA%E6%9C%BA%E5%88%B6) · [下一页](https://github.com/ghj123h/xrbridge-rating/wiki/%E4%B8%83%E7%BA%A7%E5%88%86%E6%A1%A3%E4%B8%8E%E7%94%A8%E6%88%B7%E5%90%8D%E9%A2%9C%E8%89%B2)
