---
permalink: /writing/
title: Writing
excerpt: "Essays by Qian Wang on research, education and writing, with selected notes in Chinese."
---

# Writing

How do you know a research question is worth a year of your life? I write about the choices behind a paper, from finding collaborators to deciding when to change direction.

## Essays

<div class="qw-index">
{% assign essays = site.essays | sort: "title" %}
{% for essay in essays %}
{% if essay.path contains "qian-wang/" %}
  <div>
    <a href="{{ essay.url }}">{{ essay.title | escape }}</a>
    {% if essay.excerpt and essay.excerpt != "" %}<p>{{ essay.excerpt | strip_html | escape }}</p>{% endif %}
  </div>
{% endif %}
{% endfor %}
</div>

## 中文随笔
{: #notes lang="zh-Hans"}

<div class="qw-index" lang="zh-Hans">
  <div><a href="https://mp.weixin.qq.com/s/CnOUUNABeEm9DUp4EMFEAw">十年ICLR，研究方向和录用率怎么变了？</a><p>从2017到2026年的42,123篇投稿看研究趋势。两篇笔记由PaperWeekly合并转载。</p></div>
  <div><a href="https://x.com/persdre/status/2133911001183756727">大上桌理论</a><p>为什么有些AI研究方向一热起来，大家都急着挤到同一张桌上？</p></div>
  <div><a href="https://x.com/persdre/status/2121889297066582500">转到大模型研究的第一年</a><p>关于组队、发论文和找合作者的三点体会。另见<a href="https://x.com/persdre/status/2122186044670132418">为什么我后来开始去开会</a>。</p></div>
  <div><a href="https://x.com/persdre/status/2115883634976862555">EMNLP散会之后</a><p>从海报和报告里观察AI如何改变科研流程。</p></div>
</div>

[Research and publications](/#-selected-publications) / [中文简介](/zh/)
