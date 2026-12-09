# 08 GAS：策划要认的零件

[返回目录](README.md)

Gameplay Ability System（游戏能力系统，GAS）是引擎自带的一套战斗框架，插件名是 Gameplay Abilities，默认不一定开启。项目一旦用它，第 7 章里那些「自己写的体力、冷却、眩晕布尔、扣血」就改由 GAS 的数据承担。蓝图仍然在，只是蓝图变成能力图和效果资产，而不是在角色事件图表里从零搭规则。

这一章帮助你看懂程序已经搭好的 GAS，并把蒙太奇、窗口、系数填进正确的零件。它不包含从零实现属性同步的步骤。那部分是程序工作。

## 五个零件

| 零件 | 资产长什么样 | 策划主要填什么 |
| --- | --- | --- |
| Ability System Component，能力系统组件 | 挂在角色或 Player State 上的组件 | 一般不直接改组件本身，确认单位身上有它 |
| Attribute Set，属性集 | C++ 里声明的一组数值 | Health、MaxHealth、Attack、Stamina、Poise 的初值和上下限 |
| Gameplay Ability，能力 | 常是蓝图，父类 `Gameplay Ability` | 这一招的蒙太奇、消耗、冷却、激活条件、窗口里做什么 |
| Gameplay Effect，效果 | 数据资产 | 改哪项属性、改多少、持续多久、附带哪些标签、怎么叠加 |
| Gameplay Cue，表现提示 | 蓝图或通知 | 命中特效、音效、震屏。和数值分开复制 |

再加上第 3 章的 Gameplay Tag。GAS 用标签当语言：能力激活时给自己加上 `State.Combat.Attacking`，结束时去掉；眩晕效果授予 `State.CC.Stun`；其他能力把这个标签写进「有它就不能激活」。

## 一次攻击在 GAS 里怎么走

```text
输入
  → 能力组件 Try Activate Ability
  → 检查：必需标签、阻止标签、消耗、冷却、网络策略
  → 激活能力，提交消耗和冷却
  → 能力里播放蒙太奇并等待
  → 检测窗口命中
  → 对目标应用一个伤害 Gameplay Effect
  → 属性集里的 Health 变化
  → 广播 Gameplay Cue，各端播放特效
  → 能力结束，去掉激活时授予的标签
```

`Try Activate Ability` 失败是静默的，除非项目写了失败日志。手感上「按了没出刀」，先看阻止标签和冷却，再看蒙太奇。

能力上策划会反复碰到的字段：

- **输入从哪进来**：引擎自带的能力资产上没有 Enhanced Input 动作的插槽。常见接法是角色在 `IA_Attack` 的 `Started` 里通知能力组件「这个 Input ID 按下了」，或 `Send Gameplay Event` 一个标签。能力上的 Ability Triggers 监听的是这种 Gameplay Event，或「自己被加上某个标签」，用来接住这次请求。
- **Activation Owned Tags**：激活期间自己身上有哪些标签。
- **Activation Required / Blocked Tags**：目标或自己必须有、不能有的标签。眩晕、死亡、出手中，都用阻止标签表达。
- **Cost Gameplay Effect**：消耗，通常是瞬间扣体力的效果。
- **Cooldown Gameplay Effect**：冷却。持续时间内授予 `Cooldown.Dodge` 这样的标签，同一标签还在就不能再放。
- **Net Execution Policy**：这一招在哪一端执行。本地预测的普攻和只在服务器算的范围伤害，策略不同。看到「我这边打中了、对方没有」时，把这个字段和效果的复制策略一起给程序看。

## Gameplay Effect 怎么读

一个效果资产回答「对属性做什么」。

- **Duration**：Instant（瞬间，例如伤害）、Has Duration（有时长，例如中毒）、Infinite（一直在，直到被移除，例如光环、装备）。
- **Modifiers**：目标属性、运算方式、幅度。运算有加、乘、覆盖。幅度可以是固定值、曲线、调用者传入（Set by Caller）、或基于某项属性。
- **Set by Caller**：释放时把这一刀的系数塞进效果，而不是做一堆只差一个数字的效果资产。数据表里的 `Damage` 从这里进去。
- **Granted Tags**：效果存在期间目标身上多出来的标签。眩晕、减速、霸体都可以是「一个效果加上一个标签」。
- **Stacking**：叠加方式。按来源分开叠、按目标叠、叠满之后刷新还是替换。中毒每层独立计时，就不要和「刷新持续时间」的减速用同一套叠加类型。
- **Period**：周期效果，例如每 0.5 秒跳一次伤害。

