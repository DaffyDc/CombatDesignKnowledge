# 05 角色、碰撞、检测

[返回目录](README.md)

命中感先是「打到了谁、打在哪、这一刀打过没有」。这一章把角色身上那几块碰撞，和武器扫掠怎么发出去说清楚。

## 角色身上有什么

`Character` 父类自带：

- **Capsule Component** 胶囊体：移动和「我被人挡住」用的碰撞。默认对象类型是 Pawn。
- **Mesh** 骨骼网格：动画在这上面播。网格默认常常不参与移动碰撞，避免和胶囊体打架。
- **Character Movement**：走路、重力、根运动的消费都在这个组件里。

策划还经常加上：

- 武器静态网格或骨骼网格，挂在手上的插槽（Socket）上。
- 一把用来检测的场景组件，例如箭头发在刀尖，只提供插槽，不参与碰撞。
- 可选的受击盒：几颗附加胶囊，代表头、身体、四肢，对象类型单独设。

`BeginPlay` 在这个实例开始游戏时走一次，用来缓存组件引用、加输入映射、绑委托。`EndPlay` 用来解绑。`Event Tick` 每帧走一次。战斗检测不要放在永远开启的 Tick 里：没在挥武器时也在扫，既费，又和动画姿势对不齐。

构造脚本在编辑器里移动 Actor 时会反复跑。用它按武器长度摆插槽是合适的。在构造脚本里 Spawn 一个不检查「是不是已经存在」的子 Actor，会在编辑器里越变越多。

## 碰撞的三个概念

每块碰撞体有：

- **对象类型 Object Type**：我是什么。Pawn、WorldStatic、WorldDynamic，或项目自定义的 Hurtbox、Projectile。
- **碰撞响应 Collision Response**：我和某种对象类型或某种检测通道相遇时，Ignore（忽略）、Overlap（重叠，不挡住）、Block（挡住）。
- **碰撞预设 Collision Preset**：上面两项的一套命名组合，例如 Pawn、OverlapAllDynamic、NoCollision。

另外有 **检测通道 Trace Channel**。射线和扫掠声明「我沿着 Weapon 通道问」，每个物体用自己对 Weapon 通道的响应来回答。检测通道和对象类型不是同一个列表。项目设置 → 碰撞里分别新建。

近战原型建议新开一条检测通道 `WeaponTrace`：

| 对方 | 对 WeaponTrace 的响应 | 原因 |
| --- | --- | --- |
| 角色胶囊体 | Ignore | 胶囊体包在身体外面，先打到它就拿不到部位 |
| 骨骼网格（物理资产） | Block | 用骨骼名做部位伤害 |
| 其他角色的武器 | Ignore 或 Block | 要弹刀就 Block，要穿过去打人就 Ignore |
| WorldStatic | Ignore | 环境命中另做一条短检测，避免地面吃掉这一刀 |

第一天如果还没有物理资产，可以让胶囊体对 `WeaponTrace` Block，先证明链路是通的。部位伤害加上去的那一天，把胶囊体改回 Ignore，改由网格回答。两层同时 Block 时，先碰到的是外面的胶囊体。

武器网格本身用 NoCollision 或只对可见性重叠。用武器网格去 Block 别人的胶囊体，会把对方推开，出现「刀比伤害先把人顶走」。伤害用查询式检测，位移用角色移动。

## 检测节点怎么选

都在白线上调用，属于不纯节点：

- `Line Trace`：无限细的一条线。子弹、地面检测。
- `Sphere Trace`：带半径的扫掠。拳、短刀、需要容错的攻击。
- `Capsule Trace` / `Box Trace`：更贴合武器体积。
- 名字里带 `Multi` 的一次返回所有命中。一刀打中两个人必须用 Multi。
- `By Channel` 用检测通道。近战用这个。
- `By Profile` 用预设。`By Object Type` 按对象类型问。

输入是世界空间的起点和终点。从上一帧插槽位置扫到这一帧插槽位置，这一帧刀移动的那一段空间才不会被跳过。只扫「当前刀的位置」上的一个球，快速挥砍会从人身上穿过去。

常用引脚：

- `Radius`：容错和武器粗细。太大会打到身侧和身后。
- `Actors to Ignore`：至少放上攻击者自己。双持或有召唤物时，把友方武器也放进去。
- `Trace Complex`：勾上之后对复杂碰撞（逐三角）查询，更准也更贵。有物理资产的部位判定通常不用复杂碰撞。
- `Draw Debug Type`：调试期用 For Duration。正式手感用一个 `bDebugTrace` 控制，提交前默认关掉。

