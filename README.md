# README\.md（中英文双语）

# 🇨🇳 中文文档 \| Chinese

## 项目简介

**RuoYi\-Cloud AI 统一开发规范** —— 基于经典开源微服务框架 RuoYi\-Cloud 深度提炼、适配 AI 业务场景的全套企业级开发规约。

针对传统若依框架缺少 AI 开发标准、大模型集成混乱、AI 接口不统一、工程代码不规范等问题，系统性整理出**开箱即用的 AI 项目落地标准**，统一团队开发口径、降低 AI 微服务项目维护成本、提升项目规范性与稳定性。

## 核心能力与规范覆盖

本规范覆盖 RuoYi\-Cloud 架构下 AI 应用开发全流程，是一套完整、闭环的工程标准体系：

- **AI 接口开发规范**：统一大模型请求、响应结构体、接口入参出参定义、分页/流式返回标准、接口命名与路由规约

- **大模型集成规范**：适配通义千问、文心一言、GPT、本地私有模型等各类大模型，统一调用逻辑、密钥管理、请求重试、超时控制、模型参数配置标准

- **智能服务编码标准**：AI 业务服务分层编码、算法调用逻辑、智能推理业务写法、批量AI任务开发规约，杜绝杂乱编码

- **工程分层规范**：严格定义 AI 微服务 Controller、Service、Dao、DTO、VO、Entity、Config、Constant 分层职责，贴合若依微服务架构

- **异常处理规范**：AI 专属异常枚举、大模型调用异常、网络超时异常、参数校验异常统一捕获与返回处理机制

- **日志打印规范**：AI 调用链路日志、模型请求/响应日志、异常日志、操作日志标准化，支持链路追踪与问题排查

- **安全约束规范**：模型密钥加密存储、接口权限校验、AI 输入输出脱敏、防重放、限流熔断、接口安全校验标准

## 适用场景

- 基于 RuoYi\-Cloud 快速开发 AI 微服务项目

- 企业团队统一 AI 业务开发标准，规范多人协作编码

- 新旧若依项目接入大模型能力，统一集成范式

- AI 项目代码评审、工程整改、规范化落地

- 新手快速上手若依\+AI 项目开发，规避常见坑点

## 项目优势

- **原生适配**：完全基于 RuoYi\-Cloud 微服务架构提炼，零架构冲突、无缝兼容原生框架

- **体系完整**：从接口、编码、工程、异常、日志、安全全覆盖，形成闭环开发标准

- **开箱即用**：所有规范可直接落地执行，无需二次梳理，快速落地 AI 业务

- **企业级标准**：贴合工业级项目开发要求，适配中小型企业 AI 微服务落地场景

## 快速使用

1. Clone 本仓库，获取全套 AI 开发规范文档与编码规约

2. 新建/改造 RuoYi\-Cloud AI 微服务时，严格遵循本规范分层、编码、接口、安全标准

3. 团队统一落地，作为项目编码评审、迭代开发的唯一标准

4. 可基于本规范扩展自定义 AI 业务专属规则

## 开源协议

遵循 **MIT License**，可免费用于个人学习、企业项目、商业项目，欢迎 Star ⭐、Fork 与共建。

持续更新优化 AI 开发规约，适配更多大模型场景与微服务迭代需求。

---

# 🇺🇸 English Document \| 英文文档

## Introduction

**RuoYi\-Cloud AI Unified Development Specification** is a complete enterprise\-level development convention refined from the classic open\-source microservice framework RuoYi\-Cloud, specially adapted for AI business scenarios\.

To solve the problems of missing unified AI development standards, chaotic LLM integration, inconsistent AI interfaces and non\-standard engineering code in traditional RuoYi\-Cloud projects, this repository provides a **ready\-to\-use AI project implementation standard**\. It unifies team development standards, reduces the maintenance cost of AI microservice projects, and improves project standardization and stability\.

## Core Specifications \& Coverage

This specification covers the entire process of AI application development based on RuoYi\-Cloud, forming a complete and closed\-loop engineering standard system:

- **AI Interface Specification**: Unified definition of LLM request \& response structure, interface parameters, pagination/streaming return rules, interface naming and routing conventions

- **LLM Integration Specification**: Adapt to all mainstream large models \(Qwen, ERNIE, GPT, private local models\)\. Unified calling logic, key management, retry mechanism, timeout control and model parameter configuration standards

- **Intelligent Service Coding Standard**: Standardized coding layering for AI business services, algorithm calling logic, intelligent inference business writing, and batch AI task development conventions

- **Engineering Layering Specification**: Strictly define the responsibilities of AI microservice layers including Controller, Service, Dao, DTO, VO, Entity, Config and Constant, fully compatible with RuoYi\-Cloud architecture

- **Exception Handling Specification**: Exclusive AI exception enumeration, unified capture and processing rules for LLM calling exceptions, network timeout exceptions and parameter verification exceptions

- **Log Specification**: Standardized logs for AI call links, model request/response records, exception logs and operation logs, supporting link tracking and troubleshooting

- **Security Constraint Specification**: Encrypted storage of model keys, interface permission verification, AI input \& output desensitization, anti\-replay, current limiting \& fuse, and interface security verification standards

## Application Scenarios

- Quickly develop AI microservice projects based on RuoYi\-Cloud

- Unify AI business development standards for enterprise team collaboration

- Integrate LLM capabilities into new and existing RuoYi\-Cloud projects with unified paradigms

- Support AI project code review, engineering rectification and standardized implementation

- Help beginners quickly get started with RuoYi \+ AI development and avoid common pitfalls

## Advantages

- **Native Compatibility**: Fully refined based on RuoYi\-Cloud microservice architecture, zero architecture conflicts and seamless compatibility with the original framework

- **Complete System**: Full coverage of interface, coding, engineering, exception, log and security standards to form a closed\-loop development system

- **Out\-of\-the\-box**: All specifications can be directly implemented without secondary sorting, supporting rapid AI business deployment

- **Enterprise\-level**: Compliant with industrial project development requirements, suitable for AI microservice implementation in small and medium\-sized enterprises

## Quick Start

1. Clone this repository to obtain complete AI development specifications and coding conventions

2. Follow the layering, coding, interface and security standards when creating or refactoring RuoYi\-Cloud AI microservices

3. Unify team implementation and take this specification as the standard for project coding review and iterative development

4. Extend custom exclusive rules based on business requirements

## License

Released under **MIT License**\. Free for personal learning, enterprise projects and commercial use\. Welcome Star ⭐, Fork and contribute\.

We will continuously update and optimize the AI development specifications to adapt to more LLM scenarios and microservice iteration requirements\.

> （注：部分内容可能由 AI 生成）
