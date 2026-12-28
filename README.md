# UCloud Skills 测试目录

默认分支是一份完整目录。每个 Skill 占用一个目录，路径为 `skills/<slug>/SKILL.md`。同一产品可以有多个 Skill。当前有三份可用离线样例验证的指引。

| 产品 | Skill | 样例检查点 |
| --- | --- | --- |
| UHost | [实例盘点](skills/uhost-inventory/SKILL.md) | 去重后两台，重复一条 |
| UHost | [镜像引用核对](skills/uhost-image-review/SKILL.md) | image-1 引用两次，image-9 未匹配 |
| UDB | [备份时效检查](skills/udb-backup-review/SKILL.md) | A 间隔 23 小时，B 间隔 28 小时 |

## 编写和下架

复制一个示例并修改目录名和文件头。使用 UTF-8，文件不超过 64 KiB。目录名和 `name` 相同，使用小写字母、数字和单个连字符，最长 64 个字符。所有字段均为非空字符串。

```markdown
---
name: uhost-example
description: 说明何时使用和能得到什么结果。
metadata:
  product: uhost
  title: 示例标题
  task: 任务名称
  prompt: 一条可直接使用的离线示例提问
---

# 示例标题

说明所需输入、授权范围、处理步骤、输出和异常处理。
```

产品键需在同步端白名单中，测试使用 `uhost` 和 `udb`。不要写入凭据、真实客户数据或执行脚本。只同步正文和文件头，不运行仓库内容。其他普通附件可以放到对应目录，当前不导入。

合并前逐项检查差异。下架时删除整个 Skill 目录并保留至少一个有效 Skill。一次同步固定同一提交，目录为空、文件缺失或格式不合法都会中止整批更新。更正后下一次同步会自动重试。
