---
title: 城市制霸：把去过的中国城市涂在地图上
date: 2026-09-27
updated: 2026-12-01 20:00:00
categories:
  - 工具
description: 做了一个小网站「城市制霸」：在中国地图上标记去过的 370 座城市，按居住、短居、游玩、出差、路过上色，生成全国或单省的足迹图，还能收集成就、用链接分享给朋友。
comments: false
---

最近做了一个小网站：**[城市制霸](https://china.loveyou.moe/)**。

在中国地图上把去过的城市一个个涂上颜色，最后得到一张属于自己的足迹地图，还能保存成图片，或者生成一条链接分享出去。

<figure style="max-width:640px;margin:0 auto 24px"><img src="/images/city-ex/country.jpg" alt="全国视图：去过的城市按等级上色"><figcaption>全国视图</figcaption></figure>

<!-- more -->

## 缘起

之前很流行一个「中国制霸」的小游戏（[itorr/china-ex](https://github.com/itorr/china-ex)），以省为单位，给去过的省份涂色、算分。玩起来很上头，但总觉得省这个粒度有点粗：去过广州不代表去过广东，在杭州住过几年，也不代表去过浙江的每一个地方。

于是就想做一个细化到城市的版本：地图用真实的矢量边界，全国视图看全局，点进某个省再逐个标记城市。

## 能做什么

- **两级地图**：在全国地图上点一个省，地图会放大到这个省；点邻省直接切换，点海面或者缩到最小就回到全国。
- **标记城市**：点城市，选择去过的程度；也可以先选好「画笔」的等级，再连续点击，一口气涂完一个省。
- **搜索**：输入城市名、简称或拼音（`shenzhen`、`sz` 都行），直接定位。
- **保存图片**：全国视图保存全国足迹图；在省视图保存这个省的「XX 制霸」图，全省点亮还会盖上「全制霸」印章。
- **成就**：33 个成就，按铜、银、金、传说四档稀有度做成卡牌，标记城市时自动解锁。
- **分享链接**：生成一条链接发给朋友，对方打开就能看到你的制霸图和成就（只读，不会动到他自己的数据）。

五个等级和对应的分数：

| 等级 | 含义 | 分数 |
|:---:|---|:---:|
| 居住 | 住过一年以上 | 5 |
| 短居 | 住过一个月以上 | 4 |
| 游玩 | 旅行过 | 3 |
| 出差 | 去过但没怎么玩 | 2 |
| 路过 | 路过或经停 | 1 |

<div style="display:flex;flex-wrap:wrap;justify-content:center;align-items:flex-end;gap:16px;margin-bottom:8px">
<figure style="flex:0 1 340px;margin:0"><img src="/images/city-ex/export-country.jpg" alt="全国足迹图"><figcaption>全国足迹图</figcaption></figure>
<figure style="flex:0 1 240px;margin:0"><img src="/images/city-ex/export-province.jpg" alt="单省制霸图"><figcaption>单省制霸图</figcaption></figure>
</div>

<figure style="max-width:560px;margin:0 auto 24px"><img src="/images/city-ex/achievements.jpg" alt="成就页"><figcaption>成就页</figcaption></figure>

## 370 座城市是怎么来的

这里的「城市」指地级行政区，外加几类通常也会被当作「一个地方」的单位：

| 类别 | <span style="white-space:nowrap">数量</span> |
|---|:---:|
| 地级市 | 293 |
| 自治州 | 30 |
| 地区 | 7 |
| 盟 | 3 |
| 省直辖县级单位（仙桃、济源、海南各市县、新疆兵团城市等） | 30 |
| 北京、天津、上海、重庆、香港、澳门、台湾（各算一个） | 7 |
| **合计** | **370** |

县级市不单独算，比如昆山、义乌，标记所在的苏州、金华就行；直辖市也不细分区县，去过北京任何一个区都算去过北京。

理论满分是 370 × 5 = 1850 分。不过要拿满分，得在每座城市都住满一年以上，也就是先活个 370 岁再说。

## 数据存在哪

不需要注册登录，所有标记都只保存在你自己的浏览器里，不会上传到任何服务器。换手机、换电脑或清理浏览器之前，可以在统计卡片里点「导出」存成一个 JSON 文件，之后再「导入」恢复。

分享链接记录的是分享那一刻的足迹，之后新标记的城市需要重新分享。

## 最后

网站地址：**<https://china.loveyou.moe/>**，手机和电脑的浏览器都能直接打开。几个小提示：

- 在微信里打不开的话，点右上角「…」，选「在浏览器打开」；微信、QQ 里保存图片时，长按预览图即可。
- 可以把网站「添加到主屏幕」，之后像 App 一样全屏打开。iPhone 上要注意：桌面图标和 Safari 里的数据不互通，需要先导出再导入。
- 发现 bug 或者有建议，欢迎在 [GitHub](https://github.com/IdealistYu/china-ex-city) 提 issue。更详细的说明见[使用说明](https://china.loveyou.moe/about.html)。

欢迎来涂一涂，看看自己到底点亮了多少座城市。
