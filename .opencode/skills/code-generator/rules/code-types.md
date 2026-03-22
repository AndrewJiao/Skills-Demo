---
title: 可生成的代码类型
impact: MEDIUM
impactDescription: 指导识别可生成的代码类型
tags: entity, dto, controller, service, mapper
---

# 可生成的代码类型参考

## 1. Entity类（实体类）

基于OpenAPI的schema定义或数据库表结构：
- POJO类
- JPA注解
- 字段定义
- Getter/Setter

## 2. DTO类（数据传输对象）

- Request DTO
- Response DTO
- 分页DTO
- 列表DTO

## 3. Controller（控制器）

- REST接口定义
- 参数验证注解
- API文档注解

## 4. Service（服务层）

- 业务逻辑接口
- 实现类
- 异常处理

## 5. Mapper/Converter（映射器）

- DTO与Entity转换
- Bean映射配置

## 6. Repository（仓储层）

- 数据访问接口
- 自定义查询方法

## 7. 配置文件

- application.yml
- API路由配置

## 代码生成建议格式

```
可生成的代码项目：
1. Entity类 - 基于OpenAPI schema生成用户实体类
2. Request DTO - 生成用户创建/更新的请求DTO
3. Response DTO - 生成用户详情/列表响应DTO
4. Controller - 生成用户管理REST接口
5. Service - 生成用户业务逻辑层
6. Mapper - 生成DTO与Entity转换器

请告诉我您想要生成哪些？（可以多选，如：1,3,4）
或者告诉我想要分几次新增？
```
