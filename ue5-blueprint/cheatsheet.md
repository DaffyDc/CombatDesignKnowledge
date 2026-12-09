# 节点速查

[返回目录](README.md)

给已经读过一遍、正在改图的时候用。细节在对应章节。

## 攻击请求

```text
IA_Attack → Started
  → StartAttack
      窗口开着：CanAttack 则接下一击
      正在攻击：记下一次缓冲
      否则：CanAttack 则 BeginSwing(0)
```

点按只用 `Started`。`Triggered` 配合按住触发器会每帧进入。

## BeginSwing

```text
读数据表当前行，失败就打印返回
先写下 CurrentRow、ComboIndex、bAttacking，并把 bCommitted 和缓冲清掉
同一蒙太奇正在播：只 Jump To Section，序号不变
换一段新蒙太奇：先标记 bMontageHandoff，再 Montage Play，成功后序号加一
```

扣体力不在这里，在 `AttackCommit` 通知。

## 检测窗口

```text
Begin：bTracing = true，清空 HitActors，记录刀根刀尖，这一帧不扫
Tick：从上一帧采样点 Sphere Trace Multi 到这一帧，半径和段数读表
      忽略自己；已在 HitActors 中则跳过
      CanBeHit 通过后先写入 HitActors，再 ApplyHit
End：bTracing = false，可以重复调用
连段窗口 Begin：若已有缓冲且 CanAttack，接下一击
连段窗口 End：关掉窗口布尔，丢掉没接上的缓冲
蒙太奇真正结束或被 Stop：再调一次检测 End，并清掉攻击状态
换播新蒙太奇导致的结束回调：看到 bMontageHandoff 就返回
```

## 四方向

```text
ToAttacker = 归一化(攻击者位置 - 受击者位置)，Z = 0
|Dot(前, ToAttacker)| >= |Dot(右, ToAttacker)|
    前点积 > 0 → 前，否则 → 后
否则
    右点积 > 0 → 右，否则 → 左
```

## 受击入口

```text
无敌：CanBeHit 返回假，这一刀稍后仍可命中
霸体：扣血，不播受击蒙太奇
否则：扣血、扣韧性、播四方向、双方 Custom Time Dilation 做顿帧
死亡或受击：Stop Montage，让攻击方检测跟着 Interrupted 关掉
```

## 碰撞

- 新检测通道 `WeaponTrace`。
- 教学第一天：胶囊体 Block，先打通。
- 要骨骼名：胶囊体改 Ignore，物理资产 Block，武器网格 NoCollision。
- 环境火花用单独的对 WorldStatic 的短检测，不写入 `HitActors`。

## 数据住哪

| 数据 | 住哪 |
| --- | --- |
| 这一刀的临时状态 | 角色成员变量，窗口结束清掉 |
| 系数、半径、蒙太奇、顿帧 | 数据表或数据资产 |
| 函数里用一次的中间量 | 局部变量 |
| 状态名 | Gameplay Tag，从项目设置里选 |
| 特效 | 软引用，放在攻击数据上 |

## GAS 对照

| 自己写的 | GAS |
| --- | --- |
| Stamina 变量 | 属性 + Cost 效果 |
| 眩晕布尔 | Blocked Tag |
| 直接减血 | 瞬间 Gameplay Effect，幅度 Set by Caller |
| 受击蒙太奇 | 受击能力 |
| 火花和顿帧 | Gameplay Cue |
| 动画通知 | 保留，改发 Gameplay Event |

## 类型转换

```text
Is Valid(Hit Actor)
  有效 → Cast To 目标类
           成功：用 As 引脚，这还是原来那个对象
           失败：对象在，类不对
  无效 → 没有目标
```

`Hit Actor` 才 Cast 到角色。`Hit Component` 是组件。谁都能挨打时用接口消息，不必 Cast 到每一种蓝图。整数和浮点用 `To Float`，那是新数值，没有失败引脚。

`Cast To` 包含子类，并给出能调用函数的新引脚。只要布尔、仍包含子类，用 `Class Is Child Of`。必须恰好是这个类、子类不算，用 `Get Class` 再 `Equal`。

## 先看这几个，再改数值

1. 按住攻击键是否只进一次 `Started`。
2. Anim Graph 是否有和蒙太奇同名的 Slot。
3. 速率减半后，通知间隔是否变长。
4. 调试球是否从上一帧连到这一帧，并且没打到自己。
5. `HitActors` 是否在第一次命中后包含目标。
6. 扣血的那条线是否只在权威端。
