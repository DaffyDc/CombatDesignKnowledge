# 类型转换（Cast）

[返回目录](README.md)

蓝图里的类型转换节点叫 `Cast To`。它问一句：「这根引脚指向的对象，是不是目标类，或者目标类的子类？」

成功时，走成功执行线，输出引脚仍指向原来那一个对象，只是类型变成了目标类，于是能读写这个类特有的变量和函数。失败时走 `Cast Failed`，关卡里的对象保持原样。

整数和浮点之间的转换会造出一个新数值，放在最后一节，和 Cast 分开。

## 引脚类型，和对象真正的类

每根对象引脚都标着一个类。这个类决定图上能点出哪些节点。运行时，这根引脚可以指向这个类的实例，也可以指向它的子类。

第三人称模板里，继承关系是这样的：

```text
Actor
├─ Pawn
│  └─ Character
│     └─ BP_ThirdPersonCharacter
│        ├─ BP_Player
│        └─ BP_Enemy
└─ StaticMeshActor          关卡里放的立方体
```

`Get Owner`、命中结果里的 `Hit Actor`，引脚类型都是 `Actor`。Actor 上没有体力，也没有 `StartAttack`。要读 `BP_Player` 才有的变量，就 Cast 到 `BP_Player`。

| 运行时的对象 | Cast To Character | Cast To BP_Player | Cast To BP_Enemy |
| --- | --- | --- | --- |
| 玩家，类是 BP_Player | 成功 | 成功 | 失败 |
| 敌人，类是 BP_Enemy | 成功 | 失败 | 成功 |
| 精英，父类是 BP_Enemy | 成功 | 失败 | 成功 |
| 立方体 | 失败 | 失败 | 失败 |
| 引脚是空的 | 失败 | 失败 | 失败 |

往父类转，只要引用有效就会成功：`BP_Player` 本来就是 Character，也本来就是 Actor。往子类转才需要问。兄弟类之间会失败，玩家和敌人谁也不是谁的子类。

精英是 `BP_Enemy` 的子类时，`Cast To BP_Enemy` 成功，能用敌人父类上的变量。精英自己新增的变量，要 `Cast To` 精英那张蓝图才出现。

引脚已经是目标类型时，不必再 Cast。`Get Player Character` 返回的就是 Character，可以直接用角色移动。只有要读某个蓝图子类才有的变量时，才往那张蓝图 Cast。

## 为什么判断和转换放在同一个节点

蓝图引脚的类型在编辑时就定了。`Hit Actor` 是 Actor，从图上拉线时只能看到 Actor 的函数。就算运行时它确实是角色，编辑器也不会让你从这根 Actor 引脚上拉出 `Launch Character`。类型必须先收窄，节点才出现。

`Cast To Character` 把两件事做成一次：

1. 沿继承链问「这个对象能不能当作 Character 用」。能，就走成功；不能，就走 `Cast Failed`。这条白线就是判断。
2. 成功时给出 `As Character`。这根引脚的静态类型是 Character，角色函数从这里才能拉出来。

先做一个布尔「是不是角色」，再去调用角色函数，布尔改变不了原来那根引脚的类型。接下来还是要 Cast 一次，才能拿到 Character 引脚。两次询问里，后一次才真正让图变得合法。所以常用路径把判断和收窄放在一起：成功引脚上的对象引用一定是问过的，失败时根本没有这根 Character 引脚可用。

这也是继承想要的问法。精英的父类是 `BP_Enemy` 时，精英就应该走进敌人的受击。`Cast To BP_Enemy` 会成功。若判断的是「类名字符串完全一样」，每做一个子类就要把判断改一遍，父类上的逻辑也到不了子类。

类名完全相同仍有自己的节点，用在「子类必须排除」的时候，例如训练假人就是这一张蓝图，它的变体不算：

```text
Get Class(对象) → Equal(Class)
                    左边：对象的类
                    右边：BP_TrainingDummy 的类引用
```

只要「是这类或它的孩子」的一个布尔、暂时还不调用函数，用 `Class Is Child Of`。手里的是类引用、还没有实例时，也用它。有实例并且马上要调用这类的函数时，用 `Cast To`。

| 你要的答案 | 节点 | 子类算不算 |
| --- | --- | --- |
| 能不能当这类用，并且马上调用它的函数 | `Cast To` | 算 |
| 只想要一个布尔，先不调用函数 | `Class Is Child Of` | 算 |
| 是不是恰好这一个类 | `Get Class` 再 `Equal` | 不算 |

## 节点上的线

