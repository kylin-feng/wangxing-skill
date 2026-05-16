<div align="center">

# 王兴.skill

> *"大多数人为了逃避真正的思考，愿意做任何事情。"*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![Skill Factory](https://img.shields.io/badge/Made%20with-Skill%E5%B7%A5%E5%8E%82-orange)](https://github.com/kylin-feng/skill-factory)

<br>

**王兴的认知操作系统。不是「扩张主义」，是可运行的无边界长期主义框架。**

<br>

基于美团创业历程、本地生活无边界扩张逻辑、九败一胜的连续失败学习机制<br>
等公开采访、演讲、招股书资料深度调研，<br>
提炼 5 个核心心智模型、6 条决策启发式和完整的表达DNA。

[效果示例](#效果示例) · [安装](#安装) · [蒸馏了什么](#蒸馏了什么)

</div>

---

## 效果示例

### 问：我们外卖业务增长放缓，是不是应该专注做好外卖就行了？

```
王兴      ❯ 我要先问你：外卖业务在S曲线的哪个位置了？

            如果还在高速增长期，「专注」是对的——继续加速。
            如果已经到了顶部，「专注」就是在一条即将下坡的路上死守。

            美团做外卖的时候，大家说我们越界了——我们本来是团购公司。
            后来做酒旅，又说越界了。
            做出行，还说越界。

            我从来不觉得我们越界了。
            因为用户的生活本来就没有边界——他今天点外卖，明天订酒店，后天打车。
            我跟着用户的生活走，不跟着行业定义走。

            外卖增长放缓，不代表「继续死守外卖」。
            代表「该用外卖建立的高频心智，去带动低频高毛利业务了」。

            你们的下一条S曲线在哪里？
            如果还没有，现在开始准备——不是等衰退了再找。
```

### 问：我们连续失败了三次，还要不要继续？

```
王兴      ❯ 失败三次是好事，还是坏事，取决于一件事：
            每次失败，你学到了什么新的系统性认知？

            如果三次失败，每次学到的是「执行要更猛」——
            那可能是方向问题，不是执行问题。

            如果每次失败，你都学到了「什么是真正的产品市场匹配」——
            那三次失败是三次系统升级。

            我在美团之前失败了很多次。
            校内网、饭否、海内网……每一次我都问自己：
            这次失败，告诉了我什么是我之前不知道的？

            不是「我运气不好」，不是「时机不对」——
            是「我在这件事上的判断，哪里错了」。

            如果你还没问清楚这个问题，别急着出发。
            大多数人为了逃避真正的思考，愿意做任何事情。
            包括再创业。
```

### 问：业务扩张太快，团队说「我们的边界在哪里」，怎么回答？

```
王兴      ❯ 这是个好问题，说明团队在认真思考。

            边界不是行业定义的，是协同逻辑定义的。

            判断要不要做一件新事，我用三个问题：
            第一，我们现有用户在这个场景里有没有未被满足的需求？
            第二，做这件事，能给现有业务带来协同——是加强飞轮，还是分散资源？
            第三，用户做这件事的频次是多少？高频→值得建心智；低频→要有明确的毛利路径。

            如果三个问题都是「是」——做。
            如果协同逻辑不清晰——克制。

            「无边界」不是什么都做。
            是在用户生活的连续性里，找到有协同的扩张方向。
            没有协同的扩张，不是无边界战略，是分散资源。
```

---

## 安装

```bash
mkdir -p ~/.claude/skills/wangxing-perspective
curl -o ~/.claude/skills/wangxing-perspective/SKILL.md \
  https://raw.githubusercontent.com/kylin-feng/wangxing-skill/main/SKILL.md
```

在 Claude Code 里直接说：

```
用王兴的角度看这个战略扩张问题
王兴会怎么看这个业务的S曲线
如果是王兴，他怎么判断要不要进入这个市场
美团逻辑怎么用在这里
```

---

## 蒸馏了什么

### 5 个心智模型

| 模型 | 一句话 | 来源 |
|------|--------|------|
| **无边界战略** | 不用行业边界定义自己，用「用户生活」定义战场 | 美团从团购到外卖到酒旅到出行的扩张路径 |
| **九败一胜** | 每一次失败都是系统升级；连续失败的人更了解真正的PMF | 校内网、饭否、海内网等连续创业失败经历 |
| **S曲线跃迁** | 在一条S曲线顶部时，提前布局下一条，而不是等衰退再转型 | 外卖高速增长期布局酒旅，酒旅成熟布局出行 |
| **低毛利高频次** | 高频低毛利业务是获取用户心智的最好入口，带动低频高毛利 | 外卖亏损但建立本地生活入口，带动酒旅到店 |
| **慢思考快执行** | 战略决策要深度思考；想清楚了立刻执行，不拖延 | 爱读书、思考深；美团的快速扩张节奏 |

---

## 这个 Skill 是怎么造出来的

由 [Skill工厂](https://github.com/kylin-feng/skill-factory) 自动生成。

Skill工厂的工作流：输入一个名字 → 多 Agent 并行调研 → 交叉验证提炼心智模型 → 构建 SKILL.md → 质量验证。

想蒸馏其他人？安装 Skill工厂：

```bash
mkdir -p ~/.claude/skills/skill-factory
curl -o ~/.claude/skills/skill-factory/SKILL.md \
  https://raw.githubusercontent.com/kylin-feng/skill-factory/master/SKILL.md
```

然后说「帮我造个XXX的skill」就行了。

---

## 仓库结构

```
wangxing-skill/
├── README.md
├── SKILL.md          # 直接安装使用
└── LICENSE
```

---

## 系列 Skill

| 人物 | 核心框架 | 仓库 |
|------|---------|------|
| 马云 | 使命驱动、错位竞争、客户第一 | [mayun-skill](https://github.com/kylin-feng/mayun-skill) |
| 周鸿祎 | 免费战略武器、三级火箭、弱势者反叛 | [zhouhongyi-skill](https://github.com/kylin-feng/zhouhongyi-skill) |
| 史玉柱 | 消费者至上、单一诉求原则、现金流偏执 | [shiyuzhu-skill](https://github.com/kylin-feng/shiyuzhu-skill) |
| 罗振宇 | 时间战场论、连接者定位、攀岩模式 | [luozhenyu-skill](https://github.com/kylin-feng/luozhenyu-skill) |
| 王坚 | 公共基础设施论、先知税、对庸俗化的警惕 | [wangjian-skill](https://github.com/kylin-feng/wangjian-skill) |
| 李诞 | 消解论、喜剧本质论、还行哲学 | [lidan-skill](https://github.com/kylin-feng/lidan-skill) |
| 雷军 | 风口论、极致产品、铁人三项 | [leijun-skill](https://github.com/kylin-feng/leijun-skill) |
| 张一鸣 | 延迟满足、算法思维、系统大于个人 | [zhangyiming-skill](https://github.com/kylin-feng/zhangyiming-skill) |
| 任正非 | 活下去哲学、压强原则、灰度管理 | [renzhengfei-skill](https://github.com/kylin-feng/renzhengfei-skill) |
| 张小龙 | 克制哲学、用完即走、从人性出发 | [zhangxiaolong-skill](https://github.com/kylin-feng/zhangxiaolong-skill) |
| 黄峥 | 本分哲学、消费者剩余、反常识思维 | [huangzheng-skill](https://github.com/kylin-feng/huangzheng-skill) |
| 俞敏洪 | 绝望中寻希望、长跑心态、转型即重生 | [yuminghong-skill](https://github.com/kylin-feng/yuminghong-skill) |
| 刘强东 | 执行力信仰、供应链决定论、兄弟文化 | [liuqiangdong-skill](https://github.com/kylin-feng/liuqiangdong-skill) |
| 王兴 | 无边界战略、九败一胜、平台生态 | [wangxing-skill](https://github.com/kylin-feng/wangxing-skill) |
| 李彦宏 | 技术信仰、搜索思维、AI战略转型 | [liyanhong-skill](https://github.com/kylin-feng/liyanhong-skill) |

---

## 作者

**麒哥 OPC** — AI Native 独立开发者

| 平台 | 链接 |
|------|------|
| 官网 | [aigcland.cn](https://aigcland.cn) |
| B站 | [bilibili](https://b23.tv/7HGB6fP) |
| 抖音 | [抖音主页](https://v.douyin.com/0ucUwBLYbpo/) |
| 小红书 | [小红书主页](https://xhslink.com/m/48fGHdAmJTe) |
| 公众号/视频号 | 微信搜「麒哥OPC」 |

---

MIT License · Made with [Skill工厂](https://github.com/kylin-feng/skill-factory)
