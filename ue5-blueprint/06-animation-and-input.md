# 06 动画与输入

[返回目录](README.md)

玩家感觉到的「这一刀」，是输入时机和动画帧对上了。蓝图负责把按键翻译成一次攻击请求，把动画帧翻译成窗口。

## 动画蓝图里和战斗有关的两块

动画蓝图（Animation Blueprint）挂在骨骼网格上，里面有两张图：

- **Anim Graph** 决定这一帧骨骼变成什么姿势。
- **Event Graph** 从角色那里拿速度、是否在空中、瞄准方向，写成动画变量。

状态机（State Machine）描述运动循环：待机、走、跑、坠落。攻击不要做成和移动平级、靠布尔硬切的一整个状态，除非这是一套完全接管全身的动作。攻击用蒙太奇（Anim Montage）播在插槽（Slot）上，播完回到状态机。

蒙太奇能出现在角色身上，Anim Graph 的最终姿势附近要有对应的 Slot 节点。第三人称模板通常是：

```text
状态机 → Slot 'DefaultSlot' → Output Pose
```

没有这颗 Slot 时有两种现象。蒙太奇资产自己没指定 Slot，`Montage Play` 返回 0。资产上写了 Slot，但 Anim Graph 没有采样这个名字，返回值大于 0，人却不动。攻击「有逻辑但人不动」时先看返回值，再对这两个名字。

上半身攻击、下半身继续跑，用 `Layered Blend Per Bone`：下半身走状态机，上半身走 Slot。分层之后，检测插槽仍跟着上半身的武器骨骼，窗口逻辑不用改。

## 蒙太奇

一段攻击蒙太奇至少分成这些段落（Section），名字用 Name，和数据表一致：

| 段落 | 玩家能做什么 | 检测 |
| --- | --- | --- |
| Windup 起手 | 可以被闪避取消，通常还没扣资源 | 关 |
| Active 有效 | 一般不能取消 | 开 |
| Combo 连段窗口 | 接下一段的输入 | 关 |
| Recovery 收招 | 吃控制，不接输入，或只接闪避 | 关 |

段落之间用蒙太奇自己的连线决定默认下一节，也可以由蓝图 `Montage Jump To Section` 跳转。连段成功时跳到下一段的 Windup 或直接跳到下一段 Active，看动画怎么剪。

播放：

- `Montage Play`：传入蒙太奇、播放速率。返回长度。
- `Montage Jump To Section`：连段和被弹刀时用。
- 绑定 `On Montage Ended` 或按蒙太奇结束事件：无论正常播完还是被打断都要关掉窗口、清掉缓冲状态。
- 播放速率改的是这一次实例。想做「重武器更慢」，优先在数据里给速率，不要去改蒙太奇资产默认值把所有使用者一起改了。

根运动（Root Motion）会让动画里的位移真正推动胶囊体。开启根运动的攻击，击退和前冲不要再在蓝图里加一份位移，两份叠在一起会滑步或穿人。根运动攻击的命中位置以胶囊体实际到达的地方为准，检测仍然读武器插槽。

## 通知：窗口画在动画上

动画通知（Anim Notify）标在蒙太奇的某一帧上。它跟着动画走，改播放速率时窗口一起缩放。用 Delay 写死 0.3 秒去对齐某一帧，速率一调就全偏了。

两种：

- **Anim Notify**：单帧。适合 `AttackCommit`（从此不可取消）、脚步、播放音效、跳段落。
- **Anim Notify State**：一段时间，有 Begin、Tick、End。适合武器检测和连段输入窗口。

自己建蓝图，父类选 `AnimNotify` 或 `AnimNotifyState`。在 `Received Notify`（或 Begin / Tick / End）里拿到 `Mesh Comp`，用 `Get Owner` 得到角色，再对角色发接口消息。通知资产不 Cast 到具体角色。在通知里读武器插槽，检测就和这一次动画更新走在一起。若调试球比武器网格落后一帧，再把读位置挪到网格更新之后的 Tick 组（`Post Update Work`），检测仍然只在窗口开着时做。

连段跳转用的单帧通知，类型选 **Montage Notify** 里的 **Branching Point**。它在蒙太奇更新到这一帧时立刻执行，跳段落才来得及。普通通知会进队列，稍晚才处理，用来跳段落会看到闪一下旧姿势。检测用的 Notify State 保持普通类型。

在动画序列上加通知，所有用到这段序列的蒙太奇都会带上。只属于这一招的窗口，加在蒙太奇上。

窗口被打断时，在角色侧用蒙太奇 Interrupted 再关一次检测，见第 4 章。通知 End 负责正常路径，Interrupted 负责被受击、被死亡、被新技能掐掉的路径。

## 增强输入

UE5 的输入是 Enhanced Input。三份资产：

