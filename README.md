<div align="center">

<img src="./assets/icons/seapunk_avatar.png" width="96" alt="The Seapunk / 海洋混混" />

# 海洋混混 · The Seapunk

**《杀戮尖塔 2》原创可玩角色模组 / Playable Character Mod for Slay the Spire 2**

[![Latest Release](https://img.shields.io/github/v/release/fastbit-ljb/SlayTheSpire2-Seapunk?label=Download&color=1f9d8b)](https://github.com/fastbit-ljb/SlayTheSpire2-Seapunk/releases/latest)
[![STS2 Version](https://img.shields.io/badge/STS2-%3E%3D%200.114.0%20(Tested%200.115.0)-2b6cb0)](#安装方法--installation)
[![Dependency](https://img.shields.io/badge/Requires-STS2--RitsuLib%20%3E%3D%200.6.22-d97706)](#安装方法--installation)
[![Languages](https://img.shields.io/badge/Lang-简体中文%20%7C%20English-4f46e5)](#角色与内容总览--overview)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-b91c1c)](./LICENSE.txt)

<p>
  <a href="#安装方法--installation">📥 下载与安装 / Install</a> ·
  <a href="#核心机制--core-mechanics">⚓ 核心机制 / Mechanics</a> ·
  <a href="#部分卡牌预览--card-previews">🃏 卡牌预览 / Previews</a> ·
  <a href="#版权与使用声明--license--notice">⚖️ 版权声明 / License</a>
</p>

</div>

---

> **来自暗港底层的海草小霸王。** 用气泡护体爆裂，靠飞踹、暗流与高利贷掀翻尖塔。  
> **A rowdy seaweed bully from the bottom of the Underdocks.** Shields up with bursting Bubbles, and tears through the Spire with flying kicks, Undercurrents, and Usury.

> **闭源发布说明 / Distribution Notice:**  
> 本仓库为**发布主页与安装包分发仓库**，不包含模组源代码。请前往 [**Releases**](https://github.com/fastbit-ljb/SlayTheSpire2-Seapunk/releases/latest) 下载编译好的安装包。  
> This repository hosts the showcase page and compiled releases only (closed-source). Download the playable package from [**Releases**](https://github.com/fastbit-ljb/SlayTheSpire2-Seapunk/releases/latest).

---

## 📥 安装方法 / Installation

### 前置要求 / Requirements
- **Slay the Spire 2**: `>= 0.114.0`（已在 `v0.115.0` 实测通过 / tested on `v0.115.0`）
- **STS2-RitsuLib**: `>= 0.6.22`

### 安装步骤（中文）
1. 前往 [**Releases**](https://github.com/fastbit-ljb/SlayTheSpire2-Seapunk/releases/latest) 下载最新的 `Seapunk_Release.zip`。
2. 确保你的游戏 `mods` 目录中已安装前置库 **STS2-RitsuLib（>= 0.6.22）**。
3. 解压 `Seapunk_Release.zip`，将里面的 **`Seapunk`** 文件夹整体放入游戏目录下的 `mods` 文件夹中，目录结构如下：
   ```text
   <Slay the Spire 2>/
   └── mods/
       ├── STS2-RitsuLib/
       └── Seapunk/
           ├── Seapunk.dll
           ├── Seapunk.pck
           ├── Seapunk.json
           └── LICENSE.txt
   ```
4. 启动《杀戮尖塔 2》，在模组列表中确认启用 **Seapunk / 海洋混混** 即可开始游玩。

### Installation (English)
1. Download the latest `Seapunk_Release.zip` from [**Releases**](https://github.com/fastbit-ljb/SlayTheSpire2-Seapunk/releases/latest).
2. Make sure **STS2-RitsuLib (>= 0.6.22)** is installed in your `mods` directory.
3. Extract `Seapunk_Release.zip` and place the **`Seapunk`** folder inside `<Slay the Spire 2>/mods/` so that `Seapunk.dll`, `Seapunk.pck`, `Seapunk.json`, and `LICENSE.txt` sit directly inside `mods/Seapunk/`.
4. Launch *Slay the Spire 2* and enable **Seapunk / 海洋混混** in the mod list.

---

## 📊 角色与内容总览 / Overview

| 项目 / Feature | 详情 / Details |
| :--- | :--- |
| **角色 / Character** | **海洋混混 / The Seapunk** — 初始生命 `76` HP · 初始能量 `3` <img src="./assets/icons/energy_orb.png" width="16" align="absmiddle" /> · 初始遗物 **海藻腮囊 / Algae Sac** <img src="./assets/icons/algae_sac.png" width="18" align="absmiddle" /> |
| **专属卡池 / Card Pool** | **105 张卡牌 / 105 Cards**（4 基础 Basic · 1 衍生海藻 Token · 24 普通 Common · 42 罕见 Uncommon · 27 稀有 Rare · 2 先古 Ancient · 5 多人专属 Multiplayer） |
| **专属遗物 / Relics** | **9 件 / 9 Relics**（海藻腮囊、深渊腮囊、二手打气筒、贝壳护腕、生锈鱼钩、码头铁靴、深海王冠、活藻礁石、黑心账本） |
| **专属药水 / Potions** | **3 瓶 / 3 Potions**（汽水瓶 / Soda Bottle、催泪海泡 / Tear Bubble、赖账酒 / Welch Wine） |
| **自定义状态 / Powers** | **35 种**自定义状态与能力（Custom Powers & Debuffs） |
| **视听与本地化 / Presentation & Loc** | 完整 **简体中文 & English** 双语支持 · 专属角色立绘/卡框/能量球 · 原创程序化战斗特效与音效 |

---

## ⚓ 核心机制 / Core Mechanics

<table>
<thead>
<tr>
  <th align="center" width="72">图标</th>
  <th align="left" width="165">机制 / Mechanic</th>
  <th align="left">中文说明 / Description</th>
</tr>
</thead>
<tbody>
<tr>
  <td align="center"><img src="./assets/icons/bubble.png" width="46" alt="Bubble" /><br><img src="./assets/icons/pop.png" width="38" alt="Pop" /></td>
  <td><b>气泡 &amp; 爆泡</b><br><sub>Bubble &amp; Pop</sub></td>
  <td>
    <b>气泡</b>是可跨回合保留的防御与资源燃料：受到未格挡的生命伤害后会自动清空全部气泡并每层提供 1 点应急格挡，同时获得 1 层<b>残影</b>保留剩余格挡至下回合初（每轮至多 1 次）。通过<b>爆泡</b>牌可主动引爆全部气泡，每层获得 1 点基础格挡并触发额外伤害、过牌、回能、中毒或返泡联动。<br>
    <sub><i>Persistent resource that cushions unblocked HP loss (Passive Pop, also granting 1 <b>Blur</b> once per round to retain leftover Block) or can be detonated via <b>Pop</b> cards for Block, damage, draw, energy, Poison, and refund synergies.</i></sub>
  </td>
</tr>
<tr>
  <td align="center"><img src="./assets/icons/encase.png" width="46" alt="Encase" /></td>
  <td><b>裹泡</b><br><sub>Encase</sub></td>
  <td>
    敌人身上的水压减益：存在期间每 3 层降低敌人 1 点攻击伤害（向上取整）；敌方回合初首次爆炸、行动前按层数连续侵蚀（可受中毒加成）、回合末二次爆炸，并配有原版风格青色血条预期掉血预览；击杀目标时向其他敌人连锁扩散并反哺气泡与激怒。<br>
    <sub><i>Enemy debuff that reduces incoming attack damage while active, triggers start-of-turn &amp; end-of-turn explosions plus multi-tick erosion (scaling with Poison) with native-style cyan HP-bar damage preview, and chains to other enemies on kill.</i></sub>
  </td>
</tr>
<tr>
  <td align="center"><img src="./assets/icons/fury.png" width="46" alt="Fury" /></td>
  <td><b>激怒</b><br><sub>Fury</sub></td>
  <td>
    手动打出攻击牌时消耗 1 层，使该次攻击段数 +1（搭配特定能力可改为伤害翻倍并无视格挡）；每回合首次通过暗流自动触发的攻击还能免费白嫖激怒加成。<br>
    <sub><i>Consumed when manually playing an Attack to add +1 hit (or double unblocked damage with key Powers); the first Undercurrent auto-attack each turn benefits without spending Fury.</i></sub>
  </td>
</tr>
<tr>
  <td align="center"><img src="./assets/icons/undercurrent.png" width="46" alt="Undercurrent" /><br><img src="./assets/icons/seaweed.png" width="38" alt="Seaweed" /></td>
  <td><b>暗流 &amp; 涌流</b><br><sub>Undercurrent &amp; Surged</sub></td>
  <td>
    抽到自带<b>暗流</b>的牌时自动免费打出 1 次并返回手牌；随后若手动花费用再次打出，会追加随机追击伤害、洗回抽牌堆并进入<b>涌流</b>状态——下次抽到自动连发 2 次！衍生牌<b>海藻</b>抽到即自动垫盾过牌并计入暗流触发。<br>
    <sub><i>Automatically plays for free when drawn and returns to hand; manually playing it fires a follow-up strike, shuffles it back into the draw pile, and primes <b>Surged</b> so its next draw triggers twice.</i></sub>
  </td>
</tr>
<tr>
  <td align="center"><img src="./assets/icons/usury.png" width="46" alt="Usury" /></td>
  <td><b>高利贷 &amp; 赊账</b><br><sub>Usury &amp; Overdraft</sub></td>
  <td>
    带<b>赊账</b>的牌即使能量不足也可硬拍，缺少的费用转化为<b>高利贷</b>；全来源高利贷统一上限 6 层（持有《深海中的不明生物》提高至 9 层，超额每 1 层改为失去 2 点生命）；每次<b>偿还</b>高利贷（无论回合初自动还债还是卡牌主动还债）均从抽牌堆或弃牌堆合并随机取 1 张高利贷体系牌加入手牌（每回合至多 2 次），配合主动还债与 X 费债息大招形成独立循环。<br>
    <sub><i><b>Overdraft</b> cards can be played without enough Energy by accruing <b>Usury</b>. All sources of Usury share a unified 6-stack cap (9 with Abyssal Unknown; excess stacks cost 2 HP each). Each time you <b>Repay</b> Usury (automatically or via cards), add 1 Usury card from your Draw or Discard Pile into your Hand (up to 2 times per turn).</i></sub>
  </td>
</tr>
</tbody>
</table>

---

## 🃏 部分卡牌预览 / Card Previews (V25)

<table>
<tbody>
<tr>
  <td align="center" width="33%"><img src="./assets/cards/C13.png" width="215" alt="别打我了，我错了 / Mercy, Please!" /><br><b>别打我了，我错了</b><br><sub>Mercy, Please! · 赊账厚盾 / Overdraft Shield</sub></td>
  <td align="center" width="33%"><img src="./assets/cards/U2.png" width="215" alt="社团残党 / Gang Remnant" /><br><b>社团残党</b><br><sub>Gang Remnant · 爆泡返泡 / Bubble Refund</sub></td>
  <td align="center" width="33%"><img src="./assets/cards/C17.png" width="215" alt="试探 / Probe" /><br><b>试探</b><br><sub>Probe · 暗流裹泡 / Undercurrent Encase</sub></td>
</tr>
<tr>
  <td align="center" width="33%"><img src="./assets/cards/U4.png" width="215" alt="戳到痛处 / Hit Where It Hurts" /><br><b>戳到痛处</b><br><sub>Hit Where It Hurts · 裹泡针扎 / Encase Burst</sub></td>
  <td align="center" width="33%"><img src="./assets/cards/C19.png" width="215" alt="急用钱 / Need Cash Now" /><br><b>急用钱</b><br><sub>Need Cash Now · 高利贷融资 / Usury Ramp</sub></td>
  <td align="center" width="33%"><img src="./assets/cards/U32.png" width="215" alt="有气无力 / Drained &amp; Weak" /><br><b>有气无力</b><br><sub>Drained &amp; Weak · 群毒控场 / AoE Poison &amp; Weak</sub></td>
</tr>
</tbody>
</table>

---

## 📋 更新记录 / Changelog

### `v0.2.12` (V25.12)
- **新增「恶趣味」暂停菜单按钮显示开关**：在 RitsuLib 模组设置 →「海洋混混」→「暂停菜单」中可关闭“恶趣味”按钮（默认开启，下次打开暂停菜单生效）。
- **按钮外观跟随 UI 主题**：该按钮现在会复制暂停菜单中原版按钮的贴图与着色参数，使用 UI 主题模组时不再显示原版配色。

### `v0.2.11`
- 多版本适配发布（STS2 v0.111.0+ 稳定版与测试版）；发行包内清单文件改为 `Seapunk.json`。
### `v0.2.10` (V25.10)
- **被动【爆泡】应急格挡保护（每轮至多 1 层【残影】）**：
  - 触发被动【爆泡】清空气泡并获得应急格挡时，同步获得 `1` 层原版【残影】（每轮至多触发 `1` 次、且已有【残影】时不叠加），使剩余应急格挡保留至你的下一回合开始，解决面对单段重击敌人时被动爆泡格挡立刻消失白爆的问题；同步补齐【气泡】状态悬停提示中的【残影】说明。
- **《发狠》重做为无消耗连打终端**：
  - 移除【消耗】与回能，调整为 `1(0)` 费、失去 `5` 点生命、抽 `1` 张牌，本回合每打出一张牌对所有敌人造成 **`4(6)`** 点伤害——作为《观海》之外的第二张高频连打/暗流终端，同时杜绝 0 费回能死循环。
- **【激怒】描述清晰化 & 篝火坐姿动画微调**：
  - `旋风连环踢` 括号说明由“不触发自动消耗”改为**“不触发【激怒】默认效果”**，直观明确其不与《怒极反笑》叠加；
  - 篝火休息坐姿动画收敛身体呼吸缩放与摇摆幅度（周期 `3.8s`，脚底稳固不晃），同时保留 8 根头顶触手的生动波浪摆动。

### `v0.2.9` (V25.9)
- **新增【裹泡】原版风格血条预期掉血预览 & 统一先毒后裹泡结算顺序**：
  - 在敌方血条上新增与原版中毒绿条无缝衔接的**青色【裹泡】预期掉血条**，精确计算本轮敌方回合的 **中毒 + 裹泡首爆 + 侵蚀连跳 + 裹泡尾爆**（完整纳入《这饭有毒！》《生锈鱼钩》《连环爆裂》《毒性入侵》及敌方《硬壳》《难杀》《无实体》《滑溜》《缓冲》《人工制品》等机制）；合算达到斩杀时血量数字自动亮青色（单毒已斩杀仍维持原版亮绿，同步兼容【厄运】预览与扣血过渡条对齐）；
  - 将【裹泡】敌方回合初结算统一调度至所有敌方状态（含原版【中毒】）之后执行，消除“先挂裹泡再挂毒”与“先挂毒再挂裹泡”导致的顺序差异与 Boss 中毒预览漂移；同时在【裹泡】说明中明确减伤在裹泡存在期间持续生效。
- **篝火休息角色骨骼动画大幅增强**：
  - 加快并放大海草小霸王在篝火旁坐姿的呼吸挤压起伏、身体摇摆与 8 根头顶触手的波浪摆动及伸缩弹性（底部稳固锚定木头接触面，配合阴影随呼吸同步微动），篝火休息画面动作更鲜活明显。
- **暗流防端 / 纯自动炮台 / 裹泡纯爆与针扎 / 高利贷统一上限平衡调整**：
  - **`踏浪步` / Wave-Step**：基础格挡恢复 **`2(3)`**（手动按本回合暗流触发额外 `+2(3)`，上限 `3` 次）；
  - **`蓄势` / Build Momentum**：基础格挡抬至 **`2(3)`**、手动打出额外 **`+5(6)`** 格挡（保留涌流首次结算回 `1` 能量），恢复纯暗流防御终端定位；
  - **`观海` / Sea Watch**：每次暗流随机伤害由 `3(5)` 抬至 **`5(7)`**（格挡维持 `2(3)` 上限 `3` 次/回合，首触发 `1(2)` 气泡），提升纯自动炮台流与多人高血量下的存在感；
  - **`潮汐` / High Tide & `清场` / Clear the Floor**：`潮汐+` 在降至 `1` 费的基础上额外将回合初全体裹泡引爆次数提至 **`2`** 次（独立追踪延寿回合数，不误叠多回合）；`清场` 基础伤害由 `5(7)` 抬至 **`6(8)`**，小幅补强纯裹泡连爆与针扎后期收官；
  - **全来源【高利贷】统一 `6(9)` 层上限**：`急用钱`、`赌气`、`借花献佛` 与【赊账】透支、`利滚利` 统一受同一上限约束（默认 `6` 层，持有《深海中的不明生物》提高至 `9` 层，超出上限每 `1` 层改为失去 `2` 点生命），同步更新中英双语状态与卡牌描述。

### `v0.2.8` (V25.8)
- **全部 7 张可收集【暗流】牌完成自动/手动分化，新增【涌流】专属触发奖励**：
  - **`冲拳` / Dash Punch**：自动打出造成 `4(6)` 点伤害；**手动打出**额外获得 `2(3)` 层【气泡】；**处于【涌流】状态时**，每次打出额外造成 `2(3)` 点伤害（涌流双发 `6(9)×2`）；
  - **`冷嘲热讽` / Snide Taunt**：自动打出造成 `3(5)` 点伤害（目标有负面时获 `1` 激怒）；**手动打出**先给予目标 `1(2)` 层【虚弱】再结算伤害与激怒，不再空打；
  - **`毒水吐沫` / Toxic Spit**：自动打出对所有敌人施加 `2(3)` 层【中毒】；**手动打出**额外获得 `4(6)` 点【格挡】；
  - **`蓄势` / Build Momentum**：自动打出获得 `1(2)` 点【格挡】；**手动打出**额外获得 `4(5)` 点【格挡】；**处于【涌流】状态时**，首次结算获得 `1` 点【能量】，实现真正意义上的“蓄势回能”；
  - **`试探` / Probe**：自动打出施加 `2(3)` 层【裹泡】；**手动打出**若拥有【气泡】额外施加 `1(2)` 层（不移除气泡）并抽 `1` 张牌；
  - **`踏浪步` / Wave-Step**：自动打出基础格挡微调至 `1(2)` 点，手动打出仍按本回合暗流触发次数额外 `+2(3)` 格挡（至多 `3` 次），全暗流三幕曲线稳居原版 `1.2~1.35x` 区间。
- **悬停说明补全至全库零遗漏**：
  - 全部生成《海藻》的卡牌、能力与遗物（`甩鞭！`/`海藻裹身`/`都给我安静！`/`街溜子`/`欢迎回来！`/`垃圾大扫除`/`死猪不怕开水烫`/`回马枪`/`海藻滋生`/`暗流涌动`/`海藻腮囊`/`深渊腮囊`）改用 `FromCardWithCardHoverTips<SeaweedCard>`，悬停即同步显示 **【暗流】【消耗】【格挡】** 说明；
  - 为 `讨债！` 补齐 **【斩杀】** 悬停说明，为全部提及格挡的非直接获盾卡牌/能力/遗物补齐 **【格挡】** 说明，并补全 `激怒`（【暗流】）、`裹泡`（【侵蚀】【连锁】【气泡】【激怒】）、`双响泡`（【气泡】）与 `催泪海泡`（【气泡】【爆泡】）的悬停提示。
- **高利贷【偿还】机制核验与收录补全**：
  - 将先古牌 `深海中的不明生物` 同步纳入高利贷检索池；经三幕实战模拟再次核验，保留被动与主动【偿还】均触发合并牌堆拉牌（每回合至多 `2` 次）且无无限循环风险。

### `v0.2.7` (V25.7)
- **全量补齐卡牌 / 能力 / 遗物 / 药水缺失的悬停标签说明**：
  - 统一通过 `SeapunkHoverTips` 组合词条，为全部 `22` 张【裹泡】牌及关联能力/遗物/药水自动附带 **【侵蚀】【连锁】** 悬停说明；
  - 为全部 `19` 张【高利贷 / 赊账】牌及关联能力/遗物/药水补齐 **【偿还】** 悬停说明；
  - 同步补齐全部【气泡】关联卡的 **【爆泡】** 说明，以及全部非海藻【暗流】关联卡/能力/遗物的 **【涌流】【追击】** 说明。
- **修复《社团残党》无限印泡漏洞**：
  - 修复携带《永不泄气》或打出《街斗》（不移除气泡地主动爆泡）及《双响泡》重放时，《社团残党》依然凭空返还一半气泡导致气泡越炸越多的 Bug；现改为仅在爆泡**实际移除气泡**时每移除 `2` 层返还 `1` 层。
- **五大流派三幕实战模拟对齐（收敛至原版角色 ~`1.2~1.35x` 合理强度区间）**：
  - **高利贷 / 主动偿还防无限循环**：保留主动偿还拉牌机制，单回合【偿还】拉牌上限由 `3` 调至 `2`；`翻账本`与`老赖意识`新增【消耗】防止 0 费反复倒腾弃牌堆刷盾；`老赖意识` 调为 `2(3)+2(3)×X` 盾 + 主动偿还 `1` 层；`利滚利` `3(4)×X`；`别打我了，我错了` `11(14)` 盾（赊账 `+2(3)` 盾 `+1(2)` 泡）；`我抽死你！` `10(13)` 伤（赊账 `+3(4)` 伤并抽 1）；`重踹` `12(15)` 伤；`偿还！` `8(11)+3(4)/层` + `1(2)` 激怒；`急用钱+` 同步 `+3` 费 / `+3` 债；`赌气` `5(8)` 盾 + 条件 `+1` 费；`讨债！` `20(24)+6(8)/层`；`汪洋大吐息` `5(7)×X` 伤 + `3(4)` 盾/层 + `1(2)×X` 泡；`护短` `3(4)` 盾（上限 `3` 次/回合）；`死猪不怕开水烫` `3(4)` 盾 + `4(5)` 全敌伤（上限 `3` 次/回合）；`黑心账本` `3` 盾 + `1` 临时力量（上限 `4` 次/回合）。
  - **气泡 / 爆泡**：`暗港扛把子` `1(2)` 力/爆泡；`表面功夫` 单次额外格挡上限 `10(14)`；`拿手好戏` `3(4)` 伤/层；`街斗` `10(14)` 伤 + `3(4)` 泡；`深海之下` 保底 `8(10)` 泡。
  - **暗流 / 涌流**：`海藻` `3(5)` 盾；`冲拳` `5(7)` 伤；`蓄势` `2(3)` 基础 + `4(6)` 手打；`鞭子连打` `+3(4)` 追击伤；`观海` `3(5)` 随机伤。
  - **裹泡 / 中毒**：`糊你一脸` `1(2)` 保底 + `2(3)` 转化；`潮汐` 回合初引爆调至 `1` 次（仍保留额外持续回合）。
  - **激怒（小幅补强二幕防端与曲线）**：`憋大劲` `8(11)` 盾；`皮糙肉厚` `5(7)` 盾；`回旋踢` `4(5)×4`；`别惹我` `8(10)` 伤。

### `v0.2.6` (V25.6)
- **高利贷【偿还】机制统一 & 牌堆合并检索**：
  - 每次偿还高利贷（回合初自动偿还或卡牌主动偿还）均从抽牌堆与弃牌堆合并池中取 `1` 张高利贷牌加入手牌（单边有牌必取该边，两边均有则合并均匀随机抽取，每回合至多 `3` 次）。
- **激怒 / 暗流终端平衡与稀有度对调（维持单人池 `24` 白 / `42` 蓝 / `27` 金）**：
  - **`旋风连环踢`（稀有 → 罕见）↔ `怒极反笑`（罕见 → 稀有）**：降低激怒核心终结技抓位门槛，规则改写型能力归入稀有位；
  - **`发疯` 金卡重做强化**：`1` 费【保留】【消耗】全敌无视格挡 `4(5)×4` 段，每造成 `1` 次伤害获 `1` 点力量（单次至多 `8(10)` 点）并额外获得 `2` 层【激怒】；
  - **`旋风小霸王`**：每触发 `3` 次暗流额外攻击 `1` 次（原 `2` 次，步长变量化）；
  - **`解压训练`**：新增单次上限（至多抽 `10` 张牌、获得 `10` 点能量）；
  - **`怒发冲冠`**：改为触发【激怒】后（兼容《现在，我生气了！》免耗首击）再耗 `1` 层【激怒】额外攻击 `2` 次。
- **动态【涌流】牌面标签 & 4 个新独立关键字**：
  - 手动打出暗流牌进入【涌流】时在战斗中实时挂载金色「涌流。」牌面标签，触发后自动移除；
  - 新增 **【侵蚀】【连锁】【偿还】【追击】** 4 个独立关键字悬浮说明框，同步精简重构全套 8 个关键字、35 个能力、105 张卡牌与遗物的中英双语描述；
  - 全库硬编码上限变量化（`护短`/`观海`/`踏浪步`/`潮汐`/`旋风小霸王`/`解压训练`），全面统一原版 STS2 牌堆动词规范（放入抽牌堆 / 放到抽牌堆顶部 / 加入抽牌堆 / 返回手牌），消除“透支”“洗入”等口语化或不统一表述。

### `v0.2.5` (V25.5)
- **「毒水裹泡」升级为 60fps GPU 液气分层着色器（Bottom Flowing Venom Liquid + Upper Rising Toxic Gas）**：
  - **下层 · 2.5D 翡翠流动毒液**：升级三谐波对向推进波浪、波峰碎沫高光、横向伸展的水下流体焦散光纹与 5 组水内升腾微泡，同时外沿精准贴合球壁，中毒层数越高液位越深；
  - **界面 · 蒸腾桥接与动态追高气泡**：毒液表面持续升起蒸腾雾带，毒气泡粒子实时追踪当前动态液位，从起伏波面直接向上冒出；
  - **上层 · 域扭曲 fBM 上升酸绿毒气**：以冷调青绿毒液对比暖调酸绿毒气，通过三阶域扭曲 fBM 与烟丝脊线在球内上半腔室实时翻涌升腾并沿穹顶弯弧散开；后景浓密立体、前景仅在球壁与穹顶保留轻盈缭绕毒丝并对怪物中心留白，确保怪物清晰锐利不浑浊。

### `v0.2.4` (V25.4)
- **「毒水裹泡」底部液面升级为 60fps GPU 实时流动着色器（2.5D Flowing Venom Liquid Shader）**：
  - 彻底替换原静态贴图旋转方案，改为 Godot `ShaderMaterial` 逐像素实时渲染真流动液体：
  - **真 2.5D 立体浸泡**：后景液面波纹从怪物身后穿过、前景高光波峰贴着怪物身前包覆，形成清晰透明的立体椭圆形水面顶面；
  - **连续传播波浪 + 内部流体光纹**：正反向双波实时推进、内部翡翠焦散水纹流动与水中升腾微泡；
  - **动态液位与受击翻涌**：液位随敌方中毒层数平滑抬升，新增中毒注入或侵蚀跳伤时波浪自动加速翻涌、闪烁后平复。

### `v0.2.3` (V25.3)
- **重做「毒水裹泡」清透翡翠视觉特效（Crystal-Clear Emerald Toxic Encase）**：
  - 彻底移除原本遮挡怪物中心的发灰雾层，新增独立纯白高光**翡翠玻璃水膜**与深邃低透背景水体，让怪物轮廓 100% 锐利清晰；
  - 结合**底部晃动清透翡翠毒液池**（带高光液面弯月线，随呼吸与侵蚀实时摇晃并上冒荧光毒气泡）与**球壁内侧锐利翡翠毒液流丝**（中心完全留白），消除浑浊泥绿感。

### `v0.2.2` (V25.2)
- **高利贷【以债养债】统一主动与自动还债检索**：
  - 移除“仅限回合初自动还债才触发第 1 次拉牌”的限制——现在无论**回合初自动偿还**还是**卡牌主动偿还**，本回合首次偿还即从抽/弃牌堆拉第 `1` 张高利贷体系牌入手，本回合累计偿还满 `3` 层再拉第 `2` 张（一次性还满 ≥ 3 层会完整连拉 2 张，每回合总上限仍为 `2` 次防无限）。
- **新增「毒水裹泡」三层视觉特效（Toxic Encase VFX）**：
  - **层 1 · 渐进染毒变色**：敌人同时拥有【裹泡】与【中毒】时，水球底层水体、水膜、水压环、焦散光纹与上升微气泡随中毒层数平滑过渡至荧光酸液绿并加速翻涌（无论毒来自本家牌、药水还是多人队友均可无缝生效）；
  - **层 2 · 球内毒雾漩涡**：在透明水膜内部新增程序化正反双层旋涌毒雾，凸显“水泡内封有毒液”的立体感且不遮挡怪物与 UI；
  - **层 3 · 侵蚀跳伤与毒爆反馈**：补齐裹泡中间侵蚀连跳的实时收缩抽搐 + 酸绿闪光/微溅反馈，带毒裹泡首尾爆转为荧光酸绿（带毒斩杀多米诺连锁升级为紫绿双色毒爆 + 扩散毒雾）。

### `v0.2.1` (V25.1)
- **暗流防牌「前轻后重 / 手打权重拆分」（根治 0 费涌流白嫖过盾）**：
  - **`踏浪步` / Wave-Step**：基础 `2(3)` 格挡；**仅手动打出时**，本回合每触发 1 次暗流额外 `+2(3)` 格挡（上限 `3` 次）——0 费涌流白嫖降至 `4(6)` 盾，花 1 费手打三发合计 `10~12 / 15~18` 盾；
  - **`蓄势` / Build Momentum**：基础 `3(4)` 格挡，去掉“涌流自动加盾”，改为**仅手动打出时**额外 `+5(7)` 格挡——0 费涌流白嫖降至 `6(8)` 盾，花 1 费手打三发合计 `14(19)` 盾；
  - **`毒水吐沫` / Toxic Spit**：格挡微调至 `2(3)`（三发 `6(9)` 盾 + `6(9)` 群体中毒）；
  - **`观海` / Sea Watch**：格挡下调至 `2(3)` 且每回合最多触发 `3` 次（单张封顶 `6(9)` 盾/回合），伤害与首触发气泡保持不变。

### `v0.2.0` (V25)
- **暗流 / 涌流格挡健康收敛（保留涌流双发机制，三发总盾落回 15~24 合理区间）**：
  - **`踏浪步` / Wave-Step**：`3(5)` 格挡 + 本回合每触发 1 次暗流额外 `+1` 格挡（上限 `3` 次），涌流三发约 `15~18 / 21~24` 格挡；
  - **`蓄势` / Build Momentum**：`4(5)` 格挡，手动或涌流额外 `+2(3)` 格挡，涌流三发 `18(24)` 格挡；
  - **`毒水吐沫` / Toxic Spit**：`3(4)` 格挡 + 全敌 `2(3)` 中毒；
  - **`观海` / Sea Watch**：升格稀有（金卡），每次暗流随机打 `4(6)` 伤并获 `3(4)` 格挡（格挡每回合最多触发 `4` 次）。
- **稀有度错位精准对调（5 升 5 降，维持单人池 `24` 白 / `42` 蓝 / `27` 金精确配比）**：
  - 升格：**`急用钱`**（白 → 蓝）、**`隐忍` / `可回收垃圾？` / `死猪不怕开水烫` / `观海`**（蓝 → 金）；
  - 下放：**`敲闷棍`**（蓝 → 白，微调至 `7(10)` 伤 + `2(3)` 气泡 + `1(2)` 虚弱）、**`垃圾大扫除` / `街斗` / `猛踹！` / `深海之下`**（金 → 蓝，其中 `深海之下` 改为升级减费 `2(1)` 且保底 `12(14)` 气泡）。
- **5 张弱势金卡抢救 & 2 张过强蓝卡微调**：
  - **`潮汐` / High Tide**：降至 `2(1)` 费并新增「你的裹泡额外持续 `1` 回合（回合末爆炸后层数减半）」（当回合已挂裹泡同步延寿），不再绑死《麻烦事缠身》；
  - **`海怪！` / Sea Monster!**：新增全敌保底 `4(6)` 层裹泡，有气泡时再清空全部气泡追加等量全体裹泡，升级减费 `2(1)`，0 气泡不再卡手；
  - **`暗港扛把子` / Harbor Boss**：降至 `1` 费；
  - **`永不泄气` / Never Deflate**：基础降至 `1` 费，升级获得【固有】；
  - **`发疯` / Go Berserk**：新增无视敌人格挡，升级力量上限提至 `6` 点；
  - **`咬牙切齿` / Grit Your Teeth**：补回【消耗】，升级改为 `3` 激怒并抽 `3` 张牌；**`赌气` / Out of Spite** 条件回能微调为 `1(2)` 点。

### `v0.1.1` (V24.4)
- **修复抽牌堆/弃牌堆角标不同步 Bug**：修复往牌堆生成《海藻》后未触发飞牌预览导致牌堆角落数字角标偏少（例如抽牌堆实际 5 张、角标显示 3 张）的问题。
- **高利贷过牌与定向检索补强**：
  - 新增罕见技能牌 **`翻账本` / Flip the Ledger**（`1(0)` 费【赊账】，升级获得【保留】）：单窗口合并检索抽牌堆与弃牌堆中 `1` 张其他【赊账】或【高利贷】相关牌加入手牌（排除同名卡防自循环），全卡池增至 `105` 张；
  - **`我抽死你！` / Slap You Senseless!** 调整为 `14(18)` 点伤害，透支时额外造成 `4(6)` 点伤害并**抽 `1` 张牌**，补齐高利贷第一幕白卡过牌。

### `v0.1.0` (V24.3)
- 完整实装 **海洋混混 / The Seapunk** 角色、104 张卡牌、9 件遗物、3 瓶药水、35 种状态/能力及中英双语本地化。
- **V24.3 平衡与体验修订**：
  - 修复《撒酒疯》在 0 激怒时未结算主动偿还高利贷的问题；
  - 平衡暗流与高利贷体系格挡上下限，为《踏浪步》增加实时动态格挡预览，将《老赖意识》优化为单次格挡结算；
  - 全面规范中英文官方尖塔风格词条与核心机制说明框。

---

## ⚖️ 版权与使用声明 / License & Notice

- **Author / 作者**: 鸡块 (`Chicken Nugget`)
- **License**: **All Rights Reserved** — 详见 [LICENSE.txt](./LICENSE.txt)。
- 本模组仅供《杀戮尖塔 2》个人游玩使用，**不开源**。未经作者书面许可，禁止对 `Seapunk.dll` 进行反编译/逆向，禁止解包或复用 `Seapunk.pck` 中的美术、特效、音效与本地化资源，禁止二次打包分发，也禁止借助 AI 工具逆向、提取或复刻本模组的实现代码与资产技法。
- *Slay the Spire 2* and its original IP belong to **Mega Crit**. This is an unofficial, non-commercial fan mod created in accordance with the [Mega Crit Fan Content Policy](https://megacrit.com/content-policy/).
