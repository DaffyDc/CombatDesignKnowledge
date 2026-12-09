# 07 一条近战闭环

[返回目录](README.md)

这一章把前面的零件按一个顺序接上。做完之后，第三人称模板里可以打出一段两击连段：窗口打开前按下的那一次，或窗口开着时按下的那一次，会进入第二击；窗口结束之后再按不会补刀。每一击对同一个人只结算一次，受击按四个方向播，收招结束回到待机。

先做单机。权威检查留在 `ApplyHit` 的入口，默认 PIE 下自己就是服务器。

## 你要有的资产

| 资产 | 名字 | 要点 |
| --- | --- | --- |
| 输入动作 | `IA_Attack` | Bool，点按绑 Started |
| 映射上下文 | `IMC_Combat` | 左键和手柄肩键都指向它 |
| 接口 | `BPI_Damageable` | `CanBeHit`、`ApplyHit` |
| 接口 | `BPI_MeleeSource` | 窗口、提交、连段 |
| 通知状态 | `ANS_MeleeWindow` | Begin / Tick / End 发消息 |
| 通知状态 | `ANS_ComboWindow` | Begin / End 发消息 |
| 单帧通知 | `AN_AttackCommit` | Branching Point，发 `AttackCommit` |
| 结构体 | `S_AttackRow` | 蓝图结构体，直接作为数据表行类型 |
| 数据表 | `DT_Attacks` | 至少两行：`Light_01`、`Light_02` |
| 蒙太奇 | `AM_Light` | 段落 `S1`、`S2`，插槽 `DefaultSlot` |
| 角色 | 模板角色的子蓝图 | 实现两个接口。用子蓝图，避免直接改模板到无法对照 |

`S_AttackRow` 至少这些字段：`Montage`、`Section`（Name）、`Damage`（Float）、`PoiseDamage`（Float）、`StaminaCost`（Float）、`TraceRadius`（Float）、`HitStop`（Float）、`Knockback`（Float）。

蒙太奇上的色条：

```text
S1:  [起手][Commit 点][ANS_MeleeWindow][ANS_ComboWindow][收招]
S2:  [起手][Commit 点][ANS_MeleeWindow][收招]
```

`S1` 的连段窗口 End 若没有接到下一击，蒙太奇自然播完。接到了就 `Montage Jump To Section` 到 `S2`。

## 角色上的变量

| 变量 | 类型 | 初始值 | 谁来改 |
| --- | --- | --- | --- |
| ComboIndex | Integer | 0 | 成功进入下一击时加一，收招或超时归零 |
| AttackSerial | Integer | 0 | 每次真正播刀加一 |
| bTracing | Boolean | false | 检测窗口 |
| bComboWindow | Boolean | false | 连段窗口 |
| bInputBuffered | Boolean | false | 窗口打开前记下的一次按键 |
| bCommitted | Boolean | false | 这一刀是否已扣资源、不可取消 |
| bAttacking | Boolean | false | 从开播到蒙太奇真正结束 |
| ActiveSerial | Integer | 0 | 当前这一刀的序号，结束回调用来丢掉过期调用 |
| bMontageHandoff | Boolean | false | 换播另一段蒙太奇时，让旧的结束回调不要清状态 |
| HitActors | Actor 数组 | 空 | 检测窗口 |
| LastBase / LastTip | Vector | 0 | 检测 Tick |
| CurrentRow | `S_AttackRow` | 空 | `StartAttack` 读表后写入 |
| Stamina | Float | 100 | `AttackCommit` 扣除 |
| Poise | Float | 100 | 受击扣除，延迟后回复 |

蒙太奇结束回调是另一条白线，读不到 `BeginSwing` 里的局部变量。真正开始播一段新蒙太奇时，把 `AttackSerial` 加一写进 `ActiveSerial`。回调第一行若发现序号已经变了，就直接返回。同一段蒙太奇里 `Jump To Section` 不会触发这个回调，序号不用为了跳段落而增加。

## 门槛

`CanAttack` 是纯查询函数，返回布尔。全部为真才返回真：

- 活着。
- 没有 `State.CC.Stun` 这类控制标记。有标签系统之前，用一个 `bStunned` 布尔也行，但只留这一处。
- `Stamina` 大于或等于这一行的 `StaminaCost`。
- 不在攻击中，或正处于连段窗口。
- 武器引用有效。

函数内部不改这些变量。

## StartAttack

玩家的 `IA_Attack Started` 和 AI 的攻击意图都调用它。

```text
StartAttack
  若 bComboWindow
      若 CanAttack：ConsumeCombo()
      否则：什么也不做
      返回
  若 bAttacking
      bInputBuffered = true
      返回
  若 CanAttack 为假：返回
  BeginSwing(从 0 开始)
```

