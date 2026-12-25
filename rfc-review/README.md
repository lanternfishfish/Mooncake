# Mooncake Store 模块化设计评审

建议先读[模块化说明](SubMaster-and-VSegment.zh-CN.md)，再分别评审两份 RFC。三份文档均为讨论稿。**英文原文是设计依据，中文译文供评审参考。** 如有歧义，请以同一提交中的英文版本为准。

| 评审主题 | 中文评审稿 | 英文原文 |
| --- | --- | --- |
| 配额如何划分资源池，SubMaster 和 VSegment 如何组合 | [模块化说明](SubMaster-and-VSegment.zh-CN.md) | [How SubMaster and VSegment fit together](SubMaster-and-VSegment.md) |
| 谁处理元数据请求，分组交接时如何保持分配状态 | [SubMaster RFC](RFC-SubMaster.zh-CN.md) | [SubMaster RFC](RFC-SubMaster.md) |
| 一份副本如何利用多台主机的带宽 | [VSegment RFC 中文审阅稿](RFC-VSegment-Issue.zh-CN.md) | [VSegment RFC 英文稿](RFC-VSegment-Issue.md) |

VSegment RFC 的[中文原稿](RFC-VSegment.zh-CN.md)和[英文原稿](RFC-VSegment.md)保留供对照。

## 阅读配图

直接在 Markdown 中阅读即可。第 1 节把划分配额后和建卷后的图上下排列，第 2 节在同一张图中标出主节点交接前后的归属，第 3 节依次展开四种组合。评审时请保留 Markdown 文件与配图目录的相对位置。

## 离线评审

以下 HTML 文件为历史快照，最新评审内容请以上表中的 Markdown 文档为准。

[中英对照版](SubMaster-and-VSegment.zh-CN.html)内嵌三份文档及配图，支持逐段对照和放大查看。引用的外部资料需联网查看。

单独评审时也可以只下载 [RFC-SubMaster.zh-CN.html](RFC-SubMaster.zh-CN.html) 或 [RFC-VSegment.zh-CN.html](RFC-VSegment.zh-CN.html)。

## 反馈方式

请注明文档名、章节或图号。若意见涉及设计本身，请引用对应英文段落。若只涉及翻译，请同时给出中英文措辞，以便区分设计变更和译文修订。
