---
title: 分析代码库
impact: HIGH
impactDescription: 了解项目结构，为后续代码生成提供基础
tags: analysis, codebase, readme, openapi
---

# 代码库分析规则

## 1. README分析

读取项目根目录下的 `README.md` 文件，关注：
- 项目目的和概述
- 技术栈信息
- 项目结构说明
- 开发指南

## 2. OpenAPI文件分析

扫描 `./src/main/api/` 目录下的所有 `.yaml` 和 `.yml` 文件：
- 列出所有API定义
- 记录每个API的路径、方法、请求参数、响应格式
- 注意数据模型（schema）定义

## 3. Controller实现分析

扫描 `./src/main/api/controller/` 目录：
- 列出所有Controller类
- 记录每个Controller处理的请求路径
- 注意业务逻辑实现方式

## 分析输出格式

```
## 代码库分析结果

### 项目概述
[来自README的项目描述]

### 技术栈
- [技术栈1]
- [技术栈2]

### API列表
| 路径 | 方法 | 描述 |
|------|------|------|
| /api/xxx | GET | 描述 |

### Controller列表
- XxxController - 处理xxx业务
- YyyController - 处理yyy业务

### 发现的可优化点
1. [优化点1]
2. [优化点2]
```