搜 `Cast To`，后面接上类名，例如 `Cast To Character`。

```text
白线进来 ──► Cast To Character ──► 白线出去（成功）
              │                      │
              └── 对象引脚            └── As Character
              │
              └── Cast Failed ──► 另一条白线
```

成功白线和 `As Character` 一起用。`As` 引脚就是原来那个对象，类型已经变成 Character。`Cast Failed` 处理打空、打到墙、打到不认识的物体。失败引脚可以不接，那条链在失败时停住。

对象引脚要接在成功白线上才会在成功时有值。白线没接进 Cast，这个节点不会执行，后面的 `As` 引脚是空的。

失败分两种，都走 `Cast Failed`：

- 对象还在，类不对。立方体 Cast 到 Character 就是这种。
- 引用是空的。射线没有打中任何人，`Hit Actor` 是空的，Cast 也会失败。

要分开这两种，Cast 之前先走 `Is Valid`。有效再 Cast：失败就是类不对。无效则说明这次没有目标。

## 战斗图里实际会碰到的

命中之后想读角色变量：

```text
Hit Result → Break Hit Result → Hit Actor
  → Is Valid
      有效 → Cast To BP_ThirdPersonCharacter
               成功 → 读这个角色的变量，或调用它的函数
               失败 → 打到了场景物体
      无效 → 这下没有命中
```

这里要 Cast 的是 `Hit Actor`。`Hit Component` 是网格或胶囊体，类型是组件，Cast 到角色会失败。角色是组件的 Owner。

动画通知里 `Mesh Comp → Get Owner` 得到的是 Actor。通知要调用某个角色蓝图才有的函数时，才 Cast 到那张蓝图。第 4 章的接口消息是另一条路：通知对 Owner 发 `MeleeWindowBegin`，Owner 实现了接口就执行，没有实现就跳过。这条路没有 Cast，也没有失败引脚。

| 你要做的事 | 用什么 |
| --- | --- |
| 引脚已经是 Character，只用 `Launch Character` | 直接调，不用 Cast |
| 读某一张蓝图上才有的变量，而且这张图本来就会和调用方一起加载 | `Cast To` 那张蓝图 |
| 玩家、木桶、假人都能挨打，调用方不需要知道具体类 | 接口消息，例如 `BPI_Damageable` 的 `ApplyHit` |
| 手里是类引用，还没有实例 | `Class Is Child Of`，这是在问类，不是 Cast |

`Cast To BPI_Damageable` 也可以：对象实现了这个接口就成功，输出引脚的类型变成接口，上面能调接口函数。检测要扫过墙壁时，用消息调用更合适，墙壁没有这个接口也不会把执行线引进失败引脚。

## Cast 会把资产捆在一起

`Cast To BP_Enemy` 写在玩家蓝图里，玩家蓝图就硬引用了这张敌人蓝图。加载玩家时，敌人蓝图一起加载。玩家再去 Cast 每一种敌人，打开玩家就会带上全部敌人。敌人蓝图里若再 Cast 回玩家，两边互相引用。

`Cast To Character` 指向的是引擎类。它不会把内容目录里每一张角色蓝图都打进来。能用父类或接口表达的调用，就停在那一层。

## 数值转换是另一类节点

把整数引脚连到浮点引脚上，编辑器插入的是数值转换，常见节点是 `To Float (Integer)`。它算出一个新数字，原来的整数变量不变。浮点转整数会丢掉小数部分。`String`、`Name`、`Text` 之间也有各自的转换节点，文本给玩家看用 Text，骨骼名和段落名用 Name。

这些节点没有 `Cast Failed`。类型对了就得到新值。Cast 只用于对象引用，不负责把角色变成一个数字，也不负责把立方体变成角色。

## 对着模板确认一次

1. 关卡里放一个立方体，场景里已有第三人称角色。
2. 用一个临时按键做 `Line Trace By Channel`，起点取摄像机位置，终点沿摄像机前方 5000 厘米。调试绘制打开。
3. 取出 `Hit Actor`，接 `Cast To Character`。成功引脚打印 `As Character` 的名字。失败引脚打印 `cast failed`。
4. 对准角色：成功，打印角色名。对准立方体：失败。对准天空：也失败。
5. 在 Cast 前加 `Is Valid`。对准天空时走无效。对准立方体时有效，然后 Cast 失败。

第 4 步和第 5 步对上之后，Cast 的两个失败原因就分开了。下一步可以用 [第 4 章](04-flow-and-organization.md) 的接口，让角色和木桶都响应 `ApplyHit`，调用方不再 Cast 到某一种蓝图。
