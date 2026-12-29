# Mooncake Store 评审 · VSegment 子 RFC

本轮评审以 SubMaster 为前提。VSegment 在分区主节点内管理逻辑空间，客户端按条带读写同一份内存副本。中英文版本的章节和图号一一对应，设计以英文为准。

| 阅读顺序 | 中文审阅稿 | 英文原文 |
| --- | --- | --- |
| 1. 父 RFC · 分区路由、主备与恢复 | [SubMaster #69](https://github.com/LinQuickDev/Mooncake/issues/69) | [SubMaster #68](https://github.com/LinQuickDev/Mooncake/issues/68) |
| 2. 子 RFC · 内存副本的分配与并行传输 | [VSegment 中文审阅稿](RFC-VSegment-Issue.zh-CN.md) | [VSegment RFC](RFC-VSegment-Issue.md) |

## 阅读配图

| 视图 | 中文 | English |
| --- | --- | --- |
| 图 1 · VSegment 运行在哪里，哪些进程传输数据 | [部署图](vsegment-subrfc/deployment.zh-CN.png) | [Deployment](vsegment-subrfc/deployment.png) |
| 图 2 · 从键定位到物理段，展开对象的条带分布 | [双栏映射图](vsegment-subrfc/mapping-overview.zh-CN.png) | [Mapping and striping](vsegment-subrfc/mapping-overview.png) |
| 图 3 · 一台主机故障后，有多少个对象无法完整读取 | [故障影响范围](vsegment-subrfc/failure-blast-radius.zh-CN.png) | [Failure blast radius](vsegment-subrfc/failure-blast-radius.png) |

第 8 节的两张时序图分别说明主节点预留空间和客户端提交传输的过程。第 9 节沿用同一份副本说明分区交接。评审反馈请注明章节或图号。

## 历史方案

下列材料记录早期讨论。独立资源池、单 Master 独立部署、移除分区字段及分组交接等设计已经由上方两份 RFC 取代。目录中的 HTML 文件也保留为当时的快照。

| 材料 | 中文 | English |
| --- | --- | --- |
| 早期模块化方案 | [中文](SubMaster-and-VSegment.zh-CN.md) | [English](SubMaster-and-VSegment.md) |
| 早期 SubMaster 稿 | [中文](RFC-SubMaster.zh-CN.md) | [English](RFC-SubMaster.md) |
| 早期 VSegment 稿 | [中文](RFC-VSegment.zh-CN.md) | [English](RFC-VSegment.md) |
