---
title: 代码生成与提交
impact: HIGH
impactDescription: 核心工作流程，指导代码生成和Git提交操作
tags: generation, git, commit, jira
---

# 代码生成与提交规则

## 1. 获取Jira Ticket

从当前Git分支名提取Jira Ticket：
- 分支命名格式：`APINAME-FB/DB/RB-market-entity-JIRATICKET`
- 提取方法：取最后一个 `-` 后的字符串
- 示例：`user-api-FB-market-entity-ABC-123` → `ABC-123`

## 2. 询问用户分批策略

向用户询问：
```
请告诉我要分多少次新增代码？（例如：1、2、3次）
每次新增将：
1. 创建/修改相应代码
2. 执行一次git commit

合理分批的建议：
- 按功能模块分批
- 按改动大小分批
- 相关改动放在一起
```

## 3. 执行代码生成

对于每个批次：

### a) 生成代码
- 根据选择的模板和规则生成代码
- 保持与现有代码风格一致
- 确保代码完整性

### b) 展示将要提交的内容
```
=== 即将提交 (批次 X/Y) ===
文件列表：
- src/main/xxx/xxx.java

Commit Message：
[JIRA-TICKET] 提交描述

确认执行？(y/n)
```

### c) 执行Git提交
```bash
git add <files>
git commit -m "[JIRA-TICKET] 提交描述"
```

## 4. Commit Message规范

格式：`[JIRA-TICKET] 描述`

示例：
- `[ABC-123] 添加用户管理Entity类`
- `[ABC-123] 实现用户CRUD接口`
- `[ABC-123] 添加用户DTO和转换器`

## 5. 完成总结

所有批次完成后，输出总结：
```
=== 代码生成完成 ===

已完成 X 批次提交：
1. [批次1描述] - [commit hash]
2. [批次2描述] - [commit hash]

请检查并执行 git push 推送到远程仓库。
```