窗口还没开时只记住一次，窗口一开始就消费。窗口已经开着时，`StartAttack` 直接接下一击。若要更严的手感，把 `bAttacking` 那一支删掉，窗口外的按键直接丢掉。

`BeginSwing(NewIndex)`：

```text
从 DT_Attacks 取出这一下的行，失败则打印并返回
CurrentRow = 这一行
ComboIndex = NewIndex
bAttacking = true
bCommitted = false
bInputBuffered = false
正在播放的蒙太奇就是这一行的 Montage：
    Montage Jump To Section(这一行.Section)
否则：
    若已经有蒙太奇在播：bMontageHandoff = true
    Montage Play(这一行.Montage)
    返回值为 0：打印 slot，清掉 bMontageHandoff 和 bAttacking，返回
    AttackSerial = AttackSerial + 1
    ActiveSerial = AttackSerial
    需要从指定段落开始时再 Jump To Section
```

`ConsumeCombo`：

```text
下一序号 = ComboIndex + 1
没有下一行：让当前蒙太奇播完，返回
有下一行：BeginSwing(下一序号)
```

两击教学用同一段 `AM_Light` 的 `S1` 和 `S2`，第二击只走 `Jump To Section`。`Jump To Section` 不会结束蒙太奇，也不会触发 Interrupted。再次 `Montage Play` 才会先停掉同组里正在播的蒙太奇，结束回调会在 `Play` 返回之前同步走进来。换播另一段资产时才需要 `bMontageHandoff`：回调看到它为真，就清掉这个布尔并返回，不要把刚开始的下一刀一起清掉。

状态要在 `Play` 或 `Jump` 之前写好。这两个节点会同步触发通知，以及上一段蒙太奇的结束回调。若等它们返回后再把 `bCommitted` 设回假，会把跳段瞬间已经发生的 Commit 冲掉。

## 通知接到接口

`ANS_MeleeWindow` 的 Begin / Tick / End 分别发 `MeleeWindowBegin`、`MeleeWindowTick`、`MeleeWindowEnd`。`ANS_ComboWindow` 同理。`AN_AttackCommit` 发 `AttackCommit`。

角色实现：

`AttackCommit`：若 `bCommitted` 已是真，返回。否则设为真，扣除 `CurrentRow.StaminaCost`。起手阶段被闪避取消时还没走到这里，不扣体力。

`MeleeWindowBegin`：按第 5 章打开检测、清空 `HitActors`、记录插槽位置。

`MeleeWindowTick`：按第 5 章沿刀刃扫掠。命中后调用本地函数 `DealHit`。

`MeleeWindowEnd`：关掉 `bTracing`。允许重复调用。

`ComboWindowBegin`：

```text
bComboWindow = true
若 bInputBuffered 且 CanAttack
    bInputBuffered = false
    ConsumeCombo()
```

先把窗口布尔设为真，`CanAttack` 才允许「正在攻击」的这一下通过。

`ComboWindowEnd`：

```text
bComboWindow = false
bInputBuffered = false
```

窗口结束只丢弃没接上的那一次，不再出刀。跳到 `S2` 时，`S1` 的窗口 End 会跟着触发，把 `S1` 的窗口布尔关掉。`S2` 以后靠自己的通知再打开检测。

蒙太奇结束（Completed 和 Interrupted 都绑）：

```text
若 bMontageHandoff
    bMontageHandoff = false
    返回
bAttacking = false
bCommitted = false
bComboWindow = false
bInputBuffered = false
MeleeWindowEnd()
ComboIndex = 0
```

这条回调只在整段蒙太奇播完，或被 `Stop`、被另一段蒙太奇顶掉时进来。受击里的 `Stop Anim Montage` 会走进来，检测因此一起关掉。

## DealHit

```text
DealHit(Hit)
  目标无效或就是自己：返回
  目标已在 HitActors 中：返回
  对目标发 CanBeHit 消息，拒绝则返回
  把目标放进 HitActors
  发 ApplyHit 消息，传入 CurrentRow.Damage、PoiseDamage、Hit、自己、Knockback、HitStop
```

先占位再结算。`ApplyHit` 里面如果把对方打死并播放击飞，不应当让这一帧的后续采样再结算同一个人。

## 受击方 ApplyHit

实现在 `BPI_Damageable` 上，教学期可以就写在同一个角色蓝图里，这样两个 PIE 窗口可以互打。