- **Input Action** `IA_Attack`：一个动作的语义，和键盘鼠标还是手柄无关。值类型选 `Digital (bool)`，攻击是「发生了一次」。蓄力条如果要读按住的时间，用动作上的 Trigger 和 Started / Completed 的时间差，不必改成轴。
- **Input Mapping Context** `IMC_Combat`：把按键绑到动作上。左键、手柄右肩都可以映射到同一个 `IA_Attack`。
- **触发器 Trigger**：决定怎样算完成。`Down` 表示按住期间成立；`Pressed` 表示按下那一下；`Hold` 表示按住超过阈值；`Tap` 表示快速点按。

在玩家控制器或角色的 `BeginPlay` 里，本地玩家才加映射：

```text
Get Player Controller
  → Get Local Player Subsystem (Enhanced Input)
  → Add Mapping Context (IMC_Combat, Priority)
```

服务器上的代理角色没有本地玩家，这个节点会空，先做 `Is Locally Controlled` 分支。

事件图表里右键可以放下 `Enhanced Input Action IA_Attack`。它有五条执行线：

| 引脚 | 何时进入 | 攻击键该不该用 |
| --- | --- | --- |
| Started | 这次触发的第一帧 | 点按攻击绑这一条 |
| Ongoing | 条件还在评估，尚未成立 | Hold 没按够的那一段时间 |
| Triggered | 条件成立 | 默认的 Down 行为下，按住期间每帧都会进 |
| Canceled | 这次触发失败 | Hold 没到时间就松开 |
| Completed | 这次触发收束 | Down 行为下就是松开按键 |

新建的布尔型 Input Action 如果没有额外触发器，按住期间视为一直成立，和加上 `Down` 触发器相同。点按攻击绑 `Started`。绑在 `Triggered` 上时，按住的每一帧都会走进 `StartAttack`，连段序号会自己往上跳，蒙太奇也会每帧重播。

蓄力要先定「何时算出这一刀」：

- 松开时按按住时长打出：保持默认 Down 行为。`Started` 记录开始时间并进入蓄力动作，`Completed` 用两个时间戳的差选择段落。
- 必须按住达到阈值才算蓄力，提前松开则取消：给动作加上 `Hold` 触发器。`Ongoing` 是还没到时间，`Triggered` 是刚到时间的那一帧，`Canceled` 是提前松开，`Completed` 是达到之后再松开。
- 必须蓄满并且在松开的那一帧打出：用 `Hold And Release`。松开时才会进 `Triggered`。

## 输入上下文的优先级

`Add Mapping Context` 的优先级数字更大的先处理。打开菜单时加一个更高优先级的 `IMC_Menu`，并让它消耗鼠标键，游戏里的 `IA_Attack` 就收不到这下点击。关掉菜单时 `Remove Mapping Context`。

死亡、对话、硬直不一定要换一整套上下文。`CanAttack` 看标签就够了。换上下文适合「这套按键的含义整个变了」，例如从战斗变成驾驶。

## 缓冲

玩家会在连段窗口打开前几十毫秒就按下一次。缓冲负责记住这次请求。

缓冲记的是「还有一次想出刀」，不是把输入事件本身存起来。第 7 章用的规则是：

- 连段窗口已经开着：这一下直接接下一击。
- 还在攻击、窗口还没开：记下一次。窗口 Begin 时若 `CanAttack` 仍通过，立刻接下一击。
- 窗口 End 时丢掉还没消费的那一次，收招结束后不会补刀。

窗口 Begin 消费之前先走 `CanAttack`。这时已经眩晕的话，缓冲作废。若希望手感更严，就只在窗口开着时接受按键，攻击前半段的按键直接丢掉。

同一帧里不要既 `Jump To Section` 又 `Montage Play` 一个新资产，除非这一击本来就是另一段蒙太奇。同一套连段优先用同一蒙太奇的不同段落，融合由蒙太奇内部完成。

## 输入和动画怎么对上

可以按这个顺序在 PIE 里验证，不必先做伤害：

1. 按一下，`Started` 打印一次。按住不放，不再连续打印。
2. `Montage Play` 之后角色真的在动。不动就看 Anim Graph 有没有 `DefaultSlot`。
3. 通知 Begin 和 End 各打印一次，帧位置和蒙太奇上画的色条一致。
4. 在窗口打开前按下一击，窗口一开始就接上；窗口结束后再按，不会补刀。
5. 把蒙太奇速率改成 0.5，窗口打印之间的间隔大约变成两倍。间隔不变，说明你在用 Delay 而不是通知。

## 这一章结束时做一件事

复制第三人称模板的 `IA_Jump` 做一份 `IA_Attack`，映射到鼠标左键，触发器保持按下即触发的默认设置。在角色里只绑定 `Started`，打印 `attack`。按住左键超过一秒，屏幕上应该只出现一次。若按住期间一直刷，说明绑到了 `Triggered`。
