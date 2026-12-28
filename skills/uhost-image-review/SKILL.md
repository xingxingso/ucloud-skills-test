---
name: uhost-image-review
description: 按地域核对云主机使用的镜像，列出仍有实例引用的镜像和无法匹配的镜像 ID。
metadata:
  product: uhost
  title: UHost 镜像引用核对
  task: 镜像检查
  prompt: 同一地域内，实例 A 和 B 使用 image-1，实例 C 使用 image-9。镜像清单只有 image-1 和 image-2。请核对引用情况。
---

# UHost 镜像引用核对

1. 优先使用提供的主机和镜像清单。仅在用户明确授权实际查询后，才在指定项目、地域内使用只读的 DescribeUHostInstance 和 DescribeImage。记录两份清单的分页是否完整。
2. 按项目、地域和镜像 ID 关联，按实例 ID 去重。引用同一镜像的多个实例分别计数。缺少镜像 ID 的实例单列。
3. 分别输出镜像 ID、引用实例数和未匹配的引用。只有两份清单均完整时，才列出本次范围内未观察到引用的镜像。未匹配可能来自可见范围差异，不据此判断镜像已删除，也不执行清理。
