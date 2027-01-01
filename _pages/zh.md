---
permalink: /zh/
lang: zh-Hans
title: 中文简介
excerpt: "Qian Wang，新加坡国立大学计算机科学博士候选人，主要研究可信人工智能（Trustworthy AI），关注大模型评测、决策偏见和多智能体协作。"
---

# Qian Wang

<div class="qw-links"><a href="/">English profile</a><a href="/writing/#notes">中文随笔</a><a href="/profile.md">Markdown</a></div>

我在[新加坡国立大学计算机学院](https://www.comp.nus.edu.sg/)攻读博士，导师是[Bingsheng He教授](https://www.comp.nus.edu.sg/~hebs/)。我的主要研究方向是**可信人工智能（Trustworthy AI）**。我想弄清楚，哪些因素会干扰大模型的判断，以及怎样通过评测和训练减少这些偏差。

<aside class="qw-now">
  <strong>最近在想 · 2027年1月</strong>
  <p>几个智能体给出相同的答案，是因为它们各自核实了证据，还是因为它们在互相跟随？人怎样才能分辨这两种情况？</p>
</aside>

## 我在研究什么

**决策偏见。** 如果只告诉模型“其他评委都选了B”，它会改判吗？[我们研究了这类偏见](https://arxiv.org/abs/2504.09946)，又尝试用[强化学习](https://arxiv.org/abs/2602.01528)训练模型，让它根据题目里的证据独立判断。

**多智能体协作。** 在[MegaAgent](https://arxiv.org/abs/2408.09955)里，我们把协作规模扩展到590个智能体，研究复杂任务如何拆分和分配。

[按主题浏览论文](/#-selected-publications) · [Google Scholar]({{ site.author.googlescholar }})

**在金融中的应用。** 在[CrossAlpha](https://arxiv.org/abs/2605.29286)中，我们研究一个市场的公司年报能否帮助预测另一个市场的股票收益。

## 从化学到计算机

2017年，我进入上海交通大学，参加致远荣誉计划，学习化学。2019年，我转到新加坡国立大学学习计算机科学，辅修经济学，2022年本科毕业。2023年起，我在Xtra Computing Group攻读博士。2026年起，我也在新加坡MS Capital做量化研究，用语言模型研究金融文本中的因子。

## 开源项目

{% include projects.html %}

## 写作与合作

我在[小红书](https://www.xiaohongshu.com/user/profile/{{ site.author.xiaohongshu }})和[X](https://x.com/{{ site.author.twitter }})记录做研究的过程，也把一些问题写成[长文](/writing/)。研究合作方向包括大模型评测、推理偏见、多智能体协作与人机协作。联系邮箱是[{{ site.author.email }}](mailto:{{ site.author.email }})。