返回的 `Hit Result` 里战斗会读：

- `Blocking Hit` 这次是否真的挡住。
- `Impact Point` 接触点，用来放火花和飘字。
- `Impact Normal` 接触法线。
- `Hit Actor` / `Hit Component` 打到谁、哪块组件。
- `Bone Name` 骨骼名，部位伤害和受击朝向都靠它。
- `Phys Material` 物理材质，金属和肉体可以换音效。

Overlap 事件（On Component Begin Overlap）适合持续体积：毒雾、拾取、预警圈。它不适合挥砍。重叠只在「进入」时告诉你一次，刀停在人身体里不会继续报，也没有沿轨迹的插值。

## 一次挥击的检测状态

这些变量放在攻击者身上，窗口结束就清。

| 变量 | 类型 | 作用 |
| --- | --- | --- |
| bTracing | Boolean | 窗口是否开着 |
| AttackSerial | Integer | 这一刀的序号，用来丢掉过期 Tick |
| LastBase | Vector | 上一帧刀根位置 |
| LastTip | Vector | 上一帧刀尖位置 |
| HitActors | Array of Actor | 这一刀已经结算过的人 |

`MeleeWindowBegin`：`bTracing = true`，清空 `HitActors`，把 LastBase / LastTip 设成当前插槽位置。第一帧只记录，不扫，避免用一个未初始化的零向量从世界原点扫过来。

`MeleeWindowTick`：若 `bTracing` 为假，直接返回。取当前刀根和刀尖。沿刀身分 2 到 4 段，每段做一次 `Sphere Trace Multi By Channel`，通道用 `WeaponTrace`，起点是上一帧该采样点，终点是这一帧该采样点。处理完所有命中后，把 Last 更新成当前。起点已经在目标体内时，命中结果的 `Start Penetrating` 为真，冲击点不可靠，这种结果跳过，等刀刃扫过边缘的那一帧再结算。

`MeleeWindowEnd`：`bTracing = false`，再清空数组。函数可重复进入。

对每个 Hit Actor：

1. `Is Valid`，并且不是攻击者自己。
2. 数组里已经有他，就跳过。这样同一次挥击不会因为每帧都扫到而打出四五下。
3. 发 `BPI_Damageable` 的消息 `CanBeHit`。对方拒绝则跳过。
4. 把对方加入 `HitActors`，再发 `ApplyHit`。先占位再结算，避免 `ApplyHit` 里的连锁再次走进同一次检测。

下一刀开始时清空数组，所以同一个人可以被连段的下一击再打到。这是「每击一次」和「每段窗口一次」。

## 刀有长度时沿刃采样

一个球扫刀柄，刀尖的伤害会空。一个巨大的球扫刀尖，会打到不该打的身后。

在武器上放两个插槽：`TraceBase` 靠近护手，`TraceTip` 在刀尖。每一帧取这两点的世界位置，在线段上取若干采样点，相邻帧的同一采样点之间做小球扫掠。段数按刀长和球半径定：相邻采样点的间距不要大于半径的两倍，这样沿刀刃的包络是连续的。

半径和段数放进 `S_AttackRow`，重武器和匕首不用同一套。

## 部位、弹刀、对墙火花

`Bone Name` 映射到部位：头、躯干、四肢。映射表用数据表，不要在蓝图里对每个骨骼名写 Branch。没配到的骨骼走默认部位。

要弹刀时，武器对 `WeaponTrace` 设为 Block，命中组件是武器就走弹刀分支：不进 `ApplyHit`，改为双方短暂停手、播火花。这个判断放在加入 `HitActors` 之前，并且按组件类型或标签区分，不要按「是不是某个武器蓝图类名」来 Cast。

对墙火花另做一条通道或在同一帧额外打一条对 WorldStatic 的短 Trace，长度只取刀尖附近。环境命中不写入 `HitActors`，也不调用受击接口。

## 这一章结束时做一件事

给武器网格加两个插槽。在 `MeleeWindowTick` 的临时版本里，用一个按键按下时做一次 `Sphere Trace By Channel`，`Draw Debug Type` 设为 For One Frame 或 For Duration。面对一个 Block 该通道的方块按键，确认能看到调试球体并且打印出 Hit Actor 的名字。再改成忽略自己：站在窄地方挥，不能打到自己的胶囊体。
