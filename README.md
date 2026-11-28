<div align="center">

# 涂料研发助手

**查得到 · 比得清 · 选得对**

涂料助剂参数查询 · 微信小程序 · 免费 · 无需登录

**微信搜一搜「涂料研发助手」直接使用**

<img src="images/qrcode.jpg" width="200" alt="涂料研发助手 小程序码">

</div>

---

## 这是什么

一个给涂料研发、配方工程师和采购用的**助剂查询工具**。

打开就能查某个型号的固含、pH、推荐添加量、适用体系、化学类型；把几个型号摆在一起比参数差异；按「水性 / 溶剂型 / UV / 粉末」等条件一步步缩小到几个候选。

**不是 AI 问答，不生成配方，不猜数据。** 所有参数整理自厂商公开的技术数据表（TDS），抽不到的字段留空并标「待补充」。

## 现在能查到什么

| 项 | 数量 |
|---|---|
| 助剂型号 | 3789 |
| 其中涂料助剂 | 3429 |
| 覆盖品牌 | 9 |
| 功能大类 | 12 |
| 助剂百科词条 | 12 |

品牌与型号数：

| 品牌 | 型号数 |
|---|---|
| 陶氏 Dow | 1290 |
| BYK（毕克） | 880 |
| 海名斯 Elementis | 377 |
| 赢创 Evonik | 336 |
| 巴斯夫 BASF | 284 |
| 明凌 Munzing | 263 |
| 博谢思 Borchers | 207 |
| 司马化工 Zschimmer & Schwarz | 89 |
| 米切尔曼 Michelman | 63 |

> 数据在持续补全，数字会变。

## 界面

<table>
  <tr>
    <td align="center"><img src="images/1-home.jpg" width="220" alt="首页"><br>首页：搜索 / 一句话找 / 按功能找</td>
    <td align="center"><img src="images/2-library.jpg" width="220" alt="助剂库"><br>助剂库：搜索 + 功能/体系/品牌筛选</td>
  </tr>
  <tr>
    <td align="center"><img src="images/3-detail.jpg" width="220" alt="详情"><br>详情：参数、添加量、数据完整度</td>
    <td align="center"><img src="images/4-calc.jpg" width="220" alt="配方计算"><br>配方计算：质量↔占比、成本</td>
  </tr>
</table>

## 五个常用场景

### 1. 手上有个型号，查参数

搜 `BYK-163`、`TEGO 715W`、`毕克`、`822-06-0`（CAS 号）都能命中。品牌名、中文俗称、别名、CAS 做了归一化，大小写和连字符不影响结果。

### 2. 知道要什么功能，不知道选哪个型号

「选型向导」分两步：

- **快速选**：按功能 → 适用体系，直接出候选
- **精准选**：功能 → 体系 → 树脂 → 固化方式 → 环保要求，逐层收窄

结果给的是规则筛出来的候选，每一步都能看懂为什么被筛掉。

### 3. 几个型号横向对比

对比页最多放 10 个型号，参数并排、差异高亮，可以只看不同项，也可以生成对比表分享给同事。

### 4. 找替代 / 国产替代

输入一个型号，按「同功能 + 体系重叠 + 同化学类型」给候选，带匹配置信度。用于断供、降本、找国产替代。

### 5. 算添加量

三种基准：按总配方质量、按某组分质量、按占比反算。填单价还能算配方成本。

## 为什么做这个

做配方的人查助剂参数，通常要在几个品牌的 PDF 目录里翻，或者找供应商要 TDS。型号散、格式乱、中文名和英文名对不上，同一个产品在不同品牌下叫法还不一样。

这个工具把公开 TDS 里的关键参数整理成统一结构，查一次几秒钟。

## 数据口径

- 参数只从厂商公开 TDS 抽取
- 抽不到就留空，显示「待补充」，**不做任何推测**
- 每条卡片标注品牌与数据来源
- 厂商自报的资料单独标「厂商提供」
- 参数完整度低的型号排后面，详情页给数据提示

## 适用人群

- 涂料、油墨、胶粘剂研发工程师
- 配方助理、采购（找替代、看是否中国在售）
- 助剂厂家（可免费上架 6 个型号，资料人工审核后展示）

## 不做什么

| 不做 | 原因 |
|---|---|
| 生成配方 | 只做信息查询，不对配方效果负责 |
| AI 问答 / 个性化推荐 | 规则可解释优先，错一次就没人用了 |
| 承诺效果 | 选型后需要自己打样验证 |
| 价格与交期 | 没有交易数据，也不做撮合 |
| 在线交易 | 纯信息工具 |

## 常见问题

**收费吗？**
免费，不需要登录。

**要装 App 吗？**
不用。微信小程序，搜「涂料研发助手」或扫码即用。

**数据准吗？**
整理自厂商公开 TDS，可能存在滞后或录入误差。选型请以厂商最新 TDS 和实测为准。

**能查国产助剂吗？**
收录了国内在售的型号并标注「中国在售」，国产替代库还在补充。

**发现参数错了 / 想加型号？**
小程序内「我的 → 反馈」提交，或在本仓库提 Issue。

**厂家想上架产品？**
小程序内「厂家入驻」提交资料，人工审核后展示。

## 免责声明

本工具为信息查询工具，所有参数整理自厂商公开技术资料，可能存在滞后或误差，不对任何选型结果、配方性能作担保。使用前请核对厂商最新 TDS，并以实测为准。文中涉及的商标与产品名归各厂商所有。

## 更新记录

- **2026-11 · v1.0.22**：正式上线。3789 个助剂型号、9 个品牌；助剂库、参数对比、选型向导、配方计算、找替代、助剂百科

---

<details>
<summary>English</summary>

**Coating R&D Assistant (涂料研发助手)** is a free WeChat mini program for coating additive lookup, built for formulators and purchasing staff in the coatings, inks and adhesives industry.

It covers 3,789 additive grades from 9 major suppliers — Dow, BYK, Elementis, Evonik, BASF, Munzing, Borchers, Zschimmer & Schwarz and Michelman.

- Search by product name, alias, model number or CAS number
- Compare up to 10 products side by side with differences highlighted
- Narrow candidates by function, system (waterborne / solventborne / UV / powder), binder, cure and eco requirements
- Find alternatives and domestic (China) substitutes
- Calculate dosage and formula cost

All parameters are extracted from publicly available technical data sheets (TDS). Missing values are left blank and marked "to be supplemented" — nothing is inferred. No AI-generated content, no formulation generation, no ranking.

Search "涂料研发助手" in WeChat, or scan the mini program code in this repository.

</details>