```text
ApplyHit
  若有 Authority 的检查位：单机先直接通过
  若处于无敌：返回
  扣血。血量到 0 就进死亡，死亡里关检测、停蒙太奇
  扣韧性 Poise
  计算四方向
  若这次没有超韧性并且身上有霸体：只扣血，不播受击蒙太奇
  否则播对应方向的受击，并在攻击者身上做短顿帧
  按 Knockback 给一个短暂的位移，根运动受击则把击退做进受击蒙太奇
```

四方向，在受击者身上算：

```text
ToAttacker = Normalize(Attacker.Location - Victim.Location)，Z 设为 0
ForwardDot = Dot(Victim.Forward, ToAttacker)
RightDot = Dot(Victim.Right, ToAttacker)
ForwardDot 的绝对值大于或等于 RightDot 的绝对值时：
    ForwardDot > 0 → 攻击者在身前 → 播前受击
    否则 → 播后受击
否则：
    RightDot > 0 → 攻击者在右侧
    否则 → 在左侧
```

点积（Dot）大于 0 表示两个方向夹角小于 90 度。攻击者站在身前时，从受击者指向攻击者的向量和受击者面朝方向接近，ForwardDot 为正。

顿帧放在攻击者和受击者的 `Custom Time Dilation` 上，例如 0.05 倍速，时长用 `CurrentRow.HitStop`。到时用一个 Retriggerable Delay 或定时器调回 1。连续命中会刷新这次顿帧，不会叠出越来越长的暂停。不要用全局时间膨胀。

韧性：`Poise` 减到 0 以下就播受击并回满，否则只扣血。霸体是一个布尔或标签，在重击的 Active 窗口内打开，受击函数看到它就跳过受击蒙太奇。霸体不是无敌，血还是要扣。

无敌窗口用闪避蒙太奇上的 Notify State 开关。`CanBeHit` 看到无敌直接返回假，`DealHit` 不会把这个人放进 `HitActors`。窗口刚结束的同一刀如果还扫得到，可以再结算。若设计是「这一刀一旦被无敌躲过就作废」，才在拒绝时也写入 `HitActors`。这两种手感差一刀，先选第一种，躲早了仍会被扫到刀尾。

## 收招回到待机

正常播完 `S2`：蒙太奇结束回调清掉 `bAttacking` 和 `ComboIndex`。下一次 `StartAttack` 从 0 开始。

`S1` 窗口没接上：不要在窗口 End 里强制停蒙太奇，让收招播完，角色才站得稳。窗口 End 只负责决定接不接下一击。

被受击：受击方如果就是正在攻击的人，`ApplyHit` 里 `Stop Anim Montage`。停止会进 Interrupted 回调，把检测和连段状态清掉。否则刀已经被打断，检测还在扫。

## 验收

在 PIE 里逐条看。每一条不过就先修这一条，再看下一条。

1. 按住攻击键，只会出一刀，不会按帧重播。
2. 窗口内按第二下，进入 `S2`，并且 `S1` 的检测已经关掉。用调试绘制确认。
3. 窗口外按第二下，不会在收招刚结束时突然补一刀。若会，缓冲没有在窗口 End 被清掉。
4. 刀从敌人身上划过，伤害数字或打印只出现一次。停在敌人身上也不再连续扣。
5. 刀尖能打到人，刀柄附近的误伤范围和半径设置一致。
6. 从背后打，播的是后受击。
7. 把蒙太奇速率改成 0.5，检测色条覆盖的时间段里才有调试球。
8. 起手阶段用一个临时按键取消蒙太奇，体力不减少。Commit 点之后取消，体力减少。
9. 受击发生时攻击蒙太奇停住，调试球消失。
10. 打空，收招结束后 `ComboIndex` 回到 0，可以重新打出第一击。

## 接下去再加，仍然沿用这条线

- 闪避：新的输入动作、新的蒙太奇、一段无敌 Notify State。闪避在 `CanAttack` 之外单独有 `CanDodge`，起手阶段允许它打断，Commit 之后不允许。
- 弹刀：`DealHit` 里看命中组件，是武器就双方 Jump 到弹刀段落并关掉检测。
- 部位：`Hit Result` 的 `Bone Name` 查表得到倍率，乘到 `Damage` 上再送进 `ApplyHit`。
- 第二套连段：新的数据行和新的蒙太奇，`StartAttack` 不用改结构。
- 联机：`DealHit` 改到服务器执行，`ApplyHit` 里的扣血只在有权威时进行，受击蒙太奇和顿帧用 Multicast。

## 这一章结束时做一件事

按验收清单从第 1 条做到第 4 条。第 4 条不过，先不要调伤害数字。先确认 `HitActors` 在 Begin 清空、在第一次成功命中时写入、在 Tick 里被查询。
