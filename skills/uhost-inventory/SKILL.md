---
name: uhost-inventory
description: 按运行状态整理 UHost 云主机清单，核对实例数量，标出缺失或重复的实例记录。适用于实例查询结果和离线样例。
metadata:
  product: uhost
  title: UHost 实例盘点
  task: 实例查询
  prompt: 请按状态盘点以下 UHost 样例，指出重复记录。uhost-demo1 为 Running，uhost-demo2 为 Stopped，uhost-demo1 为 Running。
---

# UHost 实例盘点

用户已提供清单时，直接处理这些记录。仅在用户明确要求且已授权查询实际资源时，才使用可用的只读工具 DescribeUHostInstance。不要为了盘点调整实例或切换项目。

按项目、地域和实例 ID 去重。相同 ID 的状态不一致时，单列为状态冲突，不自行猜测最新状态。缺少 ID 的行单独列出。没有指定范围时，明确说明统计仅覆盖所提供的记录。

给出各状态的唯一实例数、有效实例总数和重复记录数。若结果存在未读取的分页，标明统计不完整。默认不展示 IP 和其他无关字段。
