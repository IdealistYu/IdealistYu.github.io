---
title: 城市制霸：把去过的中国城市涂在地图上
date: 2026-09-27
updated: 2026-12-01 20:30:00
categories:
  - 工具
description: 城市制霸是一个标记去过的中国城市、生成足迹地图的网页工具，覆盖 370 座城市，支持导出图片、成就和分享链接。
comments: false
---

**[城市制霸](https://china.loveyou.moe/)** 是一个网页工具：在中国地图上标记去过的城市，生成自己的城市足迹地图。免费，无需注册，手机和电脑的浏览器都能直接使用。

<figure style="max-width:640px;margin:0 auto 24px"><img src="/images/city-ex/country.jpg" alt="全国视图：去过的城市按等级上色"><figcaption>全国视图</figcaption></figure>

<!-- more -->

## 功能

- **两级地图**：全国视图点击省份放大到该省，逐个标记城市；点邻省切换，点海面返回全国。
- **五个等级**：每座城市按去过的程度上色，自动统计总分和各等级数量。
- **画笔与搜索**：选好等级后连续点击，可以快速涂完一个省；支持按城市名、简称或拼音搜索。
- **保存图片**：导出全国足迹图，或单省的「XX 制霸」图。
- **成就**：33 个成就，标记城市时自动解锁。
- **分享链接**：生成链接发给朋友，对方以只读方式查看你的制霸图和成就。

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

## 城市范围

共 370 座城市：333 个地级行政区（地级市、自治州、地区、盟），30 个省直辖县级单位（如仙桃、济源、海南各市县、新疆兵团城市），以及北京、天津、上海、重庆、香港、澳门、台湾 7 个（各算一个）。

县级市不单独计算，标记所属的地级市即可；直辖市不细分区县。

## 数据保存

标记数据只保存在本地浏览器，不上传服务器。换设备或清理浏览器前，可以在统计卡片中「导出」为 JSON 文件，之后「导入」恢复。

## 使用提示

- 微信内无法打开时，点右上角「…」选择「在浏览器打开」。
- 可以「添加到主屏幕」，像 App 一样全屏使用。iPhone 上桌面图标与 Safari 的数据不互通，需要先导出再导入。

## 链接

- 网站：<https://china.loveyou.moe/>
- 使用说明：<https://china.loveyou.moe/about.html>
- 源码：[IdealistYu/china-ex-city](https://github.com/IdealistYu/china-ex-city)（MIT 协议），灵感来自 [itorr/china-ex](https://github.com/itorr/china-ex)
