<div align="center">

# 微博聚合采集软件 · weibo_one_spider

[![Release](https://img.shields.io/github/v/release/mashukui/weibo_one_spider?style=flat)](https://github.com/mashukui/weibo_one_spider/releases) [![下载量](https://img.shields.io/github/downloads/mashukui/weibo_one_spider/total?style=flat&label=Downloads)](https://github.com/mashukui/weibo_one_spider/releases) [![最近更新](https://img.shields.io/github/release-date/mashukui/weibo_one_spider?style=flat)](https://github.com/mashukui/weibo_one_spider/releases) ![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20macOS-blue?style=flat)

</div>

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a>
</p>

> 微博数据采集工具 / Weibo crawler GUI，支持关键词微博采集、主页微博采集、评论采集、用户信息采集和CSV导出。
>
> 支持 Windows/macOS，无需配置python环境；仓库用于软件介绍、版本发布、使用说明和问题反馈，完整源码暂不公开。
>
> [下载最新版](https://github.com/mashukui/weibo_one_spider/releases/) | [使用演示](https://www.bilibili.com/video/BV1ayvYBNEFb/) | [产品主页](https://mashukui.github.io/weibo_one_spider/) | [开通使用](https://mgnb.pro/product/weibo)

## 软件简介

`weibo_one_spider` 是一款面向微博数据采集场景的桌面GUI工具，整合了关键词微博采集、博主主页微博采集、帖子评论采集、用户信息采集等常用能力。用户无需配置python环境，下载客户端后登录即可使用。

它适合以下场景：

| 场景 | 说明 |
| --- | --- |
| 高校科研 | 采集微博话题、帖子、评论和用户信息，用于传播学、社会学、新闻学等研究 |
| 舆情分析 | 跟踪热点事件和公共议题，分析讨论趋势、情绪变化与传播路径 |
| 文本挖掘 | 导出微博正文和评论内容，用于关键词提取、主题建模、情感分析等任务 |
| 市场监测 | 监测品牌关键词、竞品博主动态和热门内容评论反馈 |

## 目录

- [功能概览](#功能概览)
- [快速开始](#快速开始)
- [支持系统](#支持系统)
- [功能展示](#功能展示)
- [输出字段](#输出字段)
- [技术说明](#技术说明)
- [价格说明](#价格说明)
- [授权规则](#授权规则)
- [更新日志](#更新日志)
- [常见问题](#常见问题)
- [合规声明](#%EF%B8%8F-%E5%90%88%E8%A7%84%E5%A3%B0%E6%98%8E)
- [获取软件](#获取软件)

## 功能概览

| 功能 | 说明 | 输出 |
| --- | --- | --- |
| 关键词微博采集 | 按关键词搜索微博帖子，采集帖子基础数据 | CSV、图片 |
| 主页微博采集 | 根据博主主页链接采集主页微博列表 | CSV |
| 评论采集 | 根据微博帖子链接采集评论数据 | CSV |
| 用户信息采集 | 采集用户主页、认证、粉丝、互动等资料字段 | CSV |
| 自动保存 | 每采集一页立即写入CSV，降低中断丢数风险 | CSV |
| 运行日志 | 自动记录运行过程，便于排查问题 | logs日志 |

## 快速开始

1. 打开 [Releases](https://github.com/mashukui/weibo_one_spider/releases/) 下载最新版软件。
2. 解压后运行对应系统的客户端。
3. 使用软件内置的「cookie小工具」完成cookie配置。
4. 登录软件账号（还没账号？[日卡试用，支付秒开通](#价格说明)）。
5. 选择采集模块，填写关键词、微博帖子链接或博主主页链接。
6. 点击「开始执行」，等待采集完成。
7. 在软件所在目录查看CSV文件和日志文件。

## 支持系统

| 系统 | 支持情况 |
| --- | --- |
| Windows | 支持，下载 Windows 客户端即可运行 |
| macOS | 支持，下载 macOS 客户端即可运行 |

## 功能展示

### 关键词微博采集

关键词微博采集界面：

![界面1：微博搜索帖子](docs/images/readme/wb_01.jpg)

关键词微博采集结果：

![结果1：微博搜索帖子](docs/images/readme/wb_02.png)

### 主页微博采集

主页微博采集界面：

![界面2：根据主页采集帖子](docs/images/readme/wb_03.jpg)

主页微博采集结果：

![结果2：根据主页采集帖子](docs/images/readme/wb_04.png)

### 评论采集

评论采集界面：

![界面3：根据帖子采集评论](docs/images/readme/wb_05.jpg)

评论采集结果：

![结果3：根据帖子采集评论](docs/images/readme/wb_06.png)

### 用户信息采集

用户信息采集界面：
![界面4：采集用户信息](docs/images/readme/wb_07.jpg)

用户信息-数据1/2:
![v2.0_数据1](docs/images/readme/wb_08.png)
用户信息-数据2/2:
![v2.0_数据2](docs/images/readme/wb_09.png)


## 输出字段

软件会根据不同采集模块生成对应的CSV文件。字段较多，下面先按数据类型展示主要字段范围；需要完整字段时，可展开查看。

### 关键词微博数据

- 采集信息：关键词、页码
- 微博信息：微博id、微博链接、发布时间、微博内容
- 用户信息：用户昵称、用户主页链接
- 互动数据：转发数、评论数、点赞数

<details>
<summary>查看关键词微博完整字段</summary>

关键词、页码、微博id、微博链接、用户昵称、用户主页链接、发布时间、转发数、评论数、点赞数、微博内容

</details>

### 主页微博数据

- 采集信息：页码
- 博主信息：博主昵称、博主id
- 微博信息：微博id、微博bid、微博链接、发布时间、发布于、话题标签、微博内容
- 互动数据：转发数、评论数、点赞数

<details>
<summary>查看主页微博完整字段</summary>

博主昵称、博主id、页码、微博id、微博bid、微博链接、发布时间、发布于、转发数、评论数、点赞数、话题标签、微博内容

</details>

### 评论数据

- 采集信息：微博链接、微博id、页码
- 评论者信息：评论者昵称、评论者粉丝数、评论者关注数、评论者主页链接、评论者性别、评论者签名
- 评论信息：评论时间、点赞数、评论IP属地、评论级别、评论内容

<details>
<summary>查看评论完整字段</summary>

微博链接、微博id、页码、评论者昵称、评论者粉丝数、评论者关注数、评论者主页链接、评论者性别、评论者签名、评论时间、点赞数、评论IP属地、评论级别、评论内容

</details>

### 用户信息数据

- 基础信息：用户主页链接、uid、昵称、性别、IP属地、所在地
- 认证资料：认证类型、认证信息、阳光信用、芝麻信用、是否实名
- 账号资料：一句话描述、简介、会员等级、个性域名、微号、用户标签、头像URL
- 统计数据：粉丝数、关注数、微博数、总转发数、总评论数、总点赞数、转评赞总数
- 其他信息：头部用户、明星标识、生日、注册时间

<details>
<summary>查看用户信息完整字段</summary>

用户主页链接、uid、昵称、性别、IP属地、所在地、认证类型、认证信息、一句话描述、简介、粉丝数、关注数、微博数、总转发数、总评论数、总点赞数、转评赞总数、阳光信用、芝麻信用、会员等级、是否实名、个性域名、微号、用户标签、头部用户、明星标识、头像URL、生日、注册时间

</details>

## 技术说明

软件采用 Python 开发，核心模块包括：

| 模块 | 用途 |
| --- | --- |
| tkinter | GUI软件界面 |
| requests | 接口请求 |
| json | 响应数据解析 |
| pandas | CSV数据保存 |
| logging | 运行日志记录 |

软件通过接口协议采集数据，不依赖模拟浏览器等RPA操作。采集过程中默认按页保存结果，每页请求间隔约`1-2秒`，便于控制采集节奏并降低异常中断造成的数据损失。

## 价格说明

| 类型 | 使用期限 | 价格 | 适用场景 |
| --- | --- | --- | --- |
| 日卡 | 1 天 | 29 元 | 临时试用、小批量任务 |
| 月卡 | 1 个月 | 149 元 | 短期采集需求 |
| 季卡 | 3 个月 | 349 元 | 中期采集需求 |
| 年卡 | 1 年 | 799 元 | 长期稳定使用 |

开通入口：[https://mgnb.pro/product/weibo](https://mgnb.pro/product/weibo)

## 授权规则

- 软件采用账号密码登录（购买后获得手机号和密码），一机一码，一个账号仅支持一台电脑使用。
- 一台电脑仅允许运行一个软件实例，不支持多开。
- 软件由作者长期维护，后续版本通过 [GitHub Releases](https://github.com/mashukui/weibo_one_spider/releases/) 发布。

## 更新日志

| 版本 | 发布日期 | 更新内容 |
|---|---|---|
| v2.0 | 2026-06-05 | 新增用户信息采集（按主页链接批量，29个字段） |
| v1.2 | 2026-03-24 | 新增用户注册入口；新增自定义等待间隔 |

> 完整更新历史见 [Releases](https://github.com/mashukui/weibo_one_spider/releases)

## 常见问题

<details>
<summary>换电脑或重装系统后还能用吗？</summary>

可以。授权采用一机一码，一个账号绑定一台电脑；如需更换设备，请联系[公众号「老男孩的平凡之路」](https://github.com/mashukui/mashukui/blob/main/wechat2.png)后台申请解绑，处理后即可在新电脑登录使用。

</details>

<details>
<summary>软件更新需要重新购买吗？</summary>

不需要。授权有效期内，后续版本均通过 [GitHub Releases](https://github.com/mashukui/weibo_one_spider/releases) 免费更新，下载最新版覆盖安装即可。

</details>

<details>
<summary>是否需要安装Python？</summary>

不需要。软件已打包为桌面客户端，下载对应系统版本后即可运行。

</details>

<details>
<summary>cookie是做什么用的？</summary>

cookie用于让软件以当前账号状态访问平台数据。请使用自己的账号cookie，并妥善保管相关文件。

</details>

<details>
<summary>采集中断后数据会丢失吗？</summary>

软件按页保存CSV，不是等全部采集结束后才保存。即使中途中断，已完成页的数据通常仍会保留在结果文件中。

</details>

<details>
<summary>结果文件保存在哪里？</summary>

默认保存在软件所在文件夹。CSV文件和日志文件会根据功能模块分别生成。

</details>

<details>
<summary>支持采集多少数据？</summary>

实际可采集数量会受到关键词、账号状态、平台接口返回、网络环境和采集频率等因素影响。建议合理设置采集范围和请求间隔。

</details>

<details>
<summary>软件报错怎么办？</summary>

请优先查看 `logs` 目录下的日志文件，并在反馈时提供以下信息：

- 软件版本
- 操作系统
- 使用的功能模块
- 输入的关键词、博主主页链接或微博帖子链接
- 报错截图
- 对应时间段的日志内容

</details>

## ⚠️ 合规声明

本软件仅供合法合规的数据分析、学习研究和自有业务场景使用。使用者应自行遵守目标平台服务协议、隐私政策以及所在地法律法规。

请勿将本软件用于以下用途：

- 高频、恶意或破坏性请求
- 未经授权采集、传播或售卖个人敏感信息
- 侵犯平台、作者或用户合法权益的行为
- 违反法律法规或平台规则的其他行为

因使用者不当使用造成的风险和责任，由使用者自行承担。

## 获取软件

- GitHub Releases：[https://github.com/mashukui/weibo_one_spider/releases/](https://github.com/mashukui/weibo_one_spider/releases/)
- 公众号 `老男孩的平凡之路` 后台回复：`微博`

<img width="573" height="196" alt="二维码-公众号放底部v4" src="docs/images/wechatv4.png" />

---
更多采集工具（抖音 / 小红书 / 微博 / 快手 / 油管）：<a href="https://mgnb.pro">马哥数据采集工坊</a>
