# 术语表

[返回目录](README.md)

右键搜节点用英文。中文是编辑器语言或策划口语里的说法。

| 英文 | 中文 | 在战斗里指什么 |
| --- | --- | --- |
| Blueprint | 蓝图 | 可视化脚本类 |
| Event Graph | 事件图表 | 响应事件的那张图 |
| Construction Script | 构造脚本 | 实例创建或在编辑器中移动时运行 |
| Class Defaults | 类默认值 | 这个类的默认参数，即 CDO |
| Instance Editable | 实例可编辑 | 拖进关卡后可以单独改 |
| Expose on Spawn | 生成时暴露 | Spawn 节点上多出来的参数引脚 |
| Pure node | 纯节点 | 没有白线、被使用时重新计算 |
| Latent action | 潜在动作 | Delay、Timeline 这类要等一会儿的节点 |
| Branch | 分支 | 按布尔走两条执行线之一 |
| Sequence | 序列 | 同一帧按顺序走多条执行线 |
| Cast To | 类型转换 | 问对象是不是目标类。成功则同一对象的引脚变具体，见 [类型转换](cast.md) |
| Blueprint Interface | 蓝图接口 | 只约定函数名，调用方不必认识具体类 |
| Event Dispatcher | 事件调度器 | 一对多广播 |
| Custom Event | 自定义事件 | 本图的一个可调用入口，可标网络复制 |
| Macro | 宏 | 编译时展开的一段图 |
| Enhanced Input | 增强输入 | UE5 的输入系统 |
| Input Action | 输入动作 | 与设备无关的动作，如攻击 |
| Input Mapping Context | 输入映射上下文 | 按键到动作的一组绑定 |
| Triggered / Started | 触发 / 开始 | 按住时每帧，对比按下的那一下 |
| Anim Blueprint | 动画蓝图 | 驱动骨骼姿势 |
| State Machine | 状态机 | 待机、走、跑等循环动画 |
| Anim Montage | 动画蒙太奇 | 一次性动作，可分段落 |
| Slot | 插槽 | 蒙太奇插入 Anim Graph 的位置 |
| Section | 段落 | 蒙太奇内部的一段，可跳转 |
| Anim Notify | 动画通知 | 标在某一帧上的事件 |
| Anim Notify State | 动画通知状态 | 标在一段时间上，有开始、Tick、结束 |
| Branching Point | 分支点通知 | 立刻执行，用来跳蒙太奇段落 |
| Socket | 骨骼插槽 | 挂武器或取刀尖位置的点 |
| Root Motion | 根运动 | 用动画位移推动胶囊体 |
| Capsule | 胶囊体 | 角色移动用的碰撞 |
| Object Type | 对象类型 | 这块碰撞「是什么」 |
| Trace Channel | 检测通道 | 这条射线「按哪一套规则发问」 |
| Block / Overlap / Ignore | 阻挡 / 重叠 / 忽略 | 碰撞响应 |
| Line / Sphere Trace | 射线 / 球体扫掠 | 查询式检测 |
| Hit Result | 命中结果 | 打中位置、骨骼、演员、法线 |
| Physics Asset | 物理资产 | 骨骼上的碰撞体，用来做部位 |
| Apply Point Damage | 应用点伤害 | 旧的通用伤害入口，会调用受击事件 |
| Instigator | 发起者 | 通常是控制器 |
| Damage Causer | 伤害来源 | 通常是武器或角色 Actor |
| Gameplay Tag | 游戏标签 | 层级状态名 |
| Data Table | 数据表 | 同一结构的很多行 |
| Data Asset | 数据资产 | 一份独立配置 |
| Soft Reference | 软引用 | 只记路径，用到时再加载 |
| Hard Reference | 硬引用 | 加载时把被引用资产一起加载 |
| Authority | 权威 | 说了算的那一端，单机时就是自己 |
| Multicast | 多播 | 服务器让所有端都执行 |
| Custom Time Dilation | 自定义时间膨胀 | 只放慢这一个 Actor，用来做顿帧 |
| GAS | 游戏能力系统 | Gameplay Ability System |
| Gameplay Ability | 游戏能力 | 一招、一段闪避、一次受击 |
| Gameplay Effect | 游戏效果 | 改属性、挂标签、上冷却 |
| Attribute Set | 属性集 | 生命、体力、韧性等数值 |
| Gameplay Cue | 表现提示 | 与数值分开同步的特效 |
| Set by Caller | 由调用者设定 | 释放时传入这一下的伤害幅度 |
| PIE | 在编辑器中运行 | Play In Editor |
| CDO | 类默认对象 | Class Default Object |

## 节点搜索关键词

| 想做的事 | 搜索 |
| --- | --- |
| 条件 | `Branch` |
| 同一帧做几件事 | `Sequence` |
| 延迟 | `Delay` |
| 循环数组 | `For Each` |
| 播放蒙太奇 | `Montage Play` |
| 跳段落 | `Montage Jump` |
| 球体扫掠 | `Sphere Trace` |
| 多次命中 | `Multi` |
| 点伤害 | `Apply Point Damage` |
| 是否有效 | `Is Valid` |
| 类型转换 | `Cast To` |
| 接口消息 | 输入接口名 |
| 加输入映射 | `Add Mapping Context` |
| 本地玩家 | `Is Locally Controlled` |
| 是否服务器 | `Has Authority` |
| 读数据表 | `Get Data Table Row` |
| 标签 | `Has Gameplay Tag` |
| 时间膨胀 | `Custom Time Dilation` |
| 生成演员 | `Spawn Actor` |
| 定时器 | `Set Timer by Event` |
