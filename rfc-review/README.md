# Mooncake Store 模块化设计评审

建议先读[模块化说明](SubMaster-and-VSegment.zh-CN.md)，再分别评审两份 RFC。三份文档均为讨论稿。**英文原文是设计依据，中文译文供评审参考。** 如有歧义，请以同一提交中的英文版本为准。

| 评审主题 | 中文评审稿 | 英文原文 |
| --- | --- | --- |
| 配额如何划分资源池，SubMaster 和 VSegment 如何组合 | [模块化说明](SubMaster-and-VSegment.zh-CN.md) | [How SubMaster and VSegment fit together](SubMaster-and-VSegment.md) |
| 谁处理元数据请求，分组交接时如何保持分配状态 | [SubMaster RFC](RFC-SubMaster.zh-CN.md) | [SubMaster RFC](RFC-SubMaster.md) |
| 一份副本如何利用多台主机的带宽 | [VSegment RFC](RFC-VSegment.zh-CN.md) | [VSegment RFC](RFC-VSegment.md) |

## 离线评审

下载 [SubMaster-and-VSegment.zh-CN.html](SubMaster-and-VSegment.zh-CN.html)，用浏览器打开即可阅读全部三份文档。这个文件已内嵌中英文正文及配图，可以逐段对照、放大图示，或切换建卷前后和主节点交接前后的视图。引用的外部资料需联网查看。

单独评审时也可以只下载 [RFC-SubMaster.zh-CN.html](RFC-SubMaster.zh-CN.html) 或 [RFC-VSegment.zh-CN.html](RFC-VSegment.zh-CN.html)。

## 反馈方式

请注明文档名、章节或图号。若意见涉及设计本身，请引用对应英文段落。若只涉及翻译，请同时给出中英文措辞，以便区分设计变更和译文修订。