即时伤害效果在权威端应用。客户端看到的掉血来自属性复制。表现不要绑在「本地自己减血」上，否则别的玩家看不到你的受击特效。表现走 Gameplay Cue。

## 和动画窗口的关系

引擎自带的能力任务是 `Play Montage and Wait`。它的执行线是播完、开始混出、被打断、被取消。它不会在某个通知帧单独拉出一条线。检测窗口仍然画在蒙太奇的 Notify State 上。

通知里 `Send Gameplay Event`，事件名是一个标签，例如 `Event.Montage.MeleeWindow.Begin`。能力里用 `Wait Gameplay Event` 接住这个标签，再开检测。窗口留在动画上，能力图只处理接到事件之后做什么。有的项目另外提供「Play Montage and Wait for Event」，那是项目自己的任务节点，不是引擎默认节点。

消耗配在能力的 Cost 效果上，真正扣除发生在图里调用 `Commit Ability` 的那一刻。激活前的检查仍会确认体力够不够。把 `Commit Ability` 放在 Commit 通知对应的 Gameplay Event 之后，起手被取消就不会扣。这和第 7 章把扣体力放在 `AttackCommit` 是同一件事。

## 标签字典是设计文档

在项目里维护一张表，和 `DefaultGameplayTags.ini` 保持一致。每一行写：谁加上它，谁因为看到它而拒绝动作，它被谁移除。

```text
State.CC.Stun
  加上：眩晕 Gameplay Effect 的 Granted Tags
  阻止：所有带这个标签为 Blocked 的攻击和闪避
  移除：效果结束或被净化效果移除

State.Combat.HyperArmor
  加上：重击能力在有效帧授予，或由窗口事件加上
  效果：受击能力仍结算伤害，但不激活受击蒙太奇能力
  移除：窗口结束事件

Cooldown.Attack.Light
  加上：轻击冷却效果
  阻止：轻击能力自身
  移除：效果到期
```

新控制类型先加标签和一行说明，再做效果资产。在单个能力蓝图里写一个只服务这一招的布尔，其他能力看不见。

## 表现和数值分开

Gameplay Cue 的名字也是标签，习惯用 `GameplayCue.` 前缀，例如 `GameplayCue.Hit.Slash`。伤害效果应用成功时触发它。Cue 的蓝图里播粒子、音效、相机震动。

这样做的原因：预测的客户端可以先播 Cue，服务器否决这次命中时再把预测收回。数值始终以服务器属性为准。策划调特效时改 Cue，调伤害时改效果幅度或 Set by Caller 的系数，两边互不覆盖。

受击方向、部位倍率仍然是结算前的计算：在能力里根据 Hit Result 选出标签 `Event.Hit.Front` 和倍率，再把倍率 Set by Caller 进伤害效果，把方向标签交给受击能力。受击能力按标签选蒙太奇。

## 第 7 章的零件怎么迁

| 教学闭环里的东西 | 迁到 GAS 之后 |
| --- | --- |
| `Stamina` 成员变量 | 属性集里的 Stamina，Cost 效果去扣 |
| `CanAttack` 里的眩晕布尔 | 能力的 Blocked Tags |
| 连段冷却 | Cooldown 效果，或仍由蒙太奇窗口决定，二者挑一个主规则 |
| `ApplyHit` 里直接减血 | 瞬间伤害效果 |
| 受击蒙太奇 | 一个受击能力，由 Gameplay Event 激活 |
| 顿帧和火花 | Gameplay Cue |
| `ANS_MeleeWindow` | 保留，里面改发 Gameplay Event |
| 数据表里的系数 | Set by Caller 的幅度 |

窗口、缓冲、沿刀刃扫掠、每刀对同一目标只命中一次，这些时序还在能力蓝图里。GAS 不替你决定刀有多长。

## 打开一个现成能力时先看哪里

1. 它的标签：激活时加上什么，被什么阻止。
2. Cost 和 Cooldown 指着哪两个效果。
3. 蒙太奇任务：播完、混出、打断、取消各做什么。窗口是不是由另一颗 `Wait Gameplay Event` 接住。
4. 命中之后应用哪一个效果，幅度是不是 Set by Caller。
5. Cue 标签是哪一个，特效是不是写在 Cue 里而不是写在伤害效果里。

这五项能对上，这招就可以调。对不上时把资产名和这五项的截图给程序，比描述「有时打不出伤害」快。

## 这一章结束时做一件事

如果当前项目没开 GAS，把插件窗口里 Gameplay Abilities 的位置找出来即可，不要在教学原型里为了练习去打开它再重写第 7 章。如果项目已经在用，挑一个现成的轻击能力，把上面五项写成五行笔记，标出系数住在数据表还是写死在效果里。
